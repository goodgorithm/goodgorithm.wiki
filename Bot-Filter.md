# Bot filter

Content-derived bot/spam heuristics only — posting velocity, self-duplication (via dedup cluster membership), lexical spam patterns, and template repetition. Never reads likes/reposts/replies/follower counts. Defensive-only: produces a filter flag (`is_bot`), never a ranking boost — see the [Content Policy](Content-Policy) page for the policy this enforces. Implementation lives in `processing/src/pipeline_stages/bot_filter.py`.

## Author identity

The three Redis-keyed signals below (velocity, self-duplication, template repetition) are keyed by `canonical_account_id(source, author_id)`, not the raw `author_id`. Mastodon's `author_id` is `{polled_instance}/{acct}` (`ingestion/src/mastodon.ts`) — the instance we happened to poll the post from, not the account's real global identity. Mastodon's own `acct` field is already the globally-qualified `user@host` form when the polled instance sees the account as remote/federated, but a bare `user` when the polled instance happens to be that account's own home instance. `canonical_account_id` normalizes both shapes to `user@host` (qualifying a bare `acct` with whichever instance polled it), so an account's true identity is the same regardless of which of the 8 polled instances happened to see it.

Without this, a single real account visible across N polled instances' public timelines — genuine crossposting, or simply the same post reflected on several instances' public timelines at once via federation — would fragment into N distinct `author_id` values and N independent Redis counters. Consequences: velocity undercounted by up to 8x (a genuinely high-frequency account could look like several low-frequency ones); self-duplication and template-repeat never firing for this pattern at all, since each instance-copy would look like a different first-time poster into the same [Deduplication](Deduplication) cluster. In a real 2h production sample, canonicalizing collapsed 4,245 distinct `author_id`s down to 1,140 real accounts, and one identified high-frequency account (~64 posts/2h, fragmented across 6 instances at ~10-12 each) would have stayed under `BOT_FILTER_VELOCITY_THRESHOLD` (15) without canonicalization despite being well over it in reality.

Bluesky's `author_id` (a bare DID, never containing `/`) passes through `canonical_account_id` unchanged — Jetstream is a single global firehose, not N independently polled instances, so it's already one identity. `dedup.py` has no equivalent bug — it's purely content-based (MinHash/LSH), with no author_id-keyed state at all.

## Scoring

Four independent components, combined by weight (velocity 30%, self-duplication 25%, lexical 20%, template 25%) into one `bot_score`; `BOT_FILTER_BOT_SCORE_THRESHOLD` (0.5) flags a post as bot-like. Velocity alone, even fully maxed out, can never cross that threshold by itself (weight 0.3 < threshold 0.5) — a genuinely active person posting a lot during breaking news shouldn't get caught by that signal alone.

## Lexical spam patterns

Link density, hashtag density, and ALL-CAPS ratio, each independently capped, then the *max* of the three used rather than the average — one loud signal is enough on its own; a post that's clean except for heavy link-stuffing still reads as spam. URL matching also catches bare `www.`-prefixed links with no scheme, not just `http(s)://` — without this, a real promotional post's links, written as `www.amazon.com/dp/...`, would score zero density and slip through. Deliberately *not* extended to fully-bare domains with no `www.`/scheme prefix at all (`amazon.com/xyz`) — that needs a TLD allowlist to avoid false positives on ordinary prose ("e.g.", "Mr. Smith"), a separate, larger piece of work.

## Template repetition

Catches a fixed template wrapped around long variable content (e.g. "Now playing on X: SONG by ARTIST! Tune in now: URL") that dedup's whole-text MinHash/Jaccard is blind to — a short fixed template diluted by a long variable middle never crosses [Deduplication](Deduplication)'s Jaccard threshold. The "skeleton" is the first `BOT_FILTER_TEMPLATE_PREFIX_WORDS` and last `BOT_FILTER_TEMPLATE_SUFFIX_WORDS` words of the normalized text, keyed per-author — two different accounts happening to reduce to a similar skeleton is fine, never a correctness risk, since the counter is keyed by `(author_id, skeleton)`.

The window is 3 words / 2 words rather than a wider 4 / 3: a templated-radio-bot account rotating across several differently-branded "stations" can have its own emoji landing on word 4 and its own genre hashtag in the last 3 words, which under a wider window would split one account's repeat count across several skeletons instead of accumulating in one. The narrower window unifies all of an account's stations into a single skeleton.

## Post-shape override

Some structured, largely-automated post patterns have individually weak spam signals but an unmistakable shape. A "now playing on `<station>`" radio/stream bot is the archetype: a station posts a few times an hour (well under the velocity threshold), each track is its own [Deduplication](Deduplication) cluster (no self-duplication), and the per-track hashtag tail fragments the generic template skeleton — so the weighted `bot_score` alone rarely reaches `0.5` even for a prolific station.

`processing/src/pipeline_stages/post_shape.py` is a registry of these shapes (see `CLAUDE.md`'s Content moderation section). Each `PostShape` has a `match(text)` that returns a stable per-entity grouping key (a radio station, say) or `None`, and an optional `repeat_threshold`. `post_shape.classify` returns the first shape a post matches, with its effective knobs — a `post_shapes` DB row overrides the registry literals, and a disabled shape is skipped.

When `score_bot` gets a match whose `repeat_threshold` is set, it feeds `f"shape:<name>:<key>"` to `bump_template_repeat` (the same Redis path as the generic skeleton, namespaced so it can't collide) and, once one `canonical_account_id` reaches `repeat_threshold` matches in the window, forces `is_bot` regardless of the weighted score. `shape_component` on `BotScore` records how far along that count a post is (`0.0` when nothing matched or the matched shape is devalue-only), and `shape_name` records which shape fired. A singleton "now playing on …" from a real person can never reach the threshold.

The regex patterns and key extraction stay in `post_shape.py`'s code, never the DB — `processing/` is one long-lived loop with no regex timeout, so a DB-sourced catastrophic-backtracking pattern would hang the whole pipeline. The `post_shapes` table carries only the deploy-free knobs.

### The `nowplaying` shape

`_nowplaying_match` recognizes the structured forms — `now playing on <station>`, `#nowplaying on <station>`, `live now on <station>`, the link-free `BBC Radio N … Now Playing …` broadcast shape, and the `Artist: … Title: … Station: …` federated-bot block — and derives a per-station key (first few ASCII words of the station name). It returns `None` for a bare `#nowplaying` tag, a "tune in" / "streaming live" post, or a person naming a track they like. Registry default: `repeat_threshold` `3`.

### The `promo` shape

`_promo_match` recognizes prose-heavy marketing by its templated phrasing, grouped into sub-shapes — `readmore` (content-farm "read the full post/article here"), `vote` ("featured on Awesome Indie … Upvote it →"), `referral` ("apply using my link", "use my code X", gated "welcome bonus"), `asset` (game / audio asset-store listings), `listicle` ("N &lt;plural&gt; …", "&lt;thing&gt; Review &lt;year&gt;"), `b2b` ("ready to modernize …", `#digitalhealth`-style hashtags). The sub-shape name is the grouping key, so `repeat_threshold` counts *the same* sub-shape from one `canonical_account_id` — a content-farm account posting `readmore` six times is flagged; an account posting six different promo sub-shapes is not. Registry default: `repeat_threshold` `6`.

## Self-declared bot label

Both networks let an account label itself as automated (Bluesky's `bot` self-label; Mastodon's `bot` account field) — an authoritative signal that doesn't need corroborating from the behavioral checks above, so `score_bot` takes an `is_self_declared_bot` flag and forces `is_bot` when it's set, the same direct-override shape as the post-shape override above (not a weighted term).

The two networks reach this signal differently. Mastodon's poll response already embeds the full account object in `raw_json`, so `run_cycle` reads `account.bot` straight off it — no extra call, decided in the same pass as everything else. Bluesky's equivalent is a profile-level self-label Jetstream's firehose never carries at ingestion time, so it can only be caught after the fact: `processing/src/pipeline_stages/moderation_recheck.py`'s existing already-ranked-post sweep (see the [Content Policy](Content-Policy) page) checks for it in the same `postView.author.labels` read it already does for moderation labels, and flips `is_bot` (`db.mark_as_bot`) on a match instead of purging the post — a ranking-eligibility judgment this module owns, not a content-safety exclude. An already-ranked post flipped this way drops out of *future* ranking passes but keeps whatever `rank_score` it already had until it ages out of the retention window — this doesn't retroactively fix that.

`quote_resolver.py`'s reply/quote-target resolution and `mastodon_resolver.py`'s Mastodon-target resolution both check the same self-declared label on a *resolved target's* author too, treating a match as "can't show this content" (folded into the same filtered/unavailable outcome a moderation-excluded target gets) rather than an `is_bot` flip — there's no account of the target's own being ranked at that point, just a decision about whether to display it.

## Redis state and TTLs

All three pieces of state — velocity, self-duplication cluster membership, template-repeat counts — are ephemeral, TTL'd Redis keys; Postgres holds the durable `is_bot`/`bot_score` result. Two different TTL *shapes* are deliberately in play, not one:

- **Fixed window** (velocity, self-duplication): TTL is set once, on the key's first write in a window, and never refreshed after (`EXPIRE ... NX`). This matters specifically for the self-duplication cluster-membership set, which *grows* with each new author added to it — without NX, a sustained coordinated bot wave (many distinct authors reposting into one cluster, exactly the pattern this check exists to catch) would keep pushing the TTL forward on every new member and could grow that set unbounded, instead of clearing on a fixed 24-hour window.
- **Rolling window** (template repetition): TTL is refreshed on every hit — deliberately *not* the NX pattern above. This key is a single fixed-size integer counter, not a growing set, so refreshing its own TTL carries none of the unbounded-growth risk NX exists to prevent here; "has this author established a durable pattern" should keep counting as long as the behavior continues, only decaying once they've genuinely stopped for a full day. The TTL must refresh on every hit; a fixed NX-only TTL would let a continuously-posting bot's counter expire on a fixed clock and reset to zero, cycling it through a permanent "ramping back up" phase instead of settling above the threshold for good.

Redis keys hash the template skeleton (SHA-1) rather than embedding the raw skeleton text — bounded key length, same reasoning as [Deduplication](Deduplication)'s `band_hashes` and [Topicality](Topicality)'s `TOPICALITY_ENTITY_KEY_MAX_LEN` (see [Configuration](Configuration) for the Redis-capacity guard these all coordinate with).

## Redis round-trips

Each of the three Redis-backed checks batches its own read/write pair into a single pipelined call (`pipe.exec()`), the same pattern [Deduplication](Deduplication) and [Topicality](Topicality) use — three round trips per scored post, not up to six. Without this, every `incr`/`expire`/`sadd` would be its own separate round trip to Redis — a real cost at `PROCESSING_BATCH_SIZE` volume given per-round-trip latency at that scale.

### Degrading on a Redis outage

Each of `bump_velocity`/`check_and_record_self_duplicate`/`bump_template_repeat` catches and degrades to its "no signal" value (`0` / `False`) rather than propagating. This biases bot detection toward false negatives (some spam slips through unflagged during the outage) and never toward false positives (a real active user never gets incorrectly flagged) — the deliberately safer failure direction. Each failure calls `infra/degradation.py`'s `record("bot_filter", ...)`, readable from `processing/`'s status endpoint. See CLAUDE.md's Service resilience section.

## Parameters

All fifteen below are environment-configurable; the defaults are an empirically-validated configuration — **treat any change as unvalidated** until re-checked against real production data. (The post-shape override's knobs are not env vars — they live in the `post_shapes` DB table; see [Configuration: processing](Configuration-Processing#post-shape-devaluation).)

- **`BOT_FILTER_VELOCITY_WINDOW_SECONDS`** (default `3600` = 1h) — the posting-velocity window.
- **`BOT_FILTER_VELOCITY_THRESHOLD`** (default `15`) — posts/hour at which the velocity component maxes out. Must be at least 1 (validated at startup — it's used as a divisor).
- **`BOT_FILTER_SELF_DUP_TTL_SECONDS`** (default `86400` = 24h) — how long self-duplication cluster-membership state lives. Matches [Deduplication](Deduplication)'s `DEDUP_BAND_TTL_SECONDS` by convention, not a shared constant or an enforced correctness requirement the way that one is against `RETENTION_HOURS` — just a "spiritually the same lifetime" choice.
- **`BOT_FILTER_URL_DENSITY_CAP`** / **`BOT_FILTER_HASHTAG_DENSITY_CAP`** / **`BOT_FILTER_CAPS_RATIO_CAP`** (default `0.3` / `0.4` / `0.6`) — the density/ratio a post needs to reach for that lexical signal to fully max out. Each must be greater than 0 (validated at startup — all three are used as divisors, and a post scoring exactly zero of a signal would otherwise raise `ZeroDivisionError`).
- **`BOT_FILTER_TEMPLATE_PREFIX_WORDS`** / **`BOT_FILTER_TEMPLATE_SUFFIX_WORDS`** (default `3` / `2`) — the skeleton window; see Template repetition above.
- **`BOT_FILTER_TEMPLATE_REPEAT_TTL_SECONDS`** (default `86400` = 24h) — the rolling TTL for template-repeat counters; see Redis state and TTLs above.
- **`BOT_FILTER_TEMPLATE_REPEAT_THRESHOLD`** (default `5`) — same-skeleton repeats from one author before the template component maxes out. Must be at least 1 (validated at startup — used as a divisor).
- **`BOT_FILTER_VELOCITY_WEIGHT`** / **`BOT_FILTER_SELF_DUP_WEIGHT`** / **`BOT_FILTER_LEXICAL_WEIGHT`** / **`BOT_FILTER_TEMPLATE_WEIGHT`** (default `0.30` / `0.25` / `0.20` / `0.25`) — how the four components combine into `bot_score`.
- **`BOT_FILTER_BOT_SCORE_THRESHOLD`** (default `0.5`) — the flag-as-bot cutoff; see Scoring above.

## How this evolves

This page describes `bot_filter.py` as it actually reads today, not a permanent contract — thresholds and detection signals will keep shifting as real spam patterns are found. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
