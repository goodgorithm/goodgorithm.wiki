# Pipeline internals

A deeper, implementation-level companion to the [Algorithm](Algorithm) page. That page is the *what and why* for a general reader; this page is the *how, precisely* — for anyone about to modify `processing/`. It covers the **orchestration core** (`main.py`, `config.py`, `pipeline.py`: the loop, the cadences, the per-cycle stage order); every individual stage and the `infra/` supporting code has its own page, linked from the map below.

Feature-level policy reasoning — why a hashtag gets excluded, why a language gets filtered, why a category exists — stays on the [Content Policy](Content-Policy) page and in the repo's `CLAUDE.md`. These pages only cover how the code itself is put together, not the policy behind any individual check.

## The processing pages

**Filtering & scoring stages** (roughly in `run_cycle` order):

- [Content Filtering](Content-Filtering) — `content_filter.py`'s seven hard-exclude checks and `language_filter.py`'s non-English detection.
- [Political Content Detection](Political-Content-Detection) — the classifier + nearest-centroid signals, the AND-gate exclude, and the classifier-only devalue penalty.
- [Deduplication](Deduplication) — MinHash, LSH banding, Jaccard confirmation, the URL-gated near-dup tier.
- [Bot Filter](Bot-Filter) — the four bot/spam signals and their Redis state.
- [Topicality](Topicality) — TF-IDF salience + entity-burst detection.
- [Penalties](Penalties) — `penalties.py`'s two-entry registry (`context_dependency.py`, `aggregator_demote.py`), computed and persisted purely for audit — not read by `compute_base_score`. Per-entry mechanics: [Context](Context) and the [Ranking](Ranking) page.
- [Quality Classifier](Quality-Classifier) — the trained classifier behind `quality_score`, the hard-exclude gate, and how it became the sole input to `base_score`.
- [Sentiment](Sentiment) — the trained CNN, the VADER fallback, the ONNX I/O contract.
- [Categorization](Categorization) — the trained classifier and its keyword fallback.
- [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers) — `quote_resolver.py`, `moderation_recheck.py`, `author_resolver.py` (shared batched-`getPosts` shape).
- [Thumbnail Resolution](Thumbnail-Resolution) — filling a missing link-card thumbnail, and the SSRF defense.
- [Ranking](Ranking) — how MMR turns the eligible pool into `rank_score`.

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
3. **Context-dependency** — the one platform-differentiated check: a reply or a Mastodon quote-inline post either gets excluded outright or kept with a devalue multiplier. Classified once here, not re-derived later, so an "exclude" verdict skips the rest of this loop immediately and a "devalue" verdict's multiplier can flow straight into `RankablePost` further down without re-parsing `raw_json`.

A post excluded by any of these never gets a `processed_posts` row at all — no dedup/bot-filter/topicality compute is spent on content that's about to be deleted anyway.

`blocked_authors` is not one of these per-post checks. A blocked author's posts are kept out of `raw_posts` at ingestion time (`ingestion/` skips a `db.ts` `getBlockedAuthors` match before insert, on a `MODERATION_LISTS_REFRESH_SECONDS` cache; fails open), and anything already ingested when a block lands is removed by `purge_blocked_authors()` below.

#### 3. Political scoring and exclude

`political_model.py`'s classifier and `political_centroid.py`'s nearest-centroid signal both run over `kept_posts` as a batch, right after the hard-exclude checks above and before dedup/bot-filter/topicality — a post this stage excludes never reaches those stages, or gets a `processed_posts` row, same as step 2's checks. Unlike step 2's `elif` chain, this computes real scores rather than a boolean, so it's its own step: `political_exclude.py`'s `is_political_excluded()` then excludes a post only when **both** scores clear their own threshold. See the [Political Content Detection](Political-Content-Detection) page.

The classifier's score is kept for the posts that survive, persisted as `processed_posts.political_score` purely for audit — nothing downstream devalues off it today.

#### 4. Quality scoring and exclude

`quality_model.py`'s classifier runs over `kept_posts` next, same batch shape as political scoring. `quality_exclude.py`'s `is_quality_excluded()` hard-excludes anything below `QUALITY_EXCLUDE_THRESHOLD` — a single-signal gate, not an AND-pair like political's, and fails open (never excludes) if the model didn't load. A post that survives carries its score forward; it becomes `RankablePost.quality_score`, the entire input to `compute_base_score` in step 6. See the [Quality Classifier](Quality-Classifier) page.

#### 5. Score the survivors

Dedup, bot filter, and topicality all run over `kept_posts` as a batch. Not because they share a call — each has its own reason to want batch context: dedup needs it so posts within the same batch can match each other, not just posts from prior cycles; topicality's TF-IDF fit is per-batch (within-batch term rarity), not per-post.

#### 6. Quote and thumbnail resolution

Both follow the same shape: build a `{post_id: url_or_uri}` map first, collect the *distinct* non-null values, resolve those in one batched/deduped pass, then look the results back up per post when assembling each row. `extract_quote_uri`/`extract_link_needing_thumbnail` return `None` for the large majority of posts (no quote embed, no missing thumbnail), so in practice this is a handful of AppView calls or page fetches per cycle — not one per post.

#### 7. Per-post scoring loop

For each surviving post: bot score, sentiment score, category, and `base_score` (`quality_score × recency_decay` — `quality_score` is step 4's survivor score) get computed. `penalties.py`'s registry also runs here, producing `penalty_multiplier`/`penalty_detail` — persisted alongside `base_score` but not folded into it; see the [Penalties](Penalties) page. Category is deliberately kept outside `RankablePost`/`ranking.py` — a post-hoc filter on the existing score, not a ranking input (see `CLAUDE.md`'s Category taxonomy section). The resolved quote/thumbnail content from step 6 joins the row here too.

#### 8. Upsert and return

Writes are batched into chunks (`db.upsert_processed_posts`), not one round trip per post. The function returns the *pre-filter* post count, not the count actually scored — `main.py`'s backlog-aware sleep needs to know "did this cycle do work at all," and a cycle that excluded every single post it fetched should still count as work, not as an idle cycle.

### `refresh_rankings()`

Re-runs MMR over the full eligible window (see the [Algorithm](Algorithm) page's Ranking section), on its own throttle independent of `run_cycle` (`REFRESH_RANKINGS_INTERVAL_SECONDS`, see [Configuration: processing](Configuration-Processing)). It has to run even on a cycle with zero new posts — the eligible window's *membership* shifts on its own as posts age past `RANKING_MMR_WINDOW_HOURS`, which changes every remaining post's diversity trade-offs, not just a newly-arrived post's. See the [Ranking](Ranking) page.

`db.fetch_rankable_posts` pushes `filter_eligible`'s `is_bot`/`is_dedup_canonical` checks and the `RANKING_MMR_CANDIDATE_POOL_SIZE` cap into the query itself (`ORDER BY p.base_score DESC LIMIT pool_size`) rather than fetching every eligible post's full text for the whole time window and filtering/capping in Python — a query that could otherwise return the full text of the entire multi-thousand-post eligible window, every `REFRESH_RANKINGS_INTERVAL_SECONDS`, now returns at most `pool_size` rows. The `ORDER BY` uses each row's *previous* cycle's `base_score` (at most one `REFRESH_RANKINGS_INTERVAL_SECONDS` stale, since this same function rewrites it every cycle) as a proxy for the current cycle's own ranking cutoff — close enough given how little `recency_decay` moves in that window. `rank_posts()` itself still re-filters and re-caps in Python too, so it stays correct when called directly with an arbitrary post list (tests, a REPL) that didn't come through this query.

### `enforce_redis_capacity()`

Thin wrapper around `redis_guard.enforce()` (see the [Processing Infrastructure](Processing-Infrastructure#infraredis_guardpy) page). Called before `run_cycle` specifically so headroom is already reclaimed, if needed, before that cycle's dedup/bot-filter/topicality writes land — not discovered mid-write.

### `purge_blocked_authors()`

The retroactive half of the moderation blocklist. `ingestion/`'s pre-insert check only stops *future* posts from a newly-blocklisted author; this deletes anything of theirs already sitting in `raw_posts` (`processed_posts` cascades), so a block takes effect on already-ingested posts within its own throttle window (`PURGE_BLOCKED_AUTHORS_INTERVAL_SECONDS`, default 60s, see [Configuration: processing](Configuration-Processing)) rather than waiting for retention to age them out. Throttled despite being a cheap, well-indexed DB join (`raw_posts_source_author_idx`) — blocklist entries are rare, and under a real backlog `run_cycle` itself can loop every few seconds, so running this unconditionally on every iteration is pure waste for an event this infrequent.

### `recheck_moderation()`

A second, independent backstop against Bluesky's own real-time moderation-label listener (`ingestion/`'s `blueskyLabels.ts`) racing Jetstream's own insert for the same post — see the [Content Policy](Content-Policy) page. Fetches a batch of already-scored Bluesky posts whose `processed_posts.moderation_checked_at` is still `NULL` (`db.fetch_unchecked_bluesky_posts`), runs them through `moderation_recheck.check_posts` (see the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#moderation_recheckpy) page), `delete_raw_post`s anything it flags as `"excluded"`, and `mark_moderation_checked`s everything that got a definitive answer either way — so a genuinely clean post is swept exactly once, never re-checked forever. A post whose `getPosts` batch failed is left with `moderation_checked_at` still `NULL` and is naturally retried on the next sweep, unlike `quote_resolver.py`'s one-shot-only contract (that module's failures are permanent because `raw_posts` rows are only ever picked up once by `fetch_unprocessed_posts`'s anti-join; this one re-queries on every throttled tick instead).

Deliberately *not* called inline inside `run_cycle` against `kept_posts` the way quote resolution is — `run_cycle` can pick up a row within seconds of Jetstream's own insert (as fast as `PROCESSING_BACKLOG_BUFFER_SECONDS` under backlog), the same timing window this backstop exists for, so an inline check wouldn't be a genuinely independent second layer. `main.py` instead calls it on its own throttle (`MODERATION_RECHECK_INTERVAL_SECONDS`, default 10s — see [Configuration: processing](Configuration-Processing)), decoupled from the moment of ingestion so Bluesky's own label service has more time to have converged. Throttled for a different reason than `purge_blocked_authors()` above: this stage calls an external API in batches, so running it unthrottled under a real backlog would compound into a burst of calls to Bluesky's AppView, not just extra DB load.

### `cleanup_old_data()`

Deletes `raw_posts` past the retention cutoff every single cycle — safe to run unconditionally since the delete is indexed and typically matches nothing once the initial backlog is cleared. `db.delete_old_raw_posts()` does this in `DB_CLEANUP_CHUNK_SIZE`-row statements, capped at `DB_CLEANUP_MAX_PER_CYCLE` per cycle, rather than one unbounded statement — a real backlog behind the cutoff drains over several cycles instead of risking Postgres's `statement_timeout` on a single oversized delete (see [Configuration: processing](Configuration-Processing)). See `CLAUDE.md`'s Data retention section for the retention window itself, and why `ranking.py`'s `RANKING_MMR_WINDOW_HOURS` is left looking inconsistent with it on purpose.

### `PIPELINE_VERSION`

Recorded on every upserted row. See `CLAUDE.md`'s Versioning & migration section for what it's for and exactly when to bump it. Deliberately not an env var, unlike most other configurable constants — it has to match what the deployed code actually does, not be independently configurable per environment.

## How this evolves

This page describes the code as it actually reads today, not a permanent contract — thresholds, stage order, and even which stages exist will keep shifting as the pipeline matures. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
