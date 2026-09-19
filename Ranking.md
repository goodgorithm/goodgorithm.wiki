# Ranking

How the eligible pool gets turned into an ordered `rank_score` every cycle. See the [Algorithm](Algorithm) page's Base score and Ranking (MMR) sections for the public-facing *what and why* (including the formula and the no-engagement-signals guarantee) — this page is the implementation detail behind it, for anyone about to modify `processing/src/pipeline_stages/ranking.py`.

## Base score, eligibility, and the ranking window

`compute_base_score` is pure content-derived multiplication — `positivity(sentiment) × topicality × recency_decay × penalty_multiplier` — computed for every fetched post unconditionally in `run_cycle`, not just the ones that end up ranked. `penalty_multiplier` is the product of every content-derived devalue penalty (context-dependency, bare link-share, hashtag bag, aggregator instance, post shape, …), `1.0` for the large majority of posts; the [Penalties](Penalties) page covers the box. It's computed once in `run_cycle` and persisted on `processed_posts.penalty_multiplier` (with the per-penalty breakdown in `penalty_detail` JSONB), then read straight back by `refresh_rankings` — it re-ranks off the stored column and never revisits `raw_json`.

`recency_decay` is a standard exponential half-life: `0.5 ** (age_hours / RANKING_HALF_LIFE_HOURS)`. Because `compute_base_score` runs on arbitrarily old posts (backlog/boosted ingestion can surface content genuinely months old), the decayed value can underflow Postgres's `REAL` (float4) column — still a valid nonzero Python float, but too small for `REAL` to store, raising `NumericValueOutOfRange` on write. `MIN_DECAY` (`1e-30`, comfortably above float4's ~1.4e-45 underflow floor) snaps anything below it to exactly `0.0` instead — both safely representable and the semantically correct value for "no recency weight left." This is a correctness-tied implementation constant, not an operator tunable, so it's deliberately not an env var.

`rank_posts` only ever ranks a *subset* of scored posts: `filter_eligible` first drops bot-flagged, non-canonical (dedup loser), and below-threshold-sentiment posts, then a time window (`RANKING_MMR_WINDOW_HOURS`) drops anything too old. See `CLAUDE.md`'s Data retention section for why the window is left at 72h even though 24h data retention effectively caps it tighter today — don't "fix" that mismatch without reading that section first.

## Devalue penalties

`pipeline_stages/penalties.py` is one registry that runs every penalty below and returns
their product as `penalty_multiplier`. The sections here are the mechanics of the
individual penalties; the [Penalties](Penalties) page covers the box itself
(`PenaltyContext`, `penalty_detail`, how to add one). All of them run in `run_cycle`'s
per-post scoring loop and can only devalue — `context_dependency`'s *exclude* action is the
exception and runs earlier, in the filter loop.

### Bare link-share devaluation

A "bare link-share" is a post carrying a link card whose own text adds nothing beyond the card's own title — a WordPress/Buffer/dlvr.it/RSS auto-crosspost, or a manual "here's a link" with no take of its own. On `?category=all` these dominate the feed. They're low-value there but not *bad* (some are genuine must-read reshares), so `link_share.py` produces a `base_score` devalue multiplier (`LINK_SHARE_DEVALUE_MULTIPLIER`, default `0.4`), not a hard exclude the way `content_filter.py` / `context_dependency.py` do.

There is no structural marker to key off — Mastodon's `card.type` is `"link"` for a personal blog, a news story and a YouTube video alike, and Bluesky's `app.bsky.embed.external` is just as undifferentiated. The signal is purely behavioral, in three shapes: the post's own text — URLs and hashtags stripped, whitespace collapsed, casefolded — is (a) empty or a verbatim substring of the card title; (b) a near-subset of the title's words (`LINK_SHARE_TITLE_OVERLAP_RATIO`, default `0.85`), which catches a restated headline with a trailing hashtag or emoji that defeats the exact substring; or (c) — card or not — under `LINK_SHARE_THIN_CAPTION_CHARS` (default `35`) with a hashtag bag (`LINK_SHARE_HASHTAG_BAG_RATIO`, default `0.3` — hashtags over word count), which catches shortener/RSS promo that carries no card at all. `LINK_SHARE_MAX_ORIGINAL_CHARS` (default `200`) caps how much of its own text a post can carry and still count as "bare"; above it, never devalue.

Shape (c) is deliberately looser than a precision-first rule — it demotes some genuine one-line hashtag-heavy human shares. The hashtag-bag gate is what keeps a plain "Happy birthday, X! `<link>`" (no hashtags) out; a devalue (not an exclude) plus env-tunable thresholds keep the cost bounded.

`link_share.classify` runs in `run_cycle`'s scoring loop, not the earlier filter loop where `context_dependency` runs — it can only ever devalue, never exclude.

### Hashtag-bag devaluation

`link_share.py`'s shape (c) only fires when a link is present. `hashtag_bag.py` is the linkless counterpart: a post that is mostly a pile of hashtags with almost no prose of its own — `#GrandCanyon #Arizona #Sunset #Orange #Trees #Beautiful`, a 14-tag author self-promo run, a `#LifeCoach #RelationshipCoach #RelationshipAdvice …` discoverability spray. The hashtag words carry enthusiastic-sounding vocabulary, so surface-valence sentiment rates the post positive and it clears the topicality floor — it ranks on keyword soup. `penalties.py`'s `hashtag_bag` entry multiplies `base_score` by `HASHTAG_BAG_DEVALUE_MULTIPLIER` (default `0.5`), not an exclude — some are an artist tagging a genuine piece of work.

The gate is narrow on purpose, so it never bites "short + positive" in general (a real "New Kirby? Looks cute!" has no hashtags and is untouched): the post carries **no link** (that case is `link_share.py`'s), has at least `HASHTAG_BAG_MIN_HASHTAGS` (default `3`) hashtags, has at most `HASHTAG_BAG_MAX_PROSE_WORDS` (default `3`) words of its own once hashtags/mentions/URLs/emoji/punctuation are stripped (hashtags removed, **not** expanded the way `text_normalize` does), and the hashtags outnumber those words. Runs in the scoring loop; devalue only.

### Syndication-domain demotion

A post whose link resolves to a **dedicated** RSS→social auto-poster or share-shortener — `dlvr.it`, `ift.tt`, `cstu.io`, `flip.it`, `trib.al` — is a syndicated headline with no original take, the same low-value shape `aggregator_demote` catches by home instance. `penalties.py`'s `syndication` entry checks every linked host the post carries (`util.url_extract.extract_all_urls` — the platform's structured embed/card plus every URL in the text, since the two can point to different places — each run through `urlsplit().netloc`) against the moderator-curated `syndication_domains` DB table (`content_filter.matches_domain_list`, exact-or-subdomain) and multiplies `base_score` by `SYNDICATION_DEMOTE_MULTIPLIER` (default `0.3`) on any match. Unlike `aggregator_demote` it works on **both** platforms. The seed list is narrow on purpose: general shorteners (`bit.ly`, `buff.ly`) are left off because people use them by hand too (~40% false positives in a production sample). See [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md).

### Aggregator-instance demotion

Some Mastodon accounts are automated aggregators — Flipboard's federating "magazine" accounts are the clearest case: a curated headline, a single `utm_source=flipboard` link, a `"Posted into <magazine>"` footer, no commentary. The headline language scores well on sentiment and clears the topicality floor, so one such service can take a large share of the ranked feed (Flipboard alone can reach roughly a third of ranked Mastodon content). `link_share.py` mostly misses them — the receiving instance often generates no link card at all, and the footer defeats the substring test even when it does.

`aggregator_demote.py` handles this directly: if a post's Mastodon home instance (via `bot_filter.canonical_account_id`, so a bare local `acct` still resolves to a real host) is on the `aggregator_instances` DB table, `base_score` is multiplied by `AGGREGATOR_DEMOTE_MULTIPLIER` (default `0.3` — harder than the two multipliers above, since an aggregator repost has no original take at all). It's a demote, not an exclude: Flipboard isn't off-mission, and some reshares are worth seeing, so a listed instance's posts stay in the feed, just well down it. The list is a *separate* table from `suppressed_domains` precisely because a `suppressed_domains` entry hard-deletes — see [Content Policy](Content-policy#source-diversity) and [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md) for how a moderator decides what belongs on it. Bluesky has no per-instance federation, so a Bluesky post is never affected.

Like `link_share.classify`, this runs in `run_cycle`'s scoring loop and can only devalue.

### Filtered-quote devaluation

A Bluesky quote-post is scored on its own text only. When the *quoted* post fails moderation — adult self-label, labeler adult label, excluded hashtag, or a suppressed-domain link — `quote_resolver.py` stores `quote_content = {"status": "unavailable", "reason": "filtered"}` and the web client hides the embed, but the outer post's caption still carries the sentiment and topicality that place it, so a caption over adult content ranks on the caption. `penalties.py`'s `quote` entry multiplies `base_score` by `QUOTE_FILTERED_DEMOTE_MULTIPLIER` (default `0.4`) on an exact match of that blob.

A demote, not an exclude, and a touch gentler than the `0.3` family: furry / OC / NSFW-adjacent art is a large, heavily self-labelling corner of Bluesky, and "love your art!" / "thanks for the commission!" / artshare posts routinely quote an 18+-flagged account or post whose own content is tame — a meaningful fraction of the matches. `not_found` quotes (deleted / detached / blocked) are **not** penalised — near-pure collateral. No sub-reason is recorded; every `filtered` cause is treated the same. Runs in `run_cycle`'s scoring loop.

### Post-shape devaluation

`post_shape.py` is a registry of structured, largely-automated post patterns — "now playing on `<station>`" radio/stream bots are the first entry; flight-tracker bots, affiliate/counterfeit spam and campaign-donation keyword posts are the same kind of gap (see [Content Policy](Content-policy)). Each `PostShape` bundles a `match(text)` returning a stable per-entity grouping key or `None`, a `devalue_multiplier`, and an optional `repeat_threshold`. Adding a shape is one registry entry plus its true/false-positive fixture corpus.

`post_shape.classify(text, shape_config)` returns the first shape a post matches, with its effective knobs: a `post_shapes` DB row (`enabled` / `devalue_multiplier` / `repeat_threshold`, loaded via `db.fetch_moderation_lists()`'s cache) overrides the registry literals, and a disabled shape is skipped. The `penalties.py` box folds the matched shape's `devalue_multiplier` (`1.0` if nothing matched) into `penalty_multiplier`, recording it as `penalty_detail.shape` with `penalty_detail.shape_name` beside it. It composes with the [Bot Filter](Bot-Filter#post-shape-override)'s repeat-gated `is_bot` override, which reads the same registry: a repeating station is already `is_bot` and never ranked, so this devalue only bites on the shape that survives (a station's first post of a cycle, a low-volume station).

The regex patterns and key extraction stay in `post_shape.py`'s code, never the DB — `processing/` is one long-lived loop with no regex timeout, so a DB-sourced catastrophic-backtracking pattern would hang the whole pipeline. The `nowplaying` shape matches `now playing on <station>` / `#nowplaying on <station>` / `live now on <station>` / the link-free `BBC Radio N … Now Playing …` shape / the `Artist: … Title: … Station: …` federated-bot block, never a bare `#nowplaying` tag or a person naming a track; its registry defaults are `devalue_multiplier` `0.3` and `repeat_threshold` `3`.

The `promo` shape catches prose-heavy marketing that clears the ranker's demotion of blatant promo, grouped by sub-shape — each a small set of high-precision phrase patterns: `readmore` (content-farm "read the full post here"), `vote` (directory submissions — "featured on Awesome Indie … Upvote it →"), `referral` (affiliate — "apply using my link", "use my code X"), `asset` (game / audio asset-store listings — "add N … to your game", "perfect for casual games"), `listicle` (SEO — "N &lt;plural&gt; …", "&lt;thing&gt; Review &lt;year&gt;"), `b2b` (SaaS pitch copy). The sub-shape name is the per-entity key, so the bot-filter repeat counter is namespaced per sub-shape. Registry defaults: `devalue_multiplier` `0.35`, `repeat_threshold` `6`. Complements the `syndication_domains` demote (below), which catches `awesomeindie.com` / `itch.io` links the phrasing misses.

### Political-content devaluation

A post the trained classifier (`political_model.py`) scores at or above `POLITICAL_DEVALUE_THRESHOLD` (default `0.5` — the classifier's own natural decision boundary) has its `base_score` multiplied by `POLITICAL_DEMOTE_MULTIPLIER` (default `0.5`), unless it was already caught by the stricter exclude gate below. Only the classifier's score is used here, not the nearest-centroid signal — devalue is lower-stakes than exclude (a post stays visible, just ranked lower), so it doesn't need a second signal's agreement to act.

This is the looser half of a two-tier design. The stricter pairing — the classifier **and** an independent nearest-centroid signal (`political_centroid.py`) both clearing their own, higher thresholds — hard-excludes a post outright, in `run_cycle`'s filter loop rather than here (see [Content Policy](Content-policy#political-content) and [Political Content Detection](Political-Content-Detection)). Anything that clears the classifier's lower bar but not the exclude pair's stricter one lands here instead: still ranked, just down-weighted.

Neither this penalty nor the exclude gate distinguishes tone — a genuinely warm civic post is devalued at the same rate as a sharply partisan one, since neither signal models sentiment within political topic. See [Political Content Detection](Political-Content-Detection#why-this-doesnt-protect-civic-warm-content) for why.

## MMR, briefly

Ranking uses [Maximal Marginal Relevance](https://doi.org/10.1145/290941.291025) (Carbonell & Goldstein, 1998) — a well-known technique for exactly this problem, so this page won't re-derive it from scratch. The short version: instead of just sorting by relevance, MMR greedily builds the ranked list one post at a time, at each step picking whichever remaining candidate maximizes `λ × relevance − (1 − λ) × similarity to what's already been picked`. The effect is that once a topic is well-represented in the selected set, near-duplicate posts on that same topic get pushed down even if their raw relevance is high — this is what stops one big story from filling the feed with a dozen near-identical posts.

Here, relevance is `base_score` and `λ` is `RANKING_MMR_LAMBDA` (default `0.7` — weighted toward relevance over diversity). Similarity blends three signals, weighted by `RANKING_SIMILARITY_TFIDF_WEIGHT`/`RANKING_SIMILARITY_ENTITY_WEIGHT`/`RANKING_SIMILARITY_AUTHOR_WEIGHT` (default `0.5`/`0.5`/`10.0`):

- **TF-IDF cosine similarity** — a fresh `TfidfVectorizer` fit per-batch over the windowed pool's own text (sklearn defaults, unlike [Topicality](Topicality)'s deliberately-tuned deviations — this fit only needs to compare posts against each other, not score absolute salience).
- **Entity Jaccard similarity** — shared-entity overlap between two posts' `entities` lists (the same entities [Topicality](Topicality) extracts).
- **Author similarity** — `1.0` for any two posts from the same canonical author, `0.0` otherwise (binary, not graded like the two signals above, since account identity either matches or doesn't). This is a *source*-diversity signal, not a content one: two posts from the same prolific author can be about completely different topics — different songs, different stories — and still both be competing for the same discovery opportunity every other source is competing for, which neither TF-IDF nor entity similarity can see. `_similarity_matrix` runs each post's `(source, author_id)` through `bot_filter.py`'s `canonical_account_id` before comparing — see the [Bot Filter](Bot-Filter) page's "Author identity" section for why raw `author_id` isn't safe to use directly (a real account crossposted or federated across several polled Mastodon instances would otherwise look like several different "diverse" authors, undermining the whole point of this signal).

  `RANKING_SIMILARITY_AUTHOR_WEIGHT`'s default sits 20x `TFIDF_WEIGHT`/`ENTITY_WEIGHT`'s default deliberately. A source with a genuinely deep reserve of individually high-scoring posts can keep refilling MMR's selection from that reserve once cheaper diverse alternatives run out, unless the same-author penalty is large enough to make even the deepest reserve unattractive — a real news story covered by many different authors doesn't have that dynamic, since its supply is naturally finite, which is why the content-similarity weights don't need the same scale.

`rank_score` is each post's MMR value at the round it was selected — provably non-increasing across rounds (a round's winner is bounded by the previous round's max), so `ORDER BY rank_score DESC` in `api/`'s `/feed` query reproduces the exact selection order without `api/` needing to know anything about MMR itself.

## Why the entity-similarity pass is a sparse matrix multiply

A naive pairwise Jaccard computation is a Python double loop — set operations and function calls for every pair, which is fine for a handful of posts but becomes tens of millions of interpreted operations at real eligible-pool volume, slow and memory-hungry enough to crash the process outright. `_entity_similarity_matrix` computes the same intersection/union math as one sparse matrix multiply instead: build an `n × |vocab|` binary "post mentions entity" matrix `M`, and `M @ M.T` gives every pair's intersection count in a single C-level sparse matmul; union follows from each post's own entity-set size via broadcasting. Same trick in spirit as [Topicality](Topicality)'s `nlp.pipe()` batching — moving repeated per-pair Python work into one vectorized call.

## Why there's a candidate-pool size cap on top of the time window

The time window (`RANKING_MMR_WINDOW_HOURS`) bounds the eligible pool by *time*, not *size* — under real ingestion volume the pool can hold many thousands of eligible posts and keep growing. Vectorizing the similarity computation (above) made it fast, but both `_similarity_matrix`'s TF-IDF and entity components still materialize dense `n × n` float64 arrays — memory scales with the *square* of the pool size regardless of how fast the math runs, and a large enough pool will OOM-kill the process on a memory-constrained container no matter how vectorized the compute is.

`RANKING_MMR_CANDIDATE_POOL_SIZE` (default `2000`) caps the pool to the top candidates by `base_score` before any `O(n²)` structure gets built — the same idea as the time-based window, just a size-based one. This is self-correcting rather than a hard loss: the pool is reselected fresh every cycle, so a post that misses the cut can still enter later once higher-scoring posts decay past it.

## The MMR selection loop's other optimization

Textbook greedy MMR recomputes, for every remaining candidate on every round, its max similarity to everything already selected — another `O(n²)` pure-Python hot spot alongside the entity-similarity loop above. `rank_posts` instead tracks a running `max_sim_to_selected` vector, updated with one vectorized `np.maximum` per round against the newly-selected post's similarity column — each round's per-candidate max-similarity-to-selected is maintained incrementally rather than recomputed from scratch.

## Parameters

**Treat any non-default value as unvalidated** until re-checked against real production data — none of these have had the same tuning-pass rigor as [Deduplication](Deduplication)'s or [Bot Filter](Bot-Filter)'s parameters.

- **`RANKING_POSITIVITY_THRESHOLD`** (default `0.3`) — the minimum sentiment score for a post to be eligible at all.
- **`RANKING_HALF_LIFE_HOURS`** (default `12.0`) — how many hours until a post's recency weight halves. Must be greater than 0 (validated at startup — it's a divisor).
- **`RANKING_MMR_WINDOW_HOURS`** (default `72.0`) — the time-based eligibility window. See CLAUDE.md's Data retention section before changing.
- **`RANKING_MMR_CANDIDATE_POOL_SIZE`** (default `2000`) — the size-based cap described above.
- **`RANKING_MMR_LAMBDA`** (default `0.7`) — MMR's relevance/diversity trade-off.
- **`RANKING_SIMILARITY_TFIDF_WEIGHT`** / **`RANKING_SIMILARITY_ENTITY_WEIGHT`** (default `0.5`/`0.5`) — how the two content-similarity signals combine.
- **`RANKING_SIMILARITY_AUTHOR_WEIGHT`** (default `10.0`) — how strongly same-author posts count as "similar" for MMR's diversity penalty. Deliberately much larger than `TFIDF_WEIGHT`/`ENTITY_WEIGHT` — see the "MMR, briefly" section above for why. See [Content Policy](Content-Policy)'s source-diversity section for why this exists as a goal, not just a mechanism.
- **`LINK_SHARE_DEVALUE_MULTIPLIER`** (default `0.4`) — the `base_score` multiplier for a bare link-share (see the section above). Validated `0 < x ≤ 1` at startup.
- **`LINK_SHARE_MAX_ORIGINAL_CHARS`** (default `200`) — the ceiling on a post's own stripped text length for it to still count as a bare link-share.
- **`HASHTAG_BAG_DEVALUE_MULTIPLIER`** (default `0.5`) — the `base_score` multiplier for a linkless hashtag bag (see the section above). Validated `0 < x ≤ 1` at startup. `HASHTAG_BAG_MAX_PROSE_WORDS` (default `3`) and `HASHTAG_BAG_MIN_HASHTAGS` (default `3`) are the shape gate.
- **`AGGREGATOR_DEMOTE_MULTIPLIER`** (default `0.3`) — the `base_score` multiplier for a post from an `aggregator_instances`-listed Mastodon home instance (see the section above). Validated `0 < x ≤ 1` at startup.
- **Post-shape** `devalue_multiplier` / `repeat_threshold` are not env vars — they're columns in the `post_shapes` DB table, one row per registered shape, overriding the `post_shape.py` registry literals. See [Configuration: processing](Configuration-Processing#post-shape-devaluation).

## How this evolves

This page describes `ranking.py` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
