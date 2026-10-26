# Processing infrastructure

The `infra/` supporting code under `processing/src/` — everything that isn't a pipeline *stage* but keeps the service running, observable, and within its resource limits: Postgres access, the Redis-capacity guard, the heartbeat and degradation signals, the status endpoint, the model registry, coordinated-network detection, and the Redis client. This page covers the *mechanism*; the orchestration that calls these lives on the [Pipeline Internals](Pipeline-Internals) page, and per-variable tuning reasoning on [Configuration: processing](Configuration-Processing).

- [`infra/db.py`](#infradbpy)
- [`infra/redis_guard.py`](#infraredis_guardpy)
- [`infra/heartbeat.py`](#infraheartbeatpy)
- [`infra/degradation.py`](#infradegradationpy)
- [`infra/status_server.py`](#infrastatus_serverpy)
- [`infra/model_store.py`](#inframodel_storepy)
- [`infra/corpus_store.py`](#infracorpus_storepy--the-text-corpus)
- [`infra/network_detector.py`](#infranetwork_detectorpy)
- [`infra/redis_client.py`](#infraredis_clientpy)

## `infra/db.py`

Every Postgres read/write `processing/` does, over a shared connection pool (`DB_POOL_MIN_SIZE`/`DB_POOL_MAX_SIZE`, validated at startup so a misconfigured pair fails fast with a clear message rather than however `psycopg_pool` itself would report it).

**No try/except anywhere in this file, deliberately.** Contrast with `dedup.py`/`bot_filter.py`'s Redis calls (each degrades to a documented safe default on failure — see their own wiki pages): a Postgres write here *is* the actual deliverable of most pipeline stages (`upsert_processed_posts`, `update_rank_scores`, `mark_moderation_checked`, `purge_blocked_authors`, etc.), so silently swallowing a write failure would mean a cycle claims success while having done nothing — a more deceptive failure than the crash this file's current behavior produces instead. See CLAUDE.md's Service resilience section.

### `fetch_unprocessed_posts`: two performance-driven decisions

Fetches newest-created-first, not FIFO. Under a deep backlog (ingestion outpacing processing), oldest-first would spend all its time on posts already at the retention edge — they'd get a `rank_score` and be cascade-deleted by `cleanup_old_data()` moments later, before `/feed` could ever serve them. Newest-first guarantees fresh content is always processed first; a post that never gets reached before it ages out was never going to make a useful feed entry anyway (MMR's `recency_decay` would have suppressed it too).

The query uses `WHERE NOT EXISTS (SELECT 1 FROM processed_posts p WHERE p.raw_post_id = r.id)`, not the seemingly-equivalent `LEFT JOIN processed_posts p ON ... WHERE p.id IS NULL`. At real production scale this isn't a stylistic choice: the `LEFT JOIN` form risks `QueryCanceled: statement timeout`, because Postgres's planner can badly misestimate that anti-join's selectivity and pick a full `Parallel Seq Scan + Hash Join + Sort` over both tables instead of walking `raw_posts_created_at_idx` newest-first and stopping at `LIMIT`. `NOT EXISTS` gives the planner a much clearer anti-join signal — confirmed via `EXPLAIN` to correctly pick a `Nested Loop Anti Join` over the same index plus `processed_posts_raw_post_id_key` (index-only), the same result set and `ORDER BY`/`LIMIT`, dramatically cheaper by the planner's own cost estimate. Worth remembering if a future query here ever looks like it should be a `LEFT JOIN ... WHERE NULL` — that shape has a real, specific failure mode at this table's scale.

### Batched writes

`upsert_processed_posts` and `update_rank_scores` both chunk into fixed-size statements (`DB_UPSERT_PROCESSED_POSTS_CHUNK_SIZE`, `DB_RANK_SCORE_UPDATE_CHUNK_SIZE`) rather than either one round trip per row or one unbounded giant statement. One-row-at-a-time would risk a real production crash for `update_rank_scores` specifically — `refresh_rankings` can touch thousands of posts in a single cycle, and even modest per-round-trip latency compounds into minutes at that volume, all inside one process cycle with nothing else able to run. Chunking keeps query size and param count bounded regardless of how large a cycle's batch or the eligible ranking pool grows. `mark_moderation_checked` reuses `DB_RANK_SCORE_UPDATE_CHUNK_SIZE` rather than adding its own constant — same batch class of operation (a chunked `VALUES`-join `UPDATE` touching one column), no reason for a separate tunable.

`upsert_processed_posts` is not a plain multi-row `VALUES` `INSERT`: it's `INSERT INTO processed_posts (…) SELECT … FROM (VALUES …) AS v(…) WHERE EXISTS (SELECT 1 FROM raw_posts r WHERE r.id = v.raw_post_id) ON CONFLICT …`. A `raw_post` can be deleted between `run_cycle` fetching it and this write landing — `ingestion/`'s Bluesky adult-label backstop retroactively deletes a post mid-scoring — and a plain `INSERT` would then FK-violate on `processed_posts_raw_post_id_fkey` and, given this file's no-try/except rule, crash-loop the process. The `WHERE EXISTS` drops any such vanished row from the batch atomically: a moderation-deleted post simply gets no `processed_posts` row. `update_rank_scores` is an `UPDATE` keyed by `raw_post_id`, so a since-deleted row just updates nothing — no analogous guard needed.

### `fetch_moderation_lists()`'s cache

`fetch_suppressed_terms`, `fetch_suppressed_domains`, and `fetch_aggregator_instances` each load their entire table (all small, moderator-curated) rather than querying per-post — cheaper than a per-post query regardless of cadence. Calling all three fresh on every `run_cycle()` invocation would mean three whole-table `SELECT`s on every processing cycle — which under a real backlog can run every few seconds, bounded only by `PROCESSING_BACKLOG_BUFFER_SECONDS` — for tables that only a manual moderator edit ever changes. `fetch_moderation_lists()` combines the three into one cached tuple, refreshed at most every `MODERATION_LISTS_REFRESH_SECONDS` (default 60s, see [Configuration: processing](Configuration-Processing)) rather than on every call. A moderator's edit still takes effect with no service restart or code deploy — just within one cache window instead of the very next cycle. `blocked_authors` is not in this tuple — `processing/` never checks it per-post; `ingestion/` keeps its own separate `blocked_authors` cache of the same shape, reading the same `MODERATION_LISTS_REFRESH_SECONDS` (see [Configuration: ingestion](Configuration-Ingestion) and the [Pipeline Internals](Pipeline-Internals) page's hard-exclude section), and `purge_blocked_authors()` reads the table live. See `CLAUDE.md`'s Content moderation section for the moderation policy these tables encode; this is just the fetch shape.

### `fetch_unchecked_bluesky_posts`

Feeds `pipeline.recheck_moderation()`: `WHERE r.source = 'bluesky' AND p.moderation_checked_at IS NULL`, newest-created-first (same reasoning as `fetch_unprocessed_posts` above — a post that ages out before ever being swept was never going to be useful to sweep). No time window needed on top of the `IS NULL` check — `moderation_checked_at` is set exactly once and never re-derived, the same contract `generated_thumbnail_url` already follows, so a row leaving this result set is permanent, not a matter of falling outside some rolling window.

### `fetch_cluster_candidates`: promoted columns over JSON extraction

Coordinated-bot-network detection: a full-table aggregate over `raw_posts`, structurally different from every other per-post read in this module and deliberately called on a much slower cadence than a normal cycle (`NETWORK_DETECTION_INTERVAL_SECONDS`, see [`infra/network_detector.py`](#infranetwork_detectorpy)). Clusters Mastodon accounts by home domain (the part of `author_id` after `@`) whose *real* account-creation date falls within a tight span, with a volume floor so a handful of low-activity accounts on a big shared instance never gets flagged.

Reads `mastodon_account_created_at` — a real column, populated at ingestion time from Mastodon's own `account.created_at` — rather than extracting `raw_json->'account'->>'created_at'` at query time: that JSON-path extraction across the full Mastodon population would time out in production. Promoting a frequently-queried field out of `raw_json` into a real column is the same pattern `text`/`lang`/`author_id` already follow, not a one-off workaround. Deliberately not "when we first saw a post from them" — that's retention-windowed and would look artificially clustered for every account regardless of true age.

`upsert_flagged_clusters`'s `ON CONFLICT` clause deliberately never touches `dismissed_at` — a moderator's dismissal of a false positive survives a later refresh (the cluster's counts still update) rather than silently re-appearing every run.

### Parameters

- **`DB_POOL_MIN_SIZE`** / **`DB_POOL_MAX_SIZE`** (default `1` / `5`) — connection pool bounds. `DB_POOL_MIN_SIZE` must not exceed `DB_POOL_MAX_SIZE` (validated at startup).
- **`DB_UPSERT_PROCESSED_POSTS_CHUNK_SIZE`** (default `500`) / **`DB_RANK_SCORE_UPDATE_CHUNK_SIZE`** (default `1000`) — batched-write chunk sizes; see [Configuration: processing](Configuration-Processing).

## `infra/redis_guard.py`

Proactive Redis-capacity guard, called once per cycle (`pipeline.py`'s `enforce_redis_capacity()`, from `main.py`) before that cycle's dedup/bot-filter writes land. See `CLAUDE.md`'s Redis capacity section for the full list of what gets cleared and why — this section only covers the mechanism.

### Why the real config values live in `config.py`, not here

`enforce(max_bytes, soft_limit_ratio)` takes both as parameters, with `DEFAULT_MAX_BYTES`/`DEFAULT_SOFT_LIMIT_RATIO` module constants as fallbacks for a bare call (tests, a REPL). In production, `pipeline.py`'s `enforce_redis_capacity()` always calls `redis_guard.enforce(config.REDIS_MAX_BYTES, config.REDIS_SOFT_LIMIT_RATIO)` explicitly — both values are operator-configured facts (the self-hosted instance's own byte cap, and how close to it is safe) that can change independently of a deploy, threaded through from `config.py` rather than each living as a separate, redundant env var local to this module.

### The soft-limit check and what gets cleared

`enforce` estimates current usage via `estimate_used_memory_bytes()` and logs the ratio every cycle for visibility. Once usage crosses `soft_limit_ratio` of `max_bytes`, it clears `EXPENDABLE_KEY_PATTERNS` — a short, deliberately curated list (just `cluster:*:authors` today), not a simple tunable, since the wrong pattern here is a correctness risk, not just a tuning miss. Dedup's own state (`lsh:band:*`, `mh:*`, `dedup:cluster:*`) is never touched: silently losing it would let duplicate content back into the feed unnoticed, a worse failure mode than the loud crash this guard exists to prevent in the first place.

`clear_expendable_data` walks each pattern with a paginated `SCAN`/`DELETE` (`_scan_delete`, bounded by `REDIS_GUARD_SCAN_COUNT`'s `COUNT` hint) rather than `KEYS` — `SCAN` doesn't block Redis while it runs, which matters on an instance already near its capacity limit.

### `estimate_used_memory_bytes()` — why it doesn't just read `INFO memory`

`INFO memory`'s `used_memory` field is deliberately not used — untested against the self-hosted instance's own reporting, so trusting it is optional future work rather than assumed. `DBSIZE` and `MEMORY USAGE <key>` are the values this instead relies on, so `estimate_used_memory_bytes()` computes `DBSIZE * (a fresh sampled average of real MEMORY USAGE reads across up to REDIS_GUARD_MEMORY_SAMPLE_SIZE keys from one unfiltered SCAN batch)`. Never a hardcoded bytes-per-key constant — the key-size mix (`mh:*`'s ~700-byte MinHash signatures dominate per `CLAUDE.md`'s Redis capacity section, but `lsh:band:*`/`dedup:cluster:*`/`dedup:url:*`/`botvel:*`/`cluster:*:authors`/`tmpl:*` all coexist at very different sizes) can drift as traffic composition or dedup config changes, and a stale manual constant risks degrading silently the same way a stale `INFO memory` read would. `dbsize == 0` short-circuits to `0` directly (nothing to sample); an empty sample despite `dbsize > 0` returns `None` (unknown, not "zero used") rather than risk a false-negative read. The `MEMORY USAGE` calls for the whole sample are pipelined into one round trip, not one call per key — same discipline as `dedup.py`/`bot_filter.py` — which is what keeps a large sample cheap enough to run every cycle.

A small sample size risks badly undercounting the true average on a skewed keyspace: `lsh:band:*` alone can outnumber `mh:*` 5.6:1 (611,301 vs. 109,114 keys, in one measured snapshot), and both are a small minority of the full keyspace once the smaller counter-type keys are counted — a random 100-key sample can easily draw few or no `mh:*` keys (the heaviest payload type). `REDIS_GUARD_MEMORY_SAMPLE_SIZE` defaults to `2000` for this reason; `REDIS_SOFT_LIMIT_RATIO` (`0.70`) carries margin against whatever sampling error remains at that size.

### Parameters

- **`REDIS_MAX_BYTES`** (default `5368709120` = 5GB, tracking `goodgorithm-redis`'s `--maxmemory 5gb` on its 8GB container) — lives in `config.py`. Must be greater than 0 (validated at startup — it's a divisor in the usage-ratio calculation).
- **`REDIS_SOFT_LIMIT_RATIO`** (default `0.70`) — also `config.py`, same cross-module reasoning as `REDIS_MAX_BYTES`.
- **`REDIS_GUARD_SCAN_COUNT`** (default `500`) — local to this module; the `SCAN` `COUNT` hint used by `clear_expendable_data`.
- **`REDIS_GUARD_MEMORY_SAMPLE_SIZE`** (default `2000`) — local to this module; how many keys `estimate_used_memory_bytes()` samples per check.
- **`REDIS_GUARD_INTERVAL_SECONDS`** (default `30`) — read directly in `main.py`, not this module; how often the main loop calls `enforce_redis_capacity()` at all.

## `infra/heartbeat.py`

A single `ping(url, failed=False)` function — fire-and-forget `GET` to a dead-man's-switch monitor (e.g. Healthchecks.io), swallowing any failure. `failed=True` targets `<url>/fail` instead, Healthchecks.io's explicit-failure endpoint; `main.py` passes `failed=bool(degradation.snapshot())`, so the heartbeat is also how a degraded-but-running process pages. See `CLAUDE.md`'s Monitoring & observability section for *why* it's called where it's called (specifically: after every stage of a cycle completes without raising, deliberately outside any try/except, since an unhandled exception crashing the process before that line *is* the missed-ping signal the monitor needs to see) — that reasoning doesn't belong here, the function itself has nothing more to it. `main.py` calls `degradation.record_cycle_success()` at this exact same point, immediately before `ping()`; the degradation state itself is covered below.

### Parameters

- **`HEARTBEAT_PING_TIMEOUT_SECONDS`** (default `5`) — HTTP timeout for the ping request.

## `infra/degradation.py`

In-memory, process-local "what's degraded right now" state — not a durable log, cleared on restart by design, since it answers "is anything degraded currently," not "what degraded historically" (that's what logs are for). `record(subsystem, message)` is called from a Redis call site's except block instead of a bare `logger.warning` — it still logs (nothing lost), but also makes the failure readable by `infra/status_server.py` without waiting for someone to go looking through logs first. `clear(subsystem)` is called on a subsequent successful call to the same subsystem, so a resolved outage doesn't stay reported as degraded forever. `record_cycle_success()` is called from `main.py` at the exact same point as `heartbeat.ping()` (see above) — the status endpoint's "not degraded" case means "not degraded since this cycle," not just "never degraded since process start."

`cycle_staleness_message(threshold_seconds, started_at, now=None)` is the pure helper `status_server.py` uses to turn a *stale* last-successful-cycle into a degradation signal — a loop that wedged (a stage hanging with no timeout) never reaches `record_cycle_success()` yet never raises either, so it's invisible to both the heartbeat and `snapshot()`. It returns a human string (`"no successful cycle in 22m"`) once the last success — or `started_at`, before any cycle has completed, which gives a fresh deploy a grace window — is older than the threshold.

## `infra/status_server.py`

A `ThreadingHTTPServer` started in a background daemon thread from `main.py` (right after `config.validate()`, before entering the loop) so it never blocks the loop itself and never prevents process shutdown on its own. Not started in `--once` mode — a one-shot CLI run has nothing worth serving status for. Python's built-in `http.server`, not a new framework dependency, for one static route.

Serves `GET /health` with `degradation.snapshot()`, `degradation.last_cycle_success_at()`, each model-backed stage's `*_METHOD`/`*_MODEL_LOADED_VERSION` pair — `political_model`, `political_centroid`, `quality_model` (the resolved R2 version string, held as a module global alongside the method name so it's readable after `load_model()` returns), and a `config` block of public/safe values (`REDIS_MAX_BYTES`, `REDIS_SOFT_LIMIT_RATIO`, `r2_configured()`, the cadence intervals from `main.py`'s argparse defaults). Never exposes anything from `config.py`'s secrets list, including `HEARTBEAT_URL_PROCESSING` — not a credential in the traditional sense, but an unguessable bearer-token-style URL that would let anyone spoof this service's own dead-man's-switch ping if leaked. See CLAUDE.md's Service resilience section — this is explicitly a fast first-look, not a log replacement.

The top-level `status` field is `"degraded"` when `snapshot()` is non-empty **or** `cycle_staleness_message` fires (against `STATUS_STALE_CYCLE_SECONDS`, default 900) — the stale-cycle case adds a synthetic `degraded.cycle` entry so a reader scans one place. `GET /health` always returns HTTP `200` (it's Railway's deploy-time `healthcheckPath` for this service; a degraded process is still deliberately running and must not fail its own deploy). A sibling `GET /health/strict` serves the identical body but with HTTP `503` when `status` is `"degraded"`, mirroring `ingestion/`'s endpoint of the same name. `processing/` has no public domain, so no external monitor polls it — degradation pages through the heartbeat's `/fail` ping instead (see above). **`/health/strict` is monitoring-only — never set it as a `healthcheckPath`.** The body is emitted as compact JSON (`separators=(",", ":")`), byte-compatible with `ingestion/`'s `JSON.stringify` output on the `"status":"..."` marker.

## `infra/model_store.py`

See `CLAUDE.md`'s Text classifier conventions section and the `release-quality-classifier` skill for the versioning scheme itself (immutable `<prefix>/<version>/` artifacts, one atomically-flippable `<prefix>/latest.json` pointer) and why it's the reference pattern to extend rather than fork. The one mechanism worth calling out here: `ModelStore` is a `Protocol`, not a base class `R2ModelStore` inherits from — `political_model.py`/`political_centroid.py`/`quality_model.py`'s `load_model(store: ModelStore | None = None)` functions take one as an optional parameter, so tests substitute a fake store (see `test_quality_model.py`'s `FakeModelStore`) without touching R2 or boto3 at all, while production code just omits the argument and gets whatever `default_store(prefix)` selects.

`default_store(prefix)` picks the one configured model source: `LocalDirModelStore` when `LOCAL_MODELS_DIR` is set, `R2ModelStore` when the `R2_MODELS_*` set is complete, and `None` (every model-backed stage fails open) when neither is. Both set is ambiguous about which models the service runs, so `config.validate()` refuses to start and `default_store` itself raises rather than choosing. `LocalDirModelStore` reads `<LOCAL_MODELS_DIR>/<key>` from disk under exactly the bucket's layout (`<prefix>/<version>/<artifact>` plus `<prefix>/latest.json`), so the loaders don't know or care which store they got. `processing/scripts/fetch_local_models.py` fills that directory from the models' public GitHub Releases (newest `<prefix>-v<N>` per model, or `--version <prefix>=v<N>` to pin one) — see [Local Development](Local-Development).

No tunable constants live in this module — R2 credentials (`R2_MODELS_*`) and `LOCAL_MODELS_DIR` are already in `config.py`, and there's no local timeout/retry knob to expose (boto3's own client defaults apply). The boto3 S3 client construction itself lives in `infra/r2.py` (`client(account_id, access_key_id, secret_access_key)`), shared with `infra/corpus_store.py` — the two use different credential sets and different buckets.

## `infra/corpus_store.py` — the text corpus

`processing/` writes the text of feed-eligible posts to a long-lived corpus in a dedicated R2 bucket (`goodgorithm-corpus`) — the substrate for a future domain-matched embedding. Nothing consumes it yet; it is only being accumulated. It has its own credential set (`R2_CORPUS_*` in `config.py`) separate from the models bucket, and the whole thing is inert unless `CORPUS_EXPORT_ENABLED` is set **and** all four `R2_CORPUS_*` vars are present — so staging and local dev never accumulate a corpus; production opts in.

### The export sweep — `pipeline.export_corpus()`

Same interval-driven shape as the resolver sweeps: a bounded batch of pending rows, do the work, mark done via a nullable `processed_posts.exported_at` (the `add_processed_posts_exported_at` migration, set once, never re-derived — same contract as `moderation_checked_at`). **Near-duplicate crossposts and syndicated reposts are kept**, not collapsed to the LSH representative the way the feed does — each record carries `is_dedup_canonical` (and `dedup_cluster_id`), so a training run filters to canonical text for MLM/contrastive or keeps everything for the natural frequency distribution frequency-based methods want. Each batch is grouped by `(source, processed_at date)` into one gzipped NDJSON object per group at `raw/YYYY/MM/DD/<source>-<epoch>-<uuid>.ndjson.gz`. `exported_at` is written only for rows whose R2 PUT actually succeeded, so a failed object is picked up again next sweep. Each record is raw post text plus `source`, `created_at`, `pipeline_version`, `dedup_cluster_id`, `is_dedup_canonical` — deliberately no `quality_score` (circular for training the project's own models), no author, no engagement.

The candidate query's partial index (`processed_posts_export_pending_idx`) is `WHERE exported_at IS NULL` — no `is_dedup_canonical` predicate — so a bare `exported_at IS NULL` sweep stays an index scan (already ordered by `processed_at`, `LIMIT` stops early) rather than a full-table scan.

### The maturity delay — `EXPORT_CORPUS_MIN_AGE_HOURS`

Three retroactive-exclusion paths can remove a post *after* it's scored: `moderation_recheck`'s one-shot Bluesky label check, `ingestion/`'s real-time label stream, and `purge_blocked_authors` (which re-runs forever). Rather than hook every one of them to also rewrite the corpus, the sweep simply holds a post back until it has survived `EXPORT_CORPUS_MIN_AGE_HOURS` (default 6) — long enough for all three to have fired, and still far inside the 24h retention window. Bluesky rows additionally require `moderation_checked_at IS NOT NULL`. The candidate query orders **oldest-first** (unlike the resolvers' newest-first): this sweep races retention, so it drains toward the delete cutoff. The residual — an author blocked 6–24h after posting *and* after the post was archived — is rare, text-only, and already gone from the live feed.

### Compaction — `pipeline.compact_corpus()`

Checked once per UTC day, on the first loop iteration at or after `COMPACT_CORPUS_DAILY_HOUR_UTC` (default 4) and on the first iteration after any restart — a fixed elapsed-seconds interval would reset on every `processing/` restart and never reach a month scale. For each complete month with no shard yet it streams that month's `raw/` objects, drops **exact-text** duplicates (a 16-byte hash of `text.strip()` per unique post held in memory for the month), and writes one `shards/YYYY-MM.ndjson.gz`. This is what makes the export sweep's exactly-once semantics a non-issue — a re-export inside the retry window, a mid-batch restart, a stray write, or the same text from two sources all collapse here. It keys on text only, so genuinely identical text collapses while a near-duplicate with *different* text (the bulk of what the sweep now keeps) stays. A completed month never gains new `raw/` objects, so a month that already has a shard is skipped, making the daily check a couple of list calls on every day except the one after a month rolls over. `raw/` objects are not deleted; a consumer reads `shards/` plus the current month's `raw/`.

## `infra/network_detector.py`

Coordinated-bot-network detection: surfaces candidate clusters for a moderator to review, never auto-blocks anything — same human-decided precedent as the `blocked_authors` moderation blocklist. Called on a much slower cadence than a normal cycle (`NETWORK_DETECTION_INTERVAL_SECONDS`, see [Configuration: processing](Configuration-Processing)), since both its aggregates are full-table, structurally heavier than any per-post check. Two paths, both writing to `flagged_author_clusters` through the same `record_clusters`/`upsert_flagged_clusters`: the Mastodon home-instance path (`detect_clusters`), and the Bluesky funnel-network path (`detect_bluesky_funnel_cluster`).

### Why account-creation-date clustering, not just "many accounts, one domain"

The obvious-looking signal — many accounts sharing a Mastodon home domain — doesn't work on its own: large legitimate instances and bridge domains (a single popular instance, or Bridgy Fed's bridge domain used by thousands of individually-bridged real Bluesky users) can each have several thousand distinct posting accounts on one domain, which would trip any bare "N+ accounts, one domain" rule on completely ordinary traffic. The actual distinguishing signal this module uses instead: many same-domain accounts whose *real* Mastodon account-creation dates cluster tightly — a sudden batch of new accounts, not "when we first saw a post from them" (which is retention-windowed and would look artificially clustered for every account regardless of true age; see [`infra/db.py`](#infradbpy)'s `mastodon_account_created_at` promoted-column note).

`detect_clusters`/`record_clusters` surface this kind of pattern automatically rather than relying on a moderator noticing one suspicious post and manually investigating to find the rest. The detection thresholds below aren't calibrated against a confirmed real case — treat them as starting points (see Parameters below).

### The Bluesky funnel-network path

Bluesky has no home instance to cluster on and no account-creation timestamp, so `detect_bluesky_funnel_cluster`'s unit is "every DID that posted the coordinated funnel shape in the window" — a funnel call-to-action phrase plus an adult/funnel hashtag bag, the same `util/bluesky_funnel.py` vocabulary `content_filter.has_bluesky_funnel_shape` uses (see the [Content Filtering](Content-Filtering) page). It writes **one** row to `flagged_author_clusters` under the synthetic key `home_domain = 'bluesky:funnel-network'` — that table keys on `home_domain TEXT NOT NULL UNIQUE`, and there is exactly one known network; a second distinct one would take a second synthetic key. `earliest_/latest_account_created_at` carry the matched posts' `created_at` range for this row-type (those columns are `NOT NULL`). `record_clusters`/`upsert_flagged_clusters` are shared with the Mastodon path, so a moderator's `dismissed_at` survives a refresh — but with one row for the whole signal, setting it silences all Bluesky funnel detection, so the intended action is bulk-blocking the DIDs (see `doc/MODERATION.md`).

Its adult-hashtag threshold is deliberately looser than `content_filter`'s per-post hard exclude: by the time this hourly aggregate runs, `run_cycle` has already deleted the flagrant posts from `raw_posts`, so this bar re-identifies the same accounts through their weaker, still-present posts (a CTA phrase plus a couple of adult tags).

### Parameters

**Starting points, not empirically tuned** — treat any value, default or otherwise, as unvalidated until this has run against real data for a while.

- **`NETWORK_DETECTOR_MIN_CLUSTER_ACCOUNTS`** (default `5`) — minimum distinct accounts on one home domain to be a candidate cluster.
- **`NETWORK_DETECTOR_MAX_ACCOUNT_CREATION_SPAN_DAYS`** (default `14`) — how tightly those accounts' creation dates must cluster.
- **`NETWORK_DETECTOR_MIN_CLUSTER_POST_COUNT`** (default `50`) — volume floor, so a handful of low-activity accounts on a big shared instance never gets flagged.
- **`NETWORK_DETECTOR_BLUESKY_FUNNEL_WINDOW_HOURS`** (default `24`) — the funnel path's `created_at` lookback; effectively capped at 24h by retention.
- **`NETWORK_DETECTOR_BLUESKY_FUNNEL_MIN_ADULT_HASHTAGS`** (default `2`) — per-post adult-tag floor for the funnel path; lower than `CONTENT_FILTER_FUNNEL_MIN_ADULT_HASHTAGS` on purpose (see above).
- **`NETWORK_DETECTOR_BLUESKY_FUNNEL_MIN_DIDS`** (default `5`) — minimum distinct DIDs for the funnel cluster row to be written.

## `infra/redis_client.py`

A lazy singleton wrapper around `upstash_redis.Redis` (`get_client()`), constructed once per process from `config.UPSTASH_REDIS_REST_URL`/`UPSTASH_REDIS_REST_TOKEN`. Nothing else to it — no tunables, no retry/backoff logic of its own.

## How this evolves

This page describes `processing/`'s `infra/` code as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
