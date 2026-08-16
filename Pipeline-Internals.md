# Pipeline internals

A deeper, implementation-level companion to the [Algorithm](Algorithm) page. That page is the *what and why* for a general reader; this page is the *how, precisely* — the actual function-by-function structure of `processing/`'s pipeline, and the ordering/architectural reasoning behind it, for anyone about to modify it. One `##` section per source file, filled in as each goes through the [module-by-module refactor](https://github.com/goodgorithm/goodgorithm/issues/45) currently underway.

Feature-level policy reasoning — why a hashtag gets excluded, why a language gets filtered, why a category exists — stays on the [Content Policy](Content-Policy) page and in the repo's `CLAUDE.md`. This page only covers how the code itself is put together, not the policy behind any individual check.

## `pipeline.py`

### `run_cycle(batch_size)`

The main per-cycle entrypoint, called once per iteration of `main.py`'s loop.

#### 1. Fetch

Pulls up to `batch_size` unprocessed posts from `raw_posts`, newest-created-first, not FIFO. Under a deep backlog, oldest-first would spend all its time on posts already at the retention edge — ones that would get a `rank_score` and be cascade-deleted moments later, never actually reachable through `/feed`. Newest-first guarantees fresh content is always processed first.

#### 2. Hard-exclude checks, in order

Four checks run per post, chained as `elif` branches so a post stops at its first match. The order is cheapest/most-likely-to-match first:

1. **Moderation blocklist** — an O(1) set lookup against `blocked_authors`, loaded whole once per cycle.
2. **Content filter** — hashtag/self-label/spoiler-text matching (see [Content Policy](Content-Policy)).
3. **Language filter** — the expensive part (fastText inference) only runs if a cheap boolean gate (`post.lang is None or post.source == "mastodon"`) already passed; see [Content Policy](Content-Policy) for why Bluesky's self-tagged posts are deliberately excluded from this re-check.
4. **Context-dependency** — the one platform-differentiated check: a reply or a Mastodon quote-inline post either gets excluded outright or kept with a devalue multiplier. Classified once here, not re-derived later, so an "exclude" verdict skips the rest of this loop immediately and a "devalue" verdict's multiplier can flow straight into `RankablePost` further down without re-parsing `raw_json`.

A post excluded by any of these never gets a `processed_posts` row at all — no dedup/bot-filter/topicality compute is spent on content that's about to be deleted anyway.

#### 3. Score the survivors

Dedup, bot filter, and topicality all run over `kept_posts` as a batch. Not because they share a call — each has its own reason to want batch context: dedup needs it so posts within the same batch can match each other, not just posts from prior cycles; topicality's TF-IDF fit is per-batch (within-batch term rarity), not per-post.

#### 4. Quote and thumbnail resolution

Both follow the same shape: build a `{post_id: url_or_uri}` map first, collect the *distinct* non-null values, resolve those in one batched/deduped pass, then look the results back up per post when assembling each row. `extract_quote_uri`/`extract_link_needing_thumbnail` return `None` for the large majority of posts (no quote embed, no missing thumbnail), so in practice this is a handful of AppView calls or page fetches per cycle — not one per post.

#### 5. Per-post scoring loop

For each surviving post: bot score, sentiment score, and `base_score` (`positivity × topicality × recency_decay × context_penalty` — see the [Algorithm](Algorithm) page's Base score section) get computed, plus category. Category is deliberately kept outside `RankablePost`/`ranking.py` — a post-hoc filter on the existing score, not a ranking input (see `CLAUDE.md`'s Category taxonomy section). The resolved quote/thumbnail content from step 4 joins the row here too.

#### 6. Upsert and return

Writes are batched into chunks (`db.upsert_processed_posts`), not one round trip per post. The function returns the *pre-filter* post count, not the count actually scored — `main.py`'s backlog-aware sleep needs to know "did this cycle do work at all," and a cycle that excluded every single post it fetched should still count as work, not as an idle cycle.

### `refresh_rankings()`

Re-runs MMR over the full eligible window (see the [Algorithm](Algorithm) page's Ranking section), on its own throttle independent of `run_cycle` (`REFRESH_RANKINGS_INTERVAL_SECONDS`, see [Configuration](Configuration)). It has to run even on a cycle with zero new posts — the eligible window's *membership* shifts on its own as posts age past `MMR_WINDOW_HOURS`, which changes every remaining post's diversity trade-offs, not just a newly-arrived post's.

### `enforce_redis_capacity()`

Thin wrapper around `redis_guard.enforce()` (see [Configuration](Configuration)). Called before `run_cycle` specifically so headroom is already reclaimed, if needed, before that cycle's dedup/bot-filter/topicality writes land — not discovered mid-write.

### `purge_blocked_authors()`

The retroactive half of the moderation blocklist. `run_cycle`'s per-post check only stops *future* posts from a newly-blocklisted author; this deletes anything of theirs already sitting in `raw_posts` (`processed_posts` cascades), so a block takes effect on already-ingested posts within one cycle rather than waiting for retention to age them out.

### `cleanup_old_data()`

Deletes `raw_posts` past the retention cutoff every single cycle — safe to run unconditionally since the delete is indexed and typically matches nothing once the initial backlog is cleared. See `CLAUDE.md`'s Data retention section for the retention window itself, and why `ranking.py`'s `MMR_WINDOW_HOURS` is left looking inconsistent with it on purpose.

### `PIPELINE_VERSION`

Recorded on every upserted row. See `CLAUDE.md`'s Versioning & migration section for what it's for and exactly when to bump it.

## `bot_filter.py`

Content-derived bot/spam heuristics only — posting velocity, self-duplication (via dedup cluster membership), lexical spam patterns, and template repetition. Never reads likes/reposts/replies/follower counts. Defensive-only: produces a filter flag (`is_bot`), never a ranking boost — see the [Content Policy](Content-Policy) page for the policy this enforces.

### Scoring

Four independent components, combined by weight (velocity 30%, self-duplication 25%, lexical 20%, template 25%) into one `bot_score`; `BOT_SCORE_THRESHOLD` (0.5) flags a post as bot-like. Velocity alone, even fully maxed out, can never cross that threshold by itself (weight 0.3 < threshold 0.5) — a genuinely active person posting a lot during breaking news shouldn't get caught by that signal alone.

### Lexical spam patterns

Link density, hashtag density, and ALL-CAPS ratio, each independently capped, then the *max* of the three used rather than the average — one loud signal is enough on its own; a post that's clean except for heavy link-stuffing still reads as spam. URL matching also catches bare `www.`-prefixed links with no scheme, not just `http(s)://` — a real promotional post's links, written as `www.amazon.com/dp/...`, scored zero density and slipped through before this was added. Deliberately *not* extended to fully-bare domains with no `www.`/scheme prefix at all (`amazon.com/xyz`) — that needs a TLD allowlist to avoid false positives on ordinary prose ("e.g.", "Mr. Smith"), a separate, larger piece of work.

### Template repetition

Catches a fixed template wrapped around long variable content (e.g. "Now playing on X: SONG by ARTIST! Tune in now: URL") that dedup's whole-text MinHash/Jaccard is blind to — a short fixed template diluted by a long variable middle never crosses `dedup.py`'s `JACCARD_THRESHOLD`. The "skeleton" is the first `TEMPLATE_PREFIX_WORDS` and last `TEMPLATE_SUFFIX_WORDS` words of the normalized text, keyed per-author — two different accounts happening to reduce to a similar skeleton is fine, never a correctness risk, since the counter is keyed by `(author_id, skeleton)`.

The window is currently 3 words / 2 words — narrowed from an original 4/3 after a real templated-radio-bot account was found to rotate across several differently-branded "stations," each with its own emoji landing on word 4 and its own genre hashtag in the last 3 words under the wider window, splitting one account's repeat count across several skeletons instead of accumulating in one. The narrower window unifies all of that account's stations into a single skeleton, confirmed directly against the real text.

### Redis state and TTLs

All three pieces of state — velocity, self-duplication cluster membership, template-repeat counts — are ephemeral, TTL'd Upstash keys; Postgres holds the durable `is_bot`/`bot_score` result. Two different TTL *shapes* are deliberately in play, not one:

- **Fixed window** (velocity, self-duplication): TTL is set once, on the key's first write in a window, and never refreshed after (`EXPIRE ... NX`). This matters specifically for the self-duplication cluster-membership set, which *grows* with each new author added to it — without NX, a sustained coordinated bot wave (many distinct authors reposting into one cluster, exactly the pattern this check exists to catch) would keep pushing the TTL forward on every new member and could grow that set unbounded, instead of clearing on a fixed 24-hour window.
- **Rolling window** (template repetition): TTL is refreshed on every hit — deliberately *not* the NX pattern above. This key is a single fixed-size integer counter, not a growing set, so refreshing its own TTL carries none of the unbounded-growth risk NX exists to prevent here; "has this author established a durable pattern" should keep counting as long as the behavior continues, only decaying once they've genuinely stopped for a full day. A fixed NX-only TTL was tried first and found to actively cause the problem it was meant to solve: several genuinely continuous bots' counters all expired on the same 24-hour clock from their first post-deploy hit and reset to zero simultaneously, cycling them through a permanent "ramping back up" phase instead of ever settling above the threshold for good.

Redis keys hash the template skeleton (SHA-1) rather than embedding the raw skeleton text — bounded key length, same reasoning as `dedup.py`'s `band_hashes` and `topicality.py`'s `ENTITY_KEY_MAX_LEN` (see [Configuration](Configuration) for the Redis-capacity guard these all coordinate with).

### Redis round-trips

Each of the three Redis-backed checks batches its own read/write pair into a single pipelined call (`pipe.exec()`), the same pattern `dedup.py`/`topicality.py` use elsewhere in this module family — three round trips per scored post, not up to six. Originally unbatched; every `incr`/`expire`/`sadd` was its own separate HTTP round trip to Upstash, a real cost at `PROCESSING_BATCH_SIZE` volume given Upstash's per-request latency and billing.

## `content_filter.py`

Three independent hard-exclude checks, combined by `is_content_excluded` — cheapest first, so the more expensive regex-per-term check runs last and only when the first two haven't already excluded the post. See the [Content Policy](Content-Policy) page for the policy behind what gets excluded and why; this section only covers the mechanism.

### `suppressed_terms` vs `ADULT_LABEL_VALUES`

Two different exclusion vocabularies, deliberately not unified into one:

- **`suppressed_terms`** — a moderator-curated Postgres table, loaded fresh once per processing cycle (`db.fetch_suppressed_terms()`), not a module constant. A moderator can add or remove a term without a code change or redeploy. Checked against post-body hashtags (`has_excluded_hashtag`) and Mastodon's `spoiler_text` field (`has_excluded_spoiler_text`).
- **`ADULT_LABEL_VALUES`** — Bluesky's own global label vocabulary (`com.atproto.label.defs`), not something a moderator curates. Sourced from `config.BLUESKY_ADULT_LABEL_VALUES` — the same env var name `ingestion/`'s `blueskyLabels.ts` reads, own copy, not automatically kept in sync (Railway doesn't share env vars across services). See the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section and the [Configuration](Configuration) page's `BLUESKY_ADULT_LABEL_VALUES` entry.

### Hashtag vs. spoiler-text matching

Both are self-tags a poster applies to their own content, but matched differently because of how each is actually formatted:

- **Hashtags** (`has_excluded_hashtag`) — extracted via regex, then checked by exact (case-insensitive) match against `suppressed_terms`.
- **Mastodon spoiler text** (`has_excluded_spoiler_text`) — a free-text content-warning field (e.g. `"NSFW"`, `"cw: nsfw"`), not hashtag-formatted, so this matches `suppressed_terms` as whole words within that free text instead — a bare substring check would wrongly match something like "nsfwoosh." Bluesky's `raw_json` has no `spoiler_text` key at all, so this is always a no-op there; `has_excluded_self_label` is Bluesky's equivalent path.

### Bluesky self-labels

`extract_self_label_values` reads `record.labels.values[].val` defensively — Jetstream relays whatever a client sent with no schema validation of its own, so every level of this structure is checked before trusting it, the same defensiveness `api/`'s embed parsing applies to untrusted `raw_json`. Mastodon rows have no `commit` key at all, so this naturally — not as a special case — returns an empty list for them.

### Quoted posts

`quote_resolver.py` runs a quoted post's own text through `is_content_excluded` too, with the same `suppressed_terms` set — a quoted post carries its own moderation status independent of the post quoting it (see the [Content Policy](Content-Policy) page).

## How this evolves

This page describes the code as it actually reads today, not a permanent contract — thresholds, stage order, and even which stages exist will keep shifting as the pipeline matures. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
