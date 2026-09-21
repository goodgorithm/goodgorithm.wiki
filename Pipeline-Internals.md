# Pipeline internals

A deeper, implementation-level companion to the [Algorithm](Algorithm) page. That page is the *what and why* for a general reader; this page is the *how, precisely* — for anyone about to modify `processing/`. It covers the **orchestration core** (`main.py`, `config.py`, `pipeline.py`: the loop, the cadences, the per-cycle stage order); every individual stage and the `infra/` supporting code has its own page, linked from the map below.

Feature-level policy reasoning — why a hashtag gets excluded, why a language gets filtered, why a category exists — stays on the [Content Policy](Content-Policy) page and in the repo's `CLAUDE.md`. These pages only cover how the code itself is put together, not the policy behind any individual check.

## The processing pages

**Inside `run_cycle`, in order:**

- [Content Filtering](Content-Filtering) — `content_filter.py`'s seven hard-exclude checks and `language_filter.py`'s non-English detection.
- [Political Content Detection](Political-Content-Detection) — the classifier + nearest-centroid signals and the AND-gate exclude.
- [Quality Classifier](Quality-Classifier) — the trained classifier behind `quality_score`, the hard-exclude gate, and how it became the sole input to `base_score`. Runs immediately after political scoring, before dedup — not after it.
- [Deduplication](Deduplication) — MinHash, LSH banding, Jaccard confirmation, the URL-gated near-dup tier.
- [Topicality](Topicality) — TF-IDF salience + entity-burst detection.
- [Categorization](Categorization) — the trained classifier and its keyword fallback. Computed right after topicality, as its own batch call — it reads topicality's entity output as one of its inputs.
- [Sentiment](Sentiment) — the trained CNN, the VADER fallback, the ONNX I/O contract. Another batch call, immediately after categorization.
- [Thumbnail Resolution](Thumbnail-Resolution) — filling a missing link-card thumbnail, and the SSRF defense. Runs inline here, a pure derivation with no target-content fetch — not the same thing as reply/quote *context* resolution below, which isn't inline.
- [Bot Filter](Bot-Filter) — the four bot/spam signals and their Redis state. Its Redis index is constructed back at the dedup step, but the actual per-post score isn't computed until here, in the same per-post loop that finalizes `base_score` — after dedup/topicality/categorization/sentiment/thumbnail resolution have all already run, not right after dedup.
- [Penalties](Penalties) — `penalties.py`'s one-entry registry (`aggregator_demote.py`), computed in that same per-post loop — persisted purely for audit, not read by `compute_base_score` itself.

**Separate throttled sweeps, called from `main.py`'s loop — not part of `run_cycle`:**

- [Context](Context) — `context_dependency.py`'s reply/quote classification (this part *does* run inline in `run_cycle`, as one of the hard-exclude checks above) and `pipeline.resolve_context()`'s sweep (this part does not) that resolves a pending post's target and folds it into `quality_score` via `min()`.
- [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers) — `quote_resolver.py`, `moderation_recheck.py`, `author_resolver.py`, `existence_recheck.py` (shared batched-`getPosts` shape), each called from its own sweep, never from `run_cycle`.
- [Ranking](Ranking) — how `refresh_rankings()`'s MMR pass turns the eligible pool into `rank_score`, the field `/v1/feed` actually orders by.

**Supporting code:**

- [Processing Infrastructure](Processing-Infrastructure) — `infra/`: `db.py`, `redis_guard.py`, `heartbeat.py`, `degradation.py`, `status_server.py`, `model_store.py`, `network_detector.py`, `redis_client.py`.

**Configuration:** every env-var tunable lives on [Configuration: processing](Configuration-Processing).

## `main.py`

The process entrypoint: parses CLI args (each backed by an env var default, documented on [Configuration: processing](Configuration-Processing)), calls `config.validate()`, registers a `SIGTERM` handler, then either runs one cycle and exits (`--once`, used by local testing and the `--once`-driven CI/dev flow) or loops until shutdown.

### Three independently-throttled cadences, one shared pattern

`run_cycle` itself runs every loop iteration, but `enforce_redis_capacity()`, `recheck_moderation()`, `refresh_rankings()`, and `network_detector`'s cluster detection each run far less often, on their own interval (`--redis-guard-interval`, `--moderation-recheck-interval`, `--refresh-interval`, `--network-detection-interval`). All four use the same shape: a `last_X_time` timestamp compared against `time.monotonic()` (monotonic specifically — immune to system clock adjustments, which a wall-clock comparison over a long-lived process wouldn't be), updated only when that stage actually runs. This is deliberately four independent timers, not one shared "heavy work" interval — each stage has a different real cost/staleness trade-off (see [Configuration: processing](Configuration-Processing)'s Redis capacity, Cycle cadence, Moderation recheck, and Coordinated network detection entries for each one's own reasoning), and coupling them would force a single compromise value across unrelated concerns. `recheck_moderation()` runs ahead of `refresh_rankings()` in the loop body specifically so it has a real chance to purge a bad post before `rank_score` is ever set on it (see `recheck_moderation()` below).

### Shutdown is cooperative, not immediate

`_handle_sigterm` just sets a module-level flag; the loop checks it between cycles (after `heartbeat.ping`, before sleeping) rather than interrupting mid-cycle. A `SIGTERM` arriving mid-`run_cycle` lets that cycle finish and upsert its batch before the process exits, rather than abandoning partially-scored posts.

### Heartbeat placement

`heartbeat.ping(config.HEARTBEAT_URL_PROCESSING)` is the last thing in the loop body, reached only if every stage above it completed without raising — deliberately outside any try/except. See `CLAUDE.md`'s Monitoring & observability section for why: an unhandled exception crashing the process before that line *is* the missed-ping signal the monitor needs to see.

## `config.py`

Every cross-cutting environment variable this service reads, loaded once at import time (`load_dotenv()` then plain `os.environ.get()` calls — no lazy re-reading, no caching layer to think about). This is where a value lives if it's genuinely account/plan-level (credentials, `REDIS_MAX_BYTES`) or threaded across more than one module (`REDIS_MAX_BYTES`/`REDIS_SOFT_LIMIT_RATIO` into `infra/redis_guard.py` via `pipeline.py`) — a tunable used only within one `pipeline_stages/`/`infra/` file stays local to that file instead (its own `{MODULE}_*` env var) — that's why most env vars are defined in the module itself, not here.

### `validate()` is called explicitly, not at import time

Only `main.py` (and any other real entrypoint) calls `config.validate()`, which fails fast (prints to stderr, `sys.exit(1)`) if `DATABASE_URL`/`UPSTASH_REDIS_REST_URL`/`UPSTASH_REDIS_REST_TOKEN` are missing. Importing `config` itself never raises on missing credentials — this is deliberate, not an oversight: modules that only need the credential-free parts of the codebase (e.g. `dedup.py`'s pure MinHash math, exercised directly by unit tests) can be imported and tested without every real credential set, which is exactly how this test suite runs without a live Postgres/Redis/R2 connection.

### `r2_configured()`

A single `bool(...)` check across all four R2 credentials, used by `sentiment.py`/`category_model.py` to decide whether attempting an R2 model load is even worth trying — R2 being unconfigured is a normal, expected state (falls back to VADER/the keyword taxonomy), not an error condition.

## `pipeline.py`

### `run_cycle(batch_size)`

The main per-cycle entrypoint, called once per iteration of `main.py`'s loop.

#### 1. Fetch

Pulls up to `batch_size` unprocessed posts from `raw_posts`, newest-created-first, not FIFO. Under a deep backlog, oldest-first would spend all its time on posts already at the retention edge — ones that would get a `rank_score` and be cascade-deleted moments later, never actually reachable through `/feed`. Newest-first guarantees fresh content is always processed first.

#### 2. Hard-exclude checks, in order

Three checks run per post, chained as `elif` branches so a post stops at its first match. The order is cheapest/most-likely-to-match first:

1. **Content filter** — hashtag/self-label/spoiler-text matching (see the [Content Filtering](Content-Filtering) page for the mechanism, [Content Policy](Content-Policy) for the policy).
2. **Language filter** — the expensive part (fastText inference) only runs if a cheap boolean gate already passed: `post.lang is None`, `post.source == "mastodon"`, or (for a tagged Bluesky post) `language_filter.bluesky_tag_needs_recheck(post.lang, post.text)` — a pure string check that's true when the primary `langs` value isn't English or the body is predominantly non-Latin script. See [Content Policy](Content-Policy) for why a Latin-script Bluesky post under an `en` tag is still exempt.
3. **Context-dependency** — `context_dependency.classify()`, the one platform-differentiated check: a Bluesky reply/quote, or Mastodon's structured-reply/`quote-inline`/`RE:` conventions, classifies to `"exclude"` (an unparseable Mastodon quote-inline reference — stays excluded outright, same as the other two checks above), `"pending"` (the normal case for a genuine reply/quote — the post is *kept*, not excluded, and continues through the rest of this loop and every downstream stage normally), or `"none"` (an ordinary post). A `"pending"` post's classification is stashed (`context_classifications`), not re-derived later in this same cycle — step 7 reads it back to decide whether to null out `quality_score`. See the [Context](Context) page.

A post excluded by any of these never gets a `processed_posts` row at all — no dedup/bot-filter/topicality compute is spent on content that's about to be deleted anyway.

`blocked_authors` is not one of these per-post checks. A blocked author's posts are kept out of `raw_posts` at ingestion time (`ingestion/` skips a `db.ts` `getBlockedAuthors` match before insert, on a `MODERATION_LISTS_REFRESH_SECONDS` cache; fails open), and anything already ingested when a block lands is removed by `purge_blocked_authors()` below.

#### 3. Political scoring and exclude

`political_model.py`'s classifier and `political_centroid.py`'s nearest-centroid signal both run over `kept_posts` as a batch, right after the hard-exclude checks above and before dedup/bot-filter/topicality — a post this stage excludes never reaches those stages, or gets a `processed_posts` row, same as step 2's checks. Unlike step 2's `elif` chain, this computes real scores rather than a boolean, so it's its own step: `political_exclude.py`'s `is_political_excluded()` then excludes a post only when **both** scores clear their own threshold. See the [Political Content Detection](Political-Content-Detection) page.

The classifier's score is kept for the posts that survive, persisted as `processed_posts.political_score` purely for audit — nothing downstream devalues off it today.

#### 4. Quality scoring and exclude

`quality_model.py`'s classifier runs over `kept_posts` next, same batch shape as political scoring. `quality_exclude.py`'s `is_quality_excluded()` hard-excludes anything below `QUALITY_EXCLUDE_THRESHOLD` — a single-signal gate, not an AND-pair like political's, and fails open (never excludes) if the model didn't load. A post that survives carries its score forward; it becomes `RankablePost.quality_score`, the entire input to `compute_base_score` in step 8. See the [Quality Classifier](Quality-Classifier) page. Everything from here on (dedup through sentiment/category) still runs for every survivor — it just isn't part of what decides `base_score`.

#### 5. Dedup and topicality

Dedup and topicality both run over `kept_posts` as a batch here — dedup needs batch context so posts within the same batch can match each other, not just posts from prior cycles; topicality's TF-IDF fit is per-batch (within-batch term rarity), not per-post. `bot_filter.RedisBotFilterIndex()` is also constructed in this block, but nothing reads it yet — the actual per-post bot score isn't computed until step 8.

#### 6. Categorization and sentiment

Two more batch calls, back to back, immediately after topicality: `category_model.categorize_batch(kept_posts, topicality_results)` (it takes topicality's just-computed entities as one of its own inputs), then `sentiment.score_sentiment_batch(kept_posts)`. Both results are held in memory and only attached to each post's row in step 8 below — neither is computed inside that per-post loop itself.

#### 7. Thumbnail resolution

Build a `{post_id: url}` map first, collect the *distinct* non-null values, resolve those in one batched/deduped pass, then look the results back up per post when assembling each row. `extract_link_needing_thumbnail` returns `None` for the large majority of posts (no missing thumbnail), so in practice this is a handful of page fetches per cycle — not one per post. Reply/quote-target resolution does *not* run here — a `"pending"` post's target is resolved on its own separate throttled sweep (`pipeline.resolve_context()`, see the [Context](Context) page), not inline in `run_cycle` — reply volume alone is roughly half of Bluesky's stream, far more than resolving synchronously here could absorb without hurting throughput.

#### 8. Per-post finishing loop

This is where the batch results from steps 3–7 finally get attached to individual rows, and where two things are computed for the first time, per post: **bot score** (`bot_filter.score_bot()`, using the index from step 5) and **`base_score`** (`quality_score × recency_decay`). `quality_score` here is step 4's survivor score — *unless* step 2's classification for this post was `"pending"`, in which case `quality_score` is written as `NULL` regardless of what step 4 actually computed, and `base_score` comes out `0.0` via `compute_base_score`'s existing model-outage fail-open path (no separate `ranking.py` branch needed for this). `context_status`/`context_kind` are written alongside (`'pending'` + the classified kind, or both `NULL` for an ordinary post) — this is what `pipeline.resolve_context()`'s later sweep looks for. `penalties.py`'s registry also runs here, producing `penalty_multiplier`/`penalty_detail` — persisted alongside `base_score` but not folded into it; see the [Penalties](Penalties) page. Category is deliberately kept outside `RankablePost`/`ranking.py` — a post-hoc filter on the existing score, not a ranking input (see `CLAUDE.md`'s Category taxonomy section). The resolved thumbnail content from step 7 joins the row here too.

#### 9. Upsert and return

Writes are batched into chunks (`db.upsert_processed_posts`), not one round trip per post. The function returns the *pre-filter* post count, not the count actually scored — `main.py`'s backlog-aware sleep needs to know "did this cycle do work at all," and a cycle that excluded every single post it fetched should still count as work, not as an idle cycle.

### `refresh_rankings()`

Re-runs MMR over the full eligible window (see the [Algorithm](Algorithm) page's Ranking section), on its own throttle independent of `run_cycle` (`REFRESH_RANKINGS_INTERVAL_SECONDS`, see [Configuration: processing](Configuration-Processing)). It has to run even on a cycle with zero new posts — the eligible window's *membership* shifts on its own as posts age past `RANKING_MMR_WINDOW_HOURS`, which changes every remaining post's diversity trade-offs, not just a newly-arrived post's. See the [Ranking](Ranking) page.

`db.fetch_rankable_posts` pushes `filter_eligible`'s `is_bot`/`is_dedup_canonical` checks and the `RANKING_MMR_CANDIDATE_POOL_SIZE` cap into the query itself (`ORDER BY p.base_score DESC LIMIT pool_size`) rather than fetching every eligible post's full text for the whole time window and filtering/capping in Python — a query that could otherwise return the full text of the entire multi-thousand-post eligible window, every `REFRESH_RANKINGS_INTERVAL_SECONDS`, now returns at most `pool_size` rows. The `ORDER BY` uses each row's *previous* cycle's `base_score` (at most one `REFRESH_RANKINGS_INTERVAL_SECONDS` stale, since this same function rewrites it every cycle) as a proxy for the current cycle's own ranking cutoff — close enough given how little `recency_decay` moves in that window. `rank_posts()` itself still re-filters and re-caps in Python too, so it stays correct when called directly with an arbitrary post list (tests, a REPL) that didn't come through this query.

### `enforce_redis_capacity()`

Thin wrapper around `redis_guard.enforce()` (see the [Processing Infrastructure](Processing-Infrastructure#infraredis_guardpy) page). Called before `run_cycle` specifically so headroom is already reclaimed, if needed, before that cycle's dedup/bot-filter/topicality writes land — not discovered mid-write.

### `purge_blocked_authors()`

The retroactive half of the moderation blocklist. `ingestion/`'s pre-insert check only stops *future* posts from a newly-blocklisted author; this deletes anything of theirs already sitting in `raw_posts` (`processed_posts` cascades), so a block takes effect on already-ingested posts within its own throttle window (`PURGE_BLOCKED_AUTHORS_INTERVAL_SECONDS`, default 60s, see [Configuration: processing](Configuration-Processing)) rather than waiting for retention to age them out. Throttled despite being a cheap, well-indexed DB join (`raw_posts_source_author_idx`) — blocklist entries are rare, and under a real backlog `run_cycle` itself can loop every few seconds, so running this unconditionally on every iteration is pure waste for an event this infrequent.

### `recheck_moderation()`

A second, independent backstop against Bluesky's own real-time moderation-label listener (`ingestion/`'s `blueskyLabels.ts`) racing Jetstream's own insert for the same post — see the [Content Policy](Content-Policy) page. Fetches a batch of already-scored Bluesky posts whose `processed_posts.moderation_checked_at` is still `NULL` (`db.fetch_unchecked_bluesky_posts`), runs them through `moderation_recheck.check_posts` (see the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#moderation_recheckpy) page), and handles each of its three outcomes: `delete_raw_post`s an `"excluded"` verdict, flips `is_bot` (`db.mark_as_bot`) on a `"bot"` verdict instead of purging, and `mark_moderation_checked`s everything that got a definitive answer either way — so a genuinely clean post is swept exactly once, never re-checked forever. A post whose `getPosts` batch failed is left with `moderation_checked_at` still `NULL` and is naturally retried on the next sweep — same retry contract `resolve_context()` below uses for its own failed batches.

### `resolve_context()`

Resolves a batch of pending replies/quote-posts (`context_status = 'pending'`, see the [Context](Context) page) — decoupled from `run_cycle` the same way `recheck_moderation()` is, for the same throughput reason step 6 above already explains, and thrown on its own throttle (`CONTEXT_RESOLVE_INTERVAL_SECONDS`, default 10s). `db.fetch_context_pending` selects on `processed_posts.context_status = 'pending'` alone (a partial index, no `raw_posts` scan needed to find the work-set); `context_dependency.classify()` is re-run per post to re-derive its target fresh each sweep rather than persisting one, the same "re-derive, don't trust a second stored copy" discipline `moderation_recheck.py`'s `_post_uri` follows.

Each target's own platform shape decides its resolver — an `at://` URI goes to `quote_resolver.resolve_context` (Bluesky's AppView), an `{instance}/{id}` pair goes to `mastodon_resolver.resolve_context` (Mastodon's own API) — not the referencing post's own source, since a Mastodon `quote-inline`/`RE:` reference is a *Bluesky* post. A resolved target that fails content/language/political filtering, or whose author has a recent `is_bot` verdict (`db.recent_bot_verdict`, a read-only check against our own prior ingestion rather than a fresh `bot_filter.score_bot()` call, which would pollute that account's own real Redis state), excludes the whole referencing post via `delete_raw_post` — not just the target. A resolvable target gets its own `quality_score` computed the same batched way `quality_model.score_batch` scores anything else, combined with the pending post's own score via `min()`, and `apply_context_resolution` writes both that `quality_score` and a freshly-recomputed `base_score` in the same call — not left for `refresh_rankings()` to pick up, since that stage's own candidate query selects by *stored* `base_score`, and a row left at its pending-pass `0.0` would never re-enter that query's result to get recomputed. A target that can't be resolved at all (not found, or its own batch failed) falls back to scoring the pending post standalone, marked `context_status = 'unavailable'`; a failed batch simply leaves the post `pending`, naturally retried since `fetch_context_pending` re-selects anything still in that state every sweep.

Deliberately *not* called inline inside `run_cycle` against `kept_posts` the way quote resolution is — `run_cycle` can pick up a row within seconds of Jetstream's own insert (as fast as `PROCESSING_BACKLOG_BUFFER_SECONDS` under backlog), the same timing window this backstop exists for, so an inline check wouldn't be a genuinely independent second layer. `main.py` instead calls it on its own throttle (`MODERATION_RECHECK_INTERVAL_SECONDS`, default 10s — see [Configuration: processing](Configuration-Processing)), decoupled from the moment of ingestion so Bluesky's own label service has more time to have converged. Throttled for a different reason than `purge_blocked_authors()` above: this stage calls an external API in batches, so running it unthrottled under a real backlog would compound into a burst of calls to Bluesky's AppView, not just extra DB load.

### `cleanup_old_data()`

Deletes `raw_posts` past the retention cutoff every single cycle — safe to run unconditionally since the delete is indexed and typically matches nothing once the initial backlog is cleared. `db.delete_old_raw_posts()` does this in `DB_CLEANUP_CHUNK_SIZE`-row statements, capped at `DB_CLEANUP_MAX_PER_CYCLE` per cycle, rather than one unbounded statement — a real backlog behind the cutoff drains over several cycles instead of risking Postgres's `statement_timeout` on a single oversized delete (see [Configuration: processing](Configuration-Processing)). See `CLAUDE.md`'s Data retention section for the retention window itself, and why `ranking.py`'s `RANKING_MMR_WINDOW_HOURS` is left looking inconsistent with it on purpose.

### `PIPELINE_VERSION`

Recorded on every upserted row. See `CLAUDE.md`'s Versioning & migration section for what it's for and exactly when to bump it. Deliberately not an env var, unlike most other configurable constants — it has to match what the deployed code actually does, not be independently configurable per environment.

## How this evolves

This page describes the code as it actually reads today, not a permanent contract — thresholds, stage order, and even which stages exist will keep shifting as the pipeline matures. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
