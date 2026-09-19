# Configuration: processing

Every environment variable `processing/` reads, what it controls, and why the default is what it is. Variable *names* are also listed in `.env.example` at the repo root; real values are never committed — they're set per-service, per-environment in Railway (or a local `.env`). See [Configuration](Configuration) for the other services and the [Infrastructure](Infrastructure) page for the hosting setup these plug into.

This service has grown the most variables of the three, so they're grouped by concern:

- [Core service](#core-service)
- [Database](#database)
- [Redis capacity](#redis-capacity)
- [Trained models](#trained-models)
- [Monitoring](#monitoring)
- [Status endpoint](#status-endpoint)
- [Cycle cadence](#cycle-cadence)
- [Moderation recheck](#moderation-recheck)
- [Moderation blocklist and suppression lists](#moderation-blocklist-and-suppression-lists)
- [Author resolution](#author-resolution)
- [Coordinated network detection](#coordinated-network-detection)
- [Content moderation](#content-moderation)
- [Bluesky AppView calls](#bluesky-appview-calls)
- [Language filter](#language-filter)
- [Ranking](#ranking)
- [Thumbnail resolution](#thumbnail-resolution)
- [Context dependency](#context-dependency)
- [Bare link-share devaluation](#bare-link-share-devaluation)
- [Aggregator-instance demotion](#aggregator-instance-demotion)
- [Data retention](#data-retention)
- [Deduplication](#deduplication)
- [Bot Filter](#bot-filter)
- [Topicality](#topicality)

## Core service

### `DATABASE_URL` (required)

Postgres connection string. Checked by `config.validate()` before the service starts — the same required-credentials pattern as `ingestion/`.

### `REDIS_URL` (required)

Connection string (standard `redis://` protocol) for the self-hosted Valkey instance running as its own Railway service on the private network. Every ephemeral/TTL'd piece of state this service keeps — dedup's LSH bands and MinHash signatures, bot-filter's velocity/self-dup tracking, topicality's entity-burst counters — lives here; Postgres holds every durable result.

## Database

See the [Processing Infrastructure](Processing-Infrastructure#infradbpy) page's `infra/db.py` section for the query-planner story and batching mechanics behind these.

### `DB_POOL_MIN_SIZE` / `DB_POOL_MAX_SIZE` (optional, default `1` / `5`)

Connection pool bounds. `DB_POOL_MIN_SIZE` must not exceed `DB_POOL_MAX_SIZE` (validated at startup).

### `DB_UPSERT_PROCESSED_POSTS_CHUNK_SIZE` / `DB_RANK_SCORE_UPDATE_CHUNK_SIZE` (optional, default `500` / `1000`)

Row counts per chunked multi-row `INSERT`/`UPDATE` statement for the two batched-write paths.

## Redis capacity

See the [Processing Infrastructure](Processing-Infrastructure#infraredis_guardpy) page's `infra/redis_guard.py` section for the full mechanics.

### `REDIS_MAX_BYTES` (optional, default `5368709120` = 5GB)

The self-hosted instance's own configured `maxmemory` for this environment — an operator-configured fact, not something derivable from code, and can change independently of a deploy. Tracks `goodgorithm-redis`'s `--maxmemory 5gb --save ''` start command (same in staging and production). RDB persistence is disabled (`--save ''`) because the store is entirely ephemeral/TTL'd — a restart just self-heals over the next few cycles — so there is no BGSAVE fork and no copy-on-write headroom to reserve against, which is what makes 5GB safe on the 8GB Railway container. Railway bills memory on actual usage, so the `maxmemory` value is also the dataset's cost ceiling. Must be greater than 0 (validated at startup — it's a divisor). Lives in `config.py`, not `redis_guard.py` itself, since it's threaded cross-module from `pipeline.py`'s `enforce_redis_capacity()`.

### `REDIS_SOFT_LIMIT_RATIO` (optional, default `0.70`)

The fraction of `REDIS_MAX_BYTES` at which proactive cleanup kicks in, instead of writing blind until Redis rejects a write outright and crashes the process. Same `config.py` treatment as `REDIS_MAX_BYTES`, for the same reason. Set with margin against `estimate_used_memory_bytes()`'s residual sampling error — see `REDIS_GUARD_MEMORY_SAMPLE_SIZE` below.

### `REDIS_GUARD_INTERVAL_SECONDS` (optional, default `30`)

How often the main loop checks Redis's own reported usage against `REDIS_MAX_BYTES`. Read directly in `main.py`, not `redis_guard.py`.

### `REDIS_GUARD_SCAN_COUNT` (optional, default `500`)

The `COUNT` hint passed to Redis's `SCAN` when clearing expendable keys — how many keys are examined per scan iteration.

### `REDIS_GUARD_MEMORY_SAMPLE_SIZE` (optional, default `2000`)

How many real keys `estimate_used_memory_bytes()` samples via `MEMORY USAGE` (from one unfiltered `SCAN` batch, all pipelined into a single round trip — same discipline as `dedup.py`/`bot_filter.py`/`topicality.py`) to compute a fresh bytes-per-key average each check, multiplied by `DBSIZE` for the total estimate. Used instead of reading Redis's own `INFO memory` `used_memory` figure — untested against the self-hosted instance's own reporting, so this stays the approach for now regardless; switching to `INFO memory` directly is optional future work, not assumed here.

A small sample risks badly undercounting the true average on a skewed keyspace: `lsh:band:*` alone can outnumber `mh:*` 5.6:1 (611,301 vs. 109,114 keys, in one measured snapshot), and both are a small minority of the full keyspace once `botvel:*`/`tmpl:*`/`cluster:*:authors`/`burst:entity:*` are counted — a random sample that small can easily draw few or no `mh:*` keys (the heaviest payload type). Pipelining the `MEMORY USAGE` calls is what keeps a sample this large cheap enough to run every cycle.

This check runs on its own throttle (`REDIS_GUARD_INTERVAL_SECONDS`, default 30s) rather than every loop iteration — Redis usage is driven by steady write volume, not something that spikes meaningfully within a few seconds, so checking more often than that buys no real safety margin, just extra Redis request volume.

## Trained models

### `R2_MODELS_ACCOUNT_ID` / `R2_MODELS_ACCESS_KEY_ID` / `R2_MODELS_SECRET_ACCESS_KEY` / `R2_MODELS_BUCKET_NAME` (optional, all four or none)

Cloudflare R2 credentials for the trained-model registry (sentiment CNN, category classifier, political classifier, political-centroid signal), pointing at the `goodgorithm-models` bucket — a separate set from `R2_CORPUS_*`. Absence just means `sentiment.py` falls back to VADER, `category_model.py` falls back to `taxonomy.py`'s keyword matcher, and `political_model.py`/`political_centroid.py` simply have no score to offer (no fallback for either) — it should never block the rest of the service from starting.

### `SENTIMENT_MODEL_VERSION` / `CATEGORY_MODEL_VERSION` (optional)

Pins the exact model version to load instead of resolving R2's `latest.json` pointer — used for a controlled rollout or a rollback (see the `release-sentiment-model`/`release-category-classifier` skills). Unset resolves to whatever's currently marked latest.

### `POLITICAL_MODEL_VERSION` / `POLITICAL_CENTROID_MODEL_VERSION` (optional)

Same pinning mechanism as `SENTIMENT_MODEL_VERSION`/`CATEGORY_MODEL_VERSION`, for `political_model.py`'s classifier and `political_centroid.py`'s nearest-centroid signal respectively. See [Political Content Detection](Political-Content-Detection).

## Text corpus export

The whole corpus export (see [Processing infrastructure](Processing-Infrastructure#infracorpus_storepy--the-text-corpus)) is off unless `CORPUS_EXPORT_ENABLED` is truthy **and** all four `R2_CORPUS_*` vars are set — production only. With the switch off, none of the interval/batch vars below have any effect.

### `CORPUS_EXPORT_ENABLED` (optional, default off)

The master switch. Truthy values: `1`, `true`, `yes` (case-insensitive). Off in `.env.example`, off in local dev, off in staging.

### `R2_CORPUS_ACCOUNT_ID` / `R2_CORPUS_ACCESS_KEY_ID` / `R2_CORPUS_SECRET_ACCESS_KEY` / `R2_CORPUS_BUCKET_NAME` (optional, all four or none)

Cloudflare R2 credentials for the `goodgorithm-corpus` bucket — a separate access key and bucket from the `R2_*` set above. `R2_CORPUS_ACCOUNT_ID` is the same value as `R2_ACCOUNT_ID` (one Cloudflare account); the vars are kept parallel so each store's config check is "all four of mine present."

### `EXPORT_CORPUS_INTERVAL_SECONDS` (optional, default `300`) / `EXPORT_CORPUS_BATCH_SIZE` (optional, default `3000`)

How often the export sweep runs and how many pending rows it takes per run. The sweep keeps near-duplicates now (not just canonical), so the inflow is ~1.4× what it was; `3000` per 5 min (~36k/hr) clears the steady-state rate (~17k/hr, spikes to ~22k) with margin and drains a backlog well within the retention window.

### `EXPORT_CORPUS_MIN_AGE_HOURS` (optional, default `6`)

How long a scored post is held back before it can be archived, so every retroactive-exclusion path (`moderation_recheck`, the real-time label stream, `purge_blocked_authors`) has fired first. Must stay comfortably below `RETENTION_HOURS` minus the sweep interval.

### `COMPACT_CORPUS_DAILY_HOUR_UTC` (optional, default `4`)

The compaction pass is checked once per UTC day, on the first loop iteration at or after this hour (and on the first iteration after any restart — an elapsed-seconds timer would reset on every restart and never reach a month-scale interval). It rewrites each complete month's `raw/` objects into one exact-text-deduped `shards/YYYY-MM.ndjson.gz`; a month that already has a shard is skipped, so on every day except the one after a month rolls over the check is just a couple of list calls. Set to an off-peak hour so the month-of-reads doesn't compete with the main loop.

### `CORPUS_R2_PREFIX` (optional, default `corpus`)

Key prefix inside the corpus bucket; `raw/` and `shards/` live under it.

## Monitoring

### `HEARTBEAT_URL_PROCESSING` (optional)

Dead-man's-switch ping URL (e.g. a Healthchecks.io check), pinged once per fully successful processing cycle — placed after every stage in the loop completes without raising, since an unhandled exception crashing the process before that point *is* the missed-ping signal the monitor needs to see (see the [Infrastructure](Infrastructure) page's Monitoring section).

### `HEARTBEAT_PING_TIMEOUT_SECONDS` (optional, default `5`)

HTTP timeout for the heartbeat ping request itself.

## Status endpoint

### `PORT` (optional, default `8080`)

The port `infra/status_server.py` binds for `GET /health` and `GET /health/strict`. Railway sets this per service; unset falls to `8080`. (`ingestion/` reads the same `PORT` env var for its own status server, and `api/` reuses the name for its Fastify port — three separate services, no need to keep the values matching.)

### `STATUS_STALE_CYCLE_SECONDS` (optional, default `900`)

If the last fully-successful processing cycle is older than this, `/health` reports `status: "degraded"` (with a synthetic `degraded.cycle` entry) and `/health/strict` returns `503` — catching a loop that wedged without crashing, which the heartbeat alone can't distinguish from a slow cycle. Set well above the idle cycle gap (`PROCESSING_INTERVAL_SECONDS` plus one cycle's work — order of 5–6 min by default), with the production monitor's own debounce on top. Before the first cycle of a fresh process completes, the age is measured from process start, so a deploy gets a grace window rather than an immediate false "stale."

## Cycle cadence

See the [Pipeline Internals](Pipeline-Internals#mainpy) page's `main.py` section for the shared throttling pattern these all use.

### `PROCESSING_BATCH_SIZE` (optional, default `500`)

How many unprocessed posts `run_cycle` fetches and scores in one pass. Larger batches amortize per-cycle overhead (TF-IDF fit, DB round trips) better but hold more state in memory per cycle and delay everything after the first post in the batch from reaching `refresh_rankings`.

### `PROCESSING_INTERVAL_SECONDS` (optional, default `300`) / `PROCESSING_BACKLOG_BUFFER_SECONDS` (optional, default `3`)

Two different sleep durations between cycles, chosen by whether the cycle that just ran actually found work. `PROCESSING_INTERVAL_SECONDS` applies after a cycle that processed nothing — a genuinely idle moment, safe to wait out in full. `PROCESSING_BACKLOG_BUFFER_SECONDS` applies after a cycle that did have work: sleeping the full interval unconditionally would waste real time while a backlog sits unprocessed, but sleeping zero would hammer Postgres/Redis in a tight loop. The short fixed buffer is the middle ground between those two failure modes.

Raise `PROCESSING_BACKLOG_BUFFER_SECONDS` for a low-traffic environment where a slightly slower backlog drain is an acceptable trade for fewer DB/Redis round trips.

### `REFRESH_RANKINGS_INTERVAL_SECONDS` (optional, default `30`)

How often `refresh_rankings()` re-runs MMR ranking over the eligible window, throttled independently of the main processing loop above. `refresh_rankings()` rebuilds MMR's similarity matrices from scratch every time it runs — real O(n²) work over the whole candidate pool, not something worth redoing on every single loop iteration when the pool has barely changed since the last run. A few seconds to tens of seconds of `rank_score` staleness is imperceptible in the feed — freshness there is dominated by new posts being inserted continuously, not by how fast the diversity re-ranking catches up.

### `NETWORK_DETECTION_INTERVAL_SECONDS` (optional, default `3600`)

How often `network_detector.detect_clusters()` runs — a full-table aggregate over `raw_posts` looking for coordinated-bot-network patterns (see the [Content Policy](Content-Policy) page's spam/bots section). Structurally heavier than a normal cycle, and looking for a slow-forming pattern rather than something needing near-real-time freshness — throttled far less frequently than ranking refresh above.

## Moderation recheck

An independent backstop against `ingestion/`'s real-time moderation-label listener racing its own Jetstream insert — see the [Content Policy](Content-Policy) page and the [Pipeline Internals](Pipeline-Internals#recheck_moderation) page's `recheck_moderation()` section.

### `MODERATION_RECHECK_BATCH_SIZE` (optional, default `500`)

How many already-scored Bluesky posts `recheck_moderation()` re-verifies against the public AppView in one sweep. Same trade-off shape as `PROCESSING_BATCH_SIZE` above — larger batches amortize per-sweep overhead better but hold more in memory and delay later posts in the batch.

### `MODERATION_RECHECK_INTERVAL_SECONDS` (optional, default `10`)

How often `recheck_moderation()` runs, throttled independently of the main processing loop — this stage calls Bluesky's public AppView in batches, and running it on every loop iteration would hammer that API hardest exactly when there's a large backlog to sweep (the same shape of problem `REFRESH_RANKINGS_INTERVAL_SECONDS`'s throttle guards against elsewhere). Still comfortably below `REFRESH_RANKINGS_INTERVAL_SECONDS`'s 30s default — the thing that actually gates a post becoming feed-visible — so this backstop gets a real chance to purge a bad post before it's ever ranked.

## Moderation blocklist and suppression lists

See [Pipeline Internals](Pipeline-Internals#purge_blocked_authors)' `purge_blocked_authors()` section and the [Processing Infrastructure](Processing-Infrastructure#infradbpy) page's `fetch_moderation_lists()` note for the mechanics.

### `PURGE_BLOCKED_AUTHORS_INTERVAL_SECONDS` (optional, default `60`)

How often `purge_blocked_authors()` re-runs its DB-only sweep for already-ingested posts from a blocked author. Throttled for a different reason than `MODERATION_RECHECK_INTERVAL_SECONDS` above — this is a cheap, well-indexed DB join, not an external API call, but blocklist entries are rare, and a newly-blocked author's *future* posts are already kept out of `raw_posts` by `ingestion/`'s own pre-insert check (bounded by its `MODERATION_LISTS_REFRESH_SECONDS` cache), so running this on every loop iteration (every few seconds under a real backlog) buys nothing.

### `MODERATION_LISTS_REFRESH_SECONDS` (optional, default `60`)

How long `db.fetch_moderation_lists()`'s combined cache of `suppressed_terms`/`suppressed_domains`/`aggregator_instances`/`post_shapes` stays valid before the next `run_cycle()` call re-queries all four tables. Also read by `ingestion/`'s own separate `blocked_authors` cache. A moderator's edit still takes effect without a code change or restart, just within one cache window rather than the very next cycle.

## Author resolution

Resolves a Bluesky post's own author display name/avatar — see the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#author_resolverpy) page's `author_resolver.py` section for the batching mechanics and why it's scoped to already-ranked posts only.

### `AUTHOR_RESOLVE_BATCH_SIZE` (optional, default `500`)

How many already-ranked Bluesky posts `resolve_authors()` sweeps per pass. Same trade-off shape as `MODERATION_RECHECK_BATCH_SIZE` above.

### `AUTHOR_RESOLVE_INTERVAL_SECONDS` (optional, default `60`)

How often `resolve_authors()` runs, throttled independently of the main processing loop for the same reason as `MODERATION_RECHECK_INTERVAL_SECONDS` — it calls Bluesky's public AppView in batches. Cosmetic rather than a safety backstop, though, so there's no equivalent pressure to keep it below `REFRESH_RANKINGS_INTERVAL_SECONDS`'s 30s the way the moderation recheck interval is; it just needs to run after that stage within the same loop iteration (`main.py`'s ordering, not this throttle, guarantees that).

## Existence recheck

Drops an already-ranked Bluesky post once its source is gone — user delete, post detach, or account takedown. See the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#existence_recheckpy) page's `existence_recheck.py` section for the mechanics, why it's a *rolling* re-check rather than one-shot, and how it backstops `ingestion/`'s real-time Jetstream delete/account handling.

### `EXISTENCE_RECHECK_BATCH_SIZE` (optional, default `500`)

How many already-ranked Bluesky posts `recheck_existence()` sweeps per pass. Same trade-off shape as `MODERATION_RECHECK_BATCH_SIZE`.

### `EXISTENCE_RECHECK_INTERVAL_SECONDS` (optional, default `300`)

How often `recheck_existence()` runs. A safety backstop like the moderation recheck (a dead "View original" link is a visible defect), but a takedown is never urgent to the second — and this is only the net for the real-time Jetstream path's reconnect gaps — so it's throttled in minutes, not seconds. Must run after `refresh_rankings()` within the same loop iteration (`main.py`'s ordering guarantees it).

### `EXISTENCE_RECHECK_STALE_HOURS` (optional, default `3`)

How long after a post was last confirmed still-present it becomes a re-check candidate again. Unlike `moderation_checked_at` / `author_resolved_at` (set once), `existence_checked_at` is re-derived, so a post is re-verified repeatedly across its 24h feed life. Lower = tighter worst-case latency on catching a takedown, more `getPosts` calls; the default re-checks each ranked post ~8× over its lifetime.

## Coordinated network detection

See the [Processing Infrastructure](Processing-Infrastructure#infranetwork_detectorpy) page's `infra/network_detector.py` section for why this signal (account-creation-date clustering) is used instead of the more obvious "many accounts, one domain" one. **Starting points, not empirically tuned** — treat any non-default value as unvalidated.

### `NETWORK_DETECTOR_MIN_CLUSTER_ACCOUNTS` (optional, default `5`)

Minimum distinct accounts on one home domain to be a candidate cluster.

### `NETWORK_DETECTOR_MAX_ACCOUNT_CREATION_SPAN_DAYS` (optional, default `14`)

How tightly those accounts' real creation dates must cluster.

### `NETWORK_DETECTOR_MIN_CLUSTER_POST_COUNT` (optional, default `50`)

Volume floor so a handful of low-activity accounts on a big shared instance never gets flagged. The three above are the Mastodon home-instance path; the three below are the Bluesky funnel-network path (`detect_bluesky_funnel_cluster`).

### `NETWORK_DETECTOR_BLUESKY_FUNNEL_WINDOW_HOURS` (optional, default `24`)

The funnel path's `created_at` lookback window. Effectively capped at 24h by retention, so a larger value has no effect.

### `NETWORK_DETECTOR_BLUESKY_FUNNEL_MIN_ADULT_HASHTAGS` (optional, default `2`)

Per-post adult/funnel hashtag floor (alongside a funnel call-to-action phrase) for a post to count toward the cluster. Deliberately lower than `CONTENT_FILTER_FUNNEL_MIN_ADULT_HASHTAGS` — `run_cycle`'s per-post arm has already deleted the stronger posts by the time this hourly aggregate runs.

### `NETWORK_DETECTOR_BLUESKY_FUNNEL_MIN_DIDS` (optional, default `5`)

Minimum distinct DIDs matching the shape for the `bluesky:funnel-network` row to be written.

## Content moderation

### `BLUESKY_ADULT_LABEL_VALUES` (optional, default `porn,sexual,graphic-media,nudity`)

`content_filter.py`'s own copy of the env var documented in full under [Configuration: ingestion](Configuration-Ingestion) — same name, independently read here for the self-applied-label check (not the moderation-stream check `ingestion/` does). Set it in both services to keep them in sync; Railway won't do that automatically.

### `CONTENT_FILTER_FUNNEL_MIN_ADULT_HASHTAGS` (optional, default `5`)

How many adult/funnel hashtags a Bluesky post must carry alongside a funnel call-to-action phrase ("…in my bio", "one tap away", …) for `content_filter.has_bluesky_funnel_shape` to hard-exclude it. Validated zero-false-positive at 4–6 against a 24h production sample. See the [Content Filtering](Content-Filtering#has_bluesky_funnel_shape) page.

## Bluesky AppView calls

Shared by every pipeline stage that calls Bluesky's public AppView directly — `quote_resolver.py`, `moderation_recheck.py`, and `author_resolver.py` (`util/bluesky_appview.py` holds the constants; see the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#quote_resolverpy) page for the batching/filtering mechanics common to all three).

### `APPVIEW_REQUEST_TIMEOUT_SECONDS` (optional, default `10`)

Per-batch HTTP timeout for calls to Bluesky's public AppView (`getPosts`). `APPVIEW_BASE` and `GET_POSTS_MAX_URIS` are deliberately not env vars — the former is Bluesky's own canonical AppView URL, the latter is `getPosts`' documented max URIs per call; neither is something this project chooses.

## Language filter

See the [Content Filtering](Content-Filtering#language_filterpy) page's `language_filter.py` section for the load-once/fastText mechanics, and CLAUDE.md's Non-English content filtering section for why this exists and which posts it runs on.

### `LANGUAGE_FILTER_CONFIDENCE_THRESHOLD` (optional, default `0.3`)

Minimum confidence for a post to actually be excluded as non-English — an inconclusive read below this is kept, not excluded.

### `LANGUAGE_FILTER_NON_LATIN_RATIO` (optional, default `0.5`)

Fraction of a tagged Bluesky post's letters that must be outside the Latin script for the fastText re-check to run despite a self-reported `en` tag. Lower = more `en`-tagged Bluesky posts get re-checked.

### `LANGUAGE_FILTER_FETCH_TIMEOUT_SECONDS` (optional, default `30`)

Timeout for the one-time fastText model download.

## Political content exclude

See the [Political Content Detection](Political-Content-Detection) page for the full mechanics, and CLAUDE.md's Political content detection section for the policy-level why. These two vars govern the hard-exclude gate only — the devalue penalty's own threshold lives under [Penalties](#penalties) below.

### `POLITICAL_EXCLUDE_CLASSIFIER_THRESHOLD` (optional, default `0.7128`)

Minimum classifier score for a post to count toward the exclude gate. Both this and the centroid threshold below have to clear for a post to actually be excluded — neither alone is enough.

### `POLITICAL_EXCLUDE_CENTROID_THRESHOLD` (optional, default `0.0058`)

Minimum nearest-centroid score for a post to count toward the exclude gate.

## Ranking

See the [Ranking](Ranking) page for the MMR mechanics and full reasoning. **Treat any non-default value as unvalidated** until re-checked against real production data.

### `RANKING_POSITIVITY_THRESHOLD` (optional, default `0.3`)

Minimum sentiment score for a post to be eligible for ranking at all.

### `RANKING_HALF_LIFE_HOURS` (optional, default `12.0`)

Hours until a post's recency weight halves. Must be greater than 0 (validated at startup — it's a divisor).

### `RANKING_MMR_WINDOW_HOURS` (optional, default `72.0`)

The time-based ranking-pool window. See `CLAUDE.md`'s Data retention section before changing — it's deliberately left wider than current data retention.

### `RANKING_MMR_CANDIDATE_POOL_SIZE` (optional, default `2000`)

Size-based cap on the ranking pool, applied on top of the time window — bounds the O(n²) similarity computation's memory regardless of how large the eligible pool grows.

### `RANKING_MMR_LAMBDA` (optional, default `0.7`)

MMR's relevance-vs-diversity trade-off weight.

### `RANKING_SIMILARITY_TFIDF_WEIGHT` / `RANKING_SIMILARITY_ENTITY_WEIGHT` (optional, default `0.5` / `0.5`)

How TF-IDF cosine similarity and entity-overlap similarity combine into MMR's single similarity signal.

## Thumbnail resolution

See the [Thumbnail Resolution](Thumbnail-Resolution) page for the SSRF-defense mechanics and full reasoning. **Treat any non-default value as unvalidated.**

### `THUMBNAIL_RESOLVER_REQUEST_TIMEOUT_SECONDS` (optional, default `10`)

Per-request HTTP timeout for fetching a linked page.

### `THUMBNAIL_RESOLVER_MAX_REDIRECTS` (optional, default `3`)

How many redirect hops `_fetch_html` will follow — each hop is re-validated against the SSRF safe-URL check before being followed.

### `THUMBNAIL_RESOLVER_MAX_RESPONSE_BYTES` (optional, default `2097152` = 2MB)

How much of a page's body is read looking for `og:image`/`twitter:image` meta tags.

## Penalties

The env vars below tune the `base_score` devalue penalties `pipeline_stages/penalties.py` composes into `penalty_multiplier` (post-shape is the one exception — no env vars, its knobs are the `post_shapes` DB table instead). See the [Penalties](Penalties) page for the box.

### `CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER` (optional, default `0.4`)

The `base_score` multiplier applied to a Bluesky reply to a different author, instead of excluding it outright the way Mastodon's equivalent context-dependent posts are.

### Bare link-share devaluation

See the [Context and Link-Share](Context-and-Link-Share#link_sharepy) page's `link_share.py` section and the [Ranking](Ranking#bare-link-share-devaluation) page for the full reasoning.

#### `LINK_SHARE_DEVALUE_MULTIPLIER` (optional, default `0.4`)

The `base_score` multiplier applied to a "bare link-share" — a post whose own text (URLs and hashtags stripped) is empty or a verbatim substring of its link card's title. Down-weighted, not excluded. Validated `0 < x ≤ 1` at startup.

#### `LINK_SHARE_MAX_ORIGINAL_CHARS` (optional, default `200`)

The ceiling on a post's own stripped text length for it to still count as a bare link-share — above this many characters the post has a take of its own and is never devalued, whatever the checks below say.

#### `LINK_SHARE_TITLE_OVERLAP_RATIO` (optional, default `0.85`)

Fuzzy fallback to the verbatim-substring check: the fraction of the author's own words (length > 2) that also appear in the card title. Catches a restated headline plus a trailing hashtag or emoji.

#### `LINK_SHARE_THIN_CAPTION_CHARS` / `LINK_SHARE_HASHTAG_BAG_RATIO` (optional, default `35` / `0.3`)

The card-independent trigger: a link is present, the author's own stripped words are at most `THIN_CAPTION_CHARS`, and hashtags over word count is at least `HASHTAG_BAG_RATIO`. Deliberately catches some genuine one-line hashtag-heavy human shares — the hashtag-bag gate keeps a plain "Happy birthday X! `<link>`" out.

### Syndication-domain demotion

See the [Ranking](Ranking#syndication-domain-demotion) page for the full reasoning.

#### `SYNDICATION_DEMOTE_MULTIPLIER` (optional, default `0.3`)

The `base_score` multiplier applied to a post (either platform) whose link host is on the `syndication_domains` table — dedicated RSS→social auto-posters and share-shorteners (`dlvr.it`, `ift.tt`, …). Down-weighted, not excluded. Validated `0 < x ≤ 1` at startup. The domain list is moderator-curated in the DB (see [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md)), not an env var.

### Aggregator-instance demotion

See the [Ranking](Ranking#aggregator-instance-demotion) page for the full reasoning.

#### `AGGREGATOR_DEMOTE_MULTIPLIER` (optional, default `0.3`)

The `base_score` multiplier applied to a post whose Mastodon home instance is on the `aggregator_instances` table (Flipboard's federating "magazine" accounts and similar syndicated-headline services). Down-weighted, not excluded. Validated `0 < x ≤ 1` at startup. Deliberately harder than the two multipliers above — an aggregator repost carries no original commentary at all. The instance list itself is moderator-curated in the DB (see [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md)), not an env var.

### Post-shape devaluation

See the [Ranking](Ranking#post-shape-devaluation) and [Bot Filter](Bot-Filter#post-shape-override) pages for the full reasoning.

`post_shape.py` holds a code registry of structured automated post patterns: `nowplaying` ("now playing on `<station>`" radio bots) and `promo` (prose-heavy marketing — content-farm / directory-CTA / referral / asset-store / listicle / B2B phrasing). The regex patterns and per-entity key extraction stay in code — `processing/` is one long-lived loop with no regex timeout, so a DB-sourced pattern would be an unmitigated ReDoS surface. There are **no env vars** for this stage.

The per-shape knobs live in the **`post_shapes` DB table**, loaded via `db.fetch_moderation_lists()`'s cache like the other moderator-curated lists (edit by hand in the Supabase SQL editor — see [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md)):

| column | meaning |
|---|---|
| `name` | the `post_shape.py` shape slug this row configures (`nowplaying`, `promo`) |
| `enabled` | `false` disables the shape entirely — no devalue, no `is_bot` override |
| `devalue_multiplier` | `base_score` multiplier on a match (`0 < x ≤ 1`); `1.0` = no devalue |
| `repeat_threshold` | matches from one `canonical_account_id` in the template-repeat window before `score_bot` forces `is_bot`; `NULL` = devalue only, never override |

A shape with **no row** falls back to its registry literals (`nowplaying`: `0.3` / `3`; `promo`: `0.35` / `6`).

### Political-content devaluation

See the [Ranking](Ranking#political-content-devaluation) page for the full reasoning. The exclude gate's own two thresholds live under [Political content exclude](#political-content-exclude) above, not here — a different, stricter mechanism.

#### `POLITICAL_DEVALUE_THRESHOLD` (optional, default `0.5`)

Minimum classifier score for a post to be devalued — the classifier's own natural decision boundary, not a tuned budget. Only checked on a post that survived the stricter exclude gate.

#### `POLITICAL_DEMOTE_MULTIPLIER` (optional, default `0.5`)

The `base_score` multiplier applied above that threshold. Down-weighted, not excluded. Validated `0 < x ≤ 1` at startup.

## Data retention

### `RETENTION_HOURS` (optional, default `24`)

How long `raw_posts` (and, via cascade, `processed_posts`) are kept before `cleanup_old_data()` deletes them — an alpha-stage storage cap, not a correctness requirement itself. Several other TTLs are keyed off this window by convention (see `CLAUDE.md`'s Data retention section) — most importantly `DEDUP_BAND_TTL_SECONDS` below, which `pipeline.py` actively checks against this at startup, refusing to start if dedup state would expire first.

### `DB_CLEANUP_CHUNK_SIZE` / `DB_CLEANUP_MAX_PER_CYCLE` (optional, default `5000` / `50000`)

`delete_old_raw_posts()` deletes rows past the `RETENTION_HOURS` cutoff in `DB_CLEANUP_CHUNK_SIZE`-row statements (oldest first, via `raw_posts_created_at_idx`) rather than one unbounded `DELETE` — a large backlog behind the cutoff (a retention-hours bump, or catching up after time away from the loop) could otherwise put hundreds of thousands of rows behind a single statement, risking Postgres's `statement_timeout`. Stops once a chunk matches fewer rows than the chunk size (nothing left) or `DB_CLEANUP_MAX_PER_CYCLE` total is reached for that cycle (more remains for the next one) — `cleanup_old_data()` runs every cycle with no interval gate, so a capped cycle just drains further on the next pass instead of one cycle running a delete marathon that starves everything else the loop needs to do.

## Deduplication

See the [Deduplication](Deduplication) page for the algorithm itself and the full reasoning behind each of these — this is a quick-reference summary only. **Treat any non-default value as unvalidated** until re-checked against real near-duplicate pairs.

### `DEDUP_NUM_PERM` / `DEDUP_NUM_BANDS` (optional, default `128` / `16`)

MinHash signature length, and how many LSH bands it splits into. `DEDUP_NUM_PERM` must be evenly divisible by `DEDUP_NUM_BANDS` — validated at startup, raising immediately on a bad combination rather than silently under-using part of the signature.

### `DEDUP_SHINGLE_SIZE` (optional, default `4`)

Word-window size for the shingles similarity is measured over.

### `DEDUP_JACCARD_THRESHOLD` (optional, default `0.7`)

The confirmation threshold applied to a full MinHash-estimated Jaccard similarity, once LSH banding has already produced a candidate pair.

### `DEDUP_URL_JACCARD_THRESHOLD` (optional, default `0.2`)

Lower confirmation threshold applied only to candidates reached via a shared normalized source URL rather than an LSH band match — catches cross-account syndication/campaign networks reposting the same link whose surrounding text falls short of `DEDUP_JACCARD_THRESHOLD`. See the [Deduplication](Deduplication) page's "second candidate path" section for the empirical basis behind `0.2`.

### `DEDUP_BAND_TTL_SECONDS` (optional, default `86400` = 24h)

How long dedup's Redis state (LSH bands, URL index, signatures, cluster mappings) lives. Must be at least `RETENTION_HOURS` in seconds — checked at startup, not just a "keep them in sync" convention — since a value *shorter* than actual retention would let a still-live post silently lose its dedup eligibility before it's deleted, a real correctness risk, not just a tidiness one.

## Bot Filter

See the [Bot Filter](Bot-Filter) page for the four scoring signals and the full reasoning behind each of these — this is a quick-reference summary only. **Treat any non-default value as unvalidated** until re-checked against real production data.

### `BOT_FILTER_VELOCITY_WINDOW_SECONDS` / `BOT_FILTER_VELOCITY_THRESHOLD` (optional, default `3600` / `15`)

The posting-velocity window, and posts/hour within it at which the velocity component maxes out. The threshold must be at least 1 (validated at startup — it's used as a divisor).

### `BOT_FILTER_SELF_DUP_TTL_SECONDS` (optional, default `86400` = 24h)

How long self-duplication cluster-membership state lives — matches [Deduplication](Deduplication)'s `DEDUP_BAND_TTL_SECONDS` by convention only, not an enforced correctness requirement the way that one is against `RETENTION_HOURS`.

### `BOT_FILTER_URL_DENSITY_CAP` / `BOT_FILTER_HASHTAG_DENSITY_CAP` / `BOT_FILTER_CAPS_RATIO_CAP` (optional, default `0.3` / `0.4` / `0.6`)

The density/ratio a post needs to reach for that lexical spam signal to fully max out. Each must be greater than 0 (validated at startup — all three are used as divisors).

### `BOT_FILTER_TEMPLATE_PREFIX_WORDS` / `BOT_FILTER_TEMPLATE_SUFFIX_WORDS` (optional, default `3` / `2`)

The skeleton window for template-repetition detection (see the [Bot Filter](Bot-Filter) page's Template repetition section).

### `BOT_FILTER_TEMPLATE_REPEAT_TTL_SECONDS` / `BOT_FILTER_TEMPLATE_REPEAT_THRESHOLD` (optional, default `86400` / `5`)

The rolling TTL for template-repeat counters, and same-skeleton repeats from one author before the template component maxes out. The threshold must be at least 1 (validated at startup — it's used as a divisor).

### `BOT_FILTER_VELOCITY_WEIGHT` / `BOT_FILTER_SELF_DUP_WEIGHT` / `BOT_FILTER_LEXICAL_WEIGHT` / `BOT_FILTER_TEMPLATE_WEIGHT` / `BOT_FILTER_BOT_SCORE_THRESHOLD` (optional, default `0.30` / `0.25` / `0.20` / `0.25` / `0.5`)

How the four components combine into `bot_score`, and the flag-as-bot cutoff.

## Topicality

See the [Topicality](Topicality) page for the algorithm itself and the full reasoning behind each of these — this is a quick-reference summary only. **Treat any non-default value as unvalidated** until re-checked against a real production sample.

### `TOPICALITY_TFIDF_TOP_K` (optional, default `3`)

How many of a post's top TF-IDF-weighted terms are averaged for its salience score. Must be at least 1 (validated at startup).

### `TOPICALITY_LENGTH_NORM_ALPHA` (optional, default `0.3`)

Exponent that discounts a post's raw TF-IDF salience by `token_count ^ ALPHA`, correcting a structural length bias (see the [Topicality](Topicality) page).

### `TOPICALITY_DIVERSITY_PENALTY_GAMMA` (optional, default `0.5`)

Exponent on a further discount by `(token_count / nnz) ^ GAMMA` — catches a long post dominated by one or a few repeated words, which the length discount alone misses (see the [Topicality](Topicality) page).

### `TOPICALITY_MIN_DISTINCT_TERMS` (optional, default `3`)

Distinct-term floor: a post with fewer than this many surviving distinct terms has its topicality scaled by `min(1, nnz / this)` and is denied the entity-burst boost — a near-wordless post (bare hashtag, link plus a word, emoji string) has no topic to score. Must be at least 1 (validated at startup — it's used as a divisor). `nnz >= this` is completely unaffected. See the [Topicality](Topicality) page.

### `TOPICALITY_BURST_THRESHOLD` / `TOPICALITY_BURST_BOOST_WEIGHT` / `TOPICALITY_BURST_TTL_SECONDS` (optional, default `5` / `1.0` / `10800`)

How many mentions within the burst window count as "fully bursting" (must be at least 1 — validated at startup, it's used as a divisor), how much a fully-bursting entity boosts a post's score, and how long the burst window itself is.

### `TOPICALITY_ENTITY_KEY_MAX_LEN` (optional, default `100`)

Redis key truncation length for entity names — spaCy NER can produce long multi-word entity strings with no length bound otherwise.

### `TOPICALITY_RELEVANT_ENTITY_LABELS` (optional, default `PERSON,ORG,GPE,LOC,FAC,EVENT,NORP,WORK_OF_ART`)

Comma-separated spaCy entity labels treated as topic-relevant, excluding calendar/quantity-flavored ones (`DATE`, `CARDINAL`, `MONEY`, etc.).
