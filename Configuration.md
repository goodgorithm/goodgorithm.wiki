# Configuration

Every environment variable each service reads, what it controls, and why the default is what it is. Variable *names* are also listed in `.env.example` at the repo root — this page is where the reasoning behind each one lives, so code comments can stay short and point here instead of re-explaining it inline every time.

Real values are never committed anywhere — they're set per-service, per-environment in Railway (or a local `.env` for development). See the [Infrastructure](Infrastructure) page for the hosting setup these plug into.

This page is filled in module by module.

## `ingestion/`

Every numeric var below is parsed through a shared `parseNumberEnv` helper: an unset var falls back to its default, but a var that's set to something non-numeric (or left blank) throws at startup rather than silently becoming `NaN`/`0`. A typo in Railway will fail the deploy's health check immediately instead of misbehaving in a hard-to-diagnose way at runtime.

### `DATABASE_URL` (required)

Postgres connection string. Ingestion can't start without it — checked at boot, before any connection is opened.

### `BLUESKY_SAMPLE_RATE` (optional, default `1.0`)

Randomly drops a fraction of incoming Jetstream posts before they're ever written to `raw_posts`. `1.0` keeps everything; `0.06` keeps roughly 1 in 17.

Bluesky Jetstream's full firehose runs at a far higher volume than `processing/` can score in real time. Keeping every post just means an ever-deepening backlog, where posts age past the 24-hour retention window before processing ever reaches them — so throttling at ingestion time, rather than letting the backlog grow unbounded, is the fix. The right value is a function of two numbers that both drift over time: Jetstream's actual post volume, and `processing/`'s actual scoring throughput. Re-derive it from current numbers rather than trusting an old one — pull a short live sample of Jetstream volume, check `processing/`'s recent cycle throughput from its logs, and size the rate so sampled-in volume stays comfortably under capacity (a margin of a few tens of percent, not zero — throughput and volume both vary hour to hour).

Mastodon's polled volume is small enough in comparison that it isn't throttled at all.

### `BLUESKY_RECONNECT_BASE_MS` / `BLUESKY_RECONNECT_MAX_MS` (optional, default `5000` / `60000`)

Exponential-backoff bounds for both Bluesky WebSocket connections (`bluesky.ts`'s Jetstream firehose and `blueskyLabels.ts`'s moderation-label stream) — first retry after `BASE_MS`, doubling on each subsequent failed attempt, capped at `MAX_MS`. One pair of variables controls both connections; they're not tuned independently today.

Widen the gap between these (or raise the base) if reconnect attempts are ever hitting Bluesky-side rate limiting; narrow it if a connection needs to recover faster after a brief, known-transient drop.

### `BLUESKY_ADULT_LABEL_VALUES` (optional, default `porn,sexual,graphic-media,nudity`)

Comma-separated override for which Bluesky global label values count as adult content (see the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section). Lets ops react to a new Bluesky label value without a redeploy.

Read independently by two services checking two different things — `ingestion/`'s `blueskyLabels.ts` (moderation-service-applied labels, from the label stream) and `processing/`'s `content_filter.py` (self-applied labels, embedded directly in the post record) — same env var name in both, each with its own `config`/`process.env` read and its own default. Railway doesn't share env vars across services, so a non-default value needs setting in *both* services' variables to keep them in sync — same name, but not automatically linked.

### `BLUESKY_BOT_LABEL_VALUE` (optional, default `bot`)

Override for which Bluesky global label value `blueskyLabels.ts` treats as "this account is automated" (routed to `blocked_authors`, not a post deletion).

### `DISABLE_LABEL_FILTER` (optional, unset = enabled)

Kill switch for `blueskyLabels.ts`'s connection to Bluesky's moderation-label stream only — set to any value to disable it without touching the primary Jetstream/Mastodon ingestion paths. Useful if that specific connection starts misbehaving in production and needs to be turned off without a full redeploy. Does not affect the hashtag/self-label/spoiler-text hard-excludes in `processing/src/pipeline_stages/content_filter.py`, which run independently.

### `BLUESKY_PENDING_EXCLUSION_TTL_MS` (optional, default `30000`)

How long `ingestion/src/pendingExclusions.ts` remembers a moderation-label delete that found no matching row yet, in case `bluesky.ts`'s own Jetstream-driven insert for that exact post is still in flight — real insert-latency gaps run a few seconds, so this default gives real headroom above that. Raise it if `[bluesky] skipped insert for ... -- pending exclusion` log lines stop appearing where `[bluesky-labels] ... -> marked pending exclusion` ones did moments earlier, which would suggest the real race window is wider than this TTL covers.

### `MASTODON_INSTANCES` (optional, default the current 8-instance list)

Comma-separated list of Mastodon instance domains to poll. See the [Mastodon](Mastodon) page's Instance selection section before adding one — a candidate needs to be individually verified for both open public-timeline access and content-policy fit, not added because it's popular.

### `MASTODON_POLL_INTERVAL_MS` / `MASTODON_REQUEST_TIMEOUT_MS` (optional, default `30000` / `10000`)

How often each instance's public timeline is polled, and how long a single poll request waits before timing out. One pair of values applies to every instance in `MASTODON_INSTANCES`.

### `MASTODON_DEGRADED_ERROR_RATIO` (optional, default `1.0`)

Fraction of currently-polled Mastodon instances that must be erroring for `/health`'s `status` (and `/health/strict`'s `503`) to report `"degraded"`. `1.0` = all of them: only a systemic polling failure counts, not one or two public instances flaking — that's routine and stays visible only in the per-instance `mastodon` map. Set `0.5` for "majority". Must be in `(0, 1]` (validated at startup). See the [Ingestion Internals](Ingestion-Internals) page's `computeStatus` section.

### `HEARTBEAT_URL_INGESTION` (optional) / `HEARTBEAT_INTERVAL_MS` (optional, default `300000`)

Dead-man's-switch ping URL (e.g. a Healthchecks.io check) and how often to check whether to ping it. Unset URL means no heartbeat is sent — never blocks startup either way. Pings only if at least one post was actually inserted since the last check, since a quiet zero-insert window is exactly the failure this exists to catch (see the [Infrastructure](Infrastructure) page's Monitoring section).

## `processing/`

Grouped by concern below, since this service has grown the most variables of the three.

### Core service

#### `DATABASE_URL` (required)

Postgres connection string. Checked by `config.validate()` before the service starts — the same required-credentials pattern as `ingestion/`.

#### `REDIS_URL` (required)

Connection string (standard `redis://` protocol) for the self-hosted Valkey instance running as its own Railway service on the private network. Every ephemeral/TTL'd piece of state this service keeps — dedup's LSH bands and MinHash signatures, bot-filter's velocity/self-dup tracking, topicality's entity-burst counters — lives here; Postgres holds every durable result.

### Database

See the [Pipeline Internals](Pipeline-Internals#infradbpy) page's `infra/db.py` section for the query-planner story and batching mechanics behind these.

#### `DB_POOL_MIN_SIZE` / `DB_POOL_MAX_SIZE` (optional, default `1` / `5`)

Connection pool bounds. `DB_POOL_MIN_SIZE` must not exceed `DB_POOL_MAX_SIZE` (validated at startup).

#### `DB_UPSERT_PROCESSED_POSTS_CHUNK_SIZE` / `DB_RANK_SCORE_UPDATE_CHUNK_SIZE` (optional, default `500` / `1000`)

Row counts per chunked multi-row `INSERT`/`UPDATE` statement for the two batched-write paths.

### Redis capacity

See the [Pipeline Internals](Pipeline-Internals#infraredis_guardpy) page's `infra/redis_guard.py` section for the full mechanics.

#### `REDIS_MAX_BYTES` (optional, default `1073741824` = 1GB)

The self-hosted instance's own configured `maxmemory` for this environment — an operator-configured fact, not something derivable from code, and can change independently of a deploy. Must be greater than 0 (validated at startup — it's a divisor). Lives in `config.py`, not `redis_guard.py` itself, since it's threaded cross-module from `pipeline.py`'s `enforce_redis_capacity()`.

#### `REDIS_SOFT_LIMIT_RATIO` (optional, default `0.70`)

The fraction of `REDIS_MAX_BYTES` at which proactive cleanup kicks in, instead of writing blind until Redis rejects a write outright and crashes the process. Same `config.py` treatment as `REDIS_MAX_BYTES`, for the same reason. Set with margin against `estimate_used_memory_bytes()`'s residual sampling error — see `REDIS_GUARD_MEMORY_SAMPLE_SIZE` below.

#### `REDIS_GUARD_INTERVAL_SECONDS` (optional, default `30`)

How often the main loop checks Redis's own reported usage against `REDIS_MAX_BYTES`. Read directly in `main.py`, not `redis_guard.py`.

#### `REDIS_GUARD_SCAN_COUNT` (optional, default `500`)

The `COUNT` hint passed to Redis's `SCAN` when clearing expendable keys — how many keys are examined per scan iteration.

#### `REDIS_GUARD_MEMORY_SAMPLE_SIZE` (optional, default `2000`)

How many real keys `estimate_used_memory_bytes()` samples via `MEMORY USAGE` (from one unfiltered `SCAN` batch, all pipelined into a single round trip — same discipline as `dedup.py`/`bot_filter.py`/`topicality.py`) to compute a fresh bytes-per-key average each check, multiplied by `DBSIZE` for the total estimate. Used instead of reading Redis's own `INFO memory` `used_memory` figure — untested against the self-hosted instance's own reporting, so this stays the approach for now regardless; switching to `INFO memory` directly is optional future work, not assumed here.

A small sample risks badly undercounting the true average on a skewed keyspace: `lsh:band:*` alone can outnumber `mh:*` 5.6:1 (611,301 vs. 109,114 keys, in one measured snapshot), and both are a small minority of the full keyspace once `botvel:*`/`tmpl:*`/`cluster:*:authors`/`burst:entity:*` are counted — a random sample that small can easily draw few or no `mh:*` keys (the heaviest payload type). Pipelining the `MEMORY USAGE` calls is what keeps a sample this large cheap enough to run every cycle.

This check runs on its own throttle (`REDIS_GUARD_INTERVAL_SECONDS`, default 30s) rather than every loop iteration — Redis usage is driven by steady write volume, not something that spikes meaningfully within a few seconds, so checking more often than that buys no real safety margin, just extra Redis request volume.

### Trained models

#### `R2_ACCOUNT_ID` / `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` / `R2_BUCKET_NAME` (optional, all four or none)

Cloudflare R2 credentials for the trained-model registry (sentiment CNN, category classifier). Absence just means `sentiment.py` falls back to VADER and `category_model.py` falls back to `taxonomy.py`'s keyword matcher — it should never block the rest of the service from starting.

#### `SENTIMENT_MODEL_VERSION` / `CATEGORY_MODEL_VERSION` (optional)

Pins the exact model version to load instead of resolving R2's `latest.json` pointer — used for a controlled rollout or a rollback (see the `release-sentiment-model`/`release-category-classifier` skills). Unset resolves to whatever's currently marked latest.

### Monitoring

#### `HEARTBEAT_URL_PROCESSING` (optional)

Dead-man's-switch ping URL (e.g. a Healthchecks.io check), pinged once per fully successful processing cycle — placed after every stage in the loop completes without raising, since an unhandled exception crashing the process before that point *is* the missed-ping signal the monitor needs to see (see the [Infrastructure](Infrastructure) page's Monitoring section).

#### `HEARTBEAT_PING_TIMEOUT_SECONDS` (optional, default `5`)

HTTP timeout for the heartbeat ping request itself.

### Status endpoint

#### `PORT` (optional, default `8080`)

The port `infra/status_server.py` binds for `GET /health` and `GET /health/strict`. Railway sets this per service; unset falls to `8080`. (`ingestion/` reads the same `PORT` env var for its own status server, and `api/` reuses the name for its Fastify port — three separate services, no need to keep the values matching.)

#### `STATUS_STALE_CYCLE_SECONDS` (optional, default `900`)

If the last fully-successful processing cycle is older than this, `/health` reports `status: "degraded"` (with a synthetic `degraded.cycle` entry) and `/health/strict` returns `503` — catching a loop that wedged without crashing, which the heartbeat alone can't distinguish from a slow cycle. Set well above the idle cycle gap (`PROCESSING_INTERVAL_SECONDS` plus one cycle's work — order of 5–6 min by default), with the production monitor's own debounce on top. Before the first cycle of a fresh process completes, the age is measured from process start, so a deploy gets a grace window rather than an immediate false "stale."

### Cycle cadence

See the [Pipeline Internals](Pipeline-Internals#mainpy) page's `main.py` section for the shared throttling pattern these all use.

#### `PROCESSING_BATCH_SIZE` (optional, default `500`)

How many unprocessed posts `run_cycle` fetches and scores in one pass. Larger batches amortize per-cycle overhead (TF-IDF fit, DB round trips) better but hold more state in memory per cycle and delay everything after the first post in the batch from reaching `refresh_rankings`.

#### `PROCESSING_INTERVAL_SECONDS` (optional, default `300`) / `PROCESSING_BACKLOG_BUFFER_SECONDS` (optional, default `3`)

Two different sleep durations between cycles, chosen by whether the cycle that just ran actually found work. `PROCESSING_INTERVAL_SECONDS` applies after a cycle that processed nothing — a genuinely idle moment, safe to wait out in full. `PROCESSING_BACKLOG_BUFFER_SECONDS` applies after a cycle that did have work: sleeping the full interval unconditionally would waste real time while a backlog sits unprocessed, but sleeping zero would hammer Postgres/Redis in a tight loop. The short fixed buffer is the middle ground between those two failure modes.

Raise `PROCESSING_BACKLOG_BUFFER_SECONDS` for a low-traffic environment where a slightly slower backlog drain is an acceptable trade for fewer DB/Redis round trips.

#### `REFRESH_RANKINGS_INTERVAL_SECONDS` (optional, default `30`)

How often `refresh_rankings()` re-runs MMR ranking over the eligible window, throttled independently of the main processing loop above. `refresh_rankings()` rebuilds MMR's similarity matrices from scratch every time it runs — real O(n²) work over the whole candidate pool, not something worth redoing on every single loop iteration when the pool has barely changed since the last run. A few seconds to tens of seconds of `rank_score` staleness is imperceptible in the feed — freshness there is dominated by new posts being inserted continuously, not by how fast the diversity re-ranking catches up.

#### `NETWORK_DETECTION_INTERVAL_SECONDS` (optional, default `3600`)

How often `network_detector.detect_clusters()` runs — a full-table aggregate over `raw_posts` looking for coordinated-bot-network patterns (see the [Content Policy](Content-Policy) page's spam/bots section). Structurally heavier than a normal cycle, and looking for a slow-forming pattern rather than something needing near-real-time freshness — throttled far less frequently than ranking refresh above.

### Moderation recheck

An independent backstop against `ingestion/`'s real-time moderation-label listener racing its own Jetstream insert — see the [Content Policy](Content-Policy) page and the [Pipeline Internals](Pipeline-Internals#recheck_moderation) page's `recheck_moderation()` section.

#### `MODERATION_RECHECK_BATCH_SIZE` (optional, default `500`)

How many already-scored Bluesky posts `recheck_moderation()` re-verifies against the public AppView in one sweep. Same trade-off shape as `PROCESSING_BATCH_SIZE` above — larger batches amortize per-sweep overhead better but hold more in memory and delay later posts in the batch.

#### `MODERATION_RECHECK_INTERVAL_SECONDS` (optional, default `10`)

How often `recheck_moderation()` runs, throttled independently of the main processing loop — this stage calls Bluesky's public AppView in batches, and running it on every loop iteration would hammer that API hardest exactly when there's a large backlog to sweep (the same shape of problem `REFRESH_RANKINGS_INTERVAL_SECONDS`'s throttle guards against elsewhere). Still comfortably below `REFRESH_RANKINGS_INTERVAL_SECONDS`'s 30s default — the thing that actually gates a post becoming feed-visible — so this backstop gets a real chance to purge a bad post before it's ever ranked.

### Moderation blocklist and suppression lists

See [Pipeline Internals](Pipeline-Internals#purge_blocked_authors)' `purge_blocked_authors()` section and [Pipeline Internals](Pipeline-Internals#fetch_moderation_lists)' `fetch_moderation_lists()` section (issue #88) for the mechanics.

#### `PURGE_BLOCKED_AUTHORS_INTERVAL_SECONDS` (optional, default `60`)

How often `purge_blocked_authors()` re-runs its DB-only sweep for already-ingested posts from a blocked author. Throttled for a different reason than `MODERATION_RECHECK_INTERVAL_SECONDS` above — this is a cheap, well-indexed DB join, not an external API call, but blocklist entries are rare, and `run_cycle()`'s own per-post check already blocks all *future* posts from a newly-blocked author instantly, so running this on every loop iteration (every few seconds under a real backlog) bought nothing.

#### `MODERATION_LISTS_REFRESH_SECONDS` (optional, default `60`)

How long `db.fetch_moderation_lists()`'s combined cache of `blocked_authors`/`suppressed_terms`/`suppressed_domains` stays valid before the next `run_cycle()` call re-queries all three tables. A moderator's edit still takes effect without a code change or restart, just within one cache window rather than the very next cycle.

### Author resolution

Resolves a Bluesky post's own author display name/avatar — see the [Pipeline Internals](Pipeline-Internals#author_resolverpy) page's `author_resolver.py` section for the batching mechanics and why it's scoped to already-ranked posts only.

#### `AUTHOR_RESOLVE_BATCH_SIZE` (optional, default `500`)

How many already-ranked Bluesky posts `resolve_authors()` sweeps per pass. Same trade-off shape as `MODERATION_RECHECK_BATCH_SIZE` above.

#### `AUTHOR_RESOLVE_INTERVAL_SECONDS` (optional, default `60`)

How often `resolve_authors()` runs, throttled independently of the main processing loop for the same reason as `MODERATION_RECHECK_INTERVAL_SECONDS` — it calls Bluesky's public AppView in batches. Cosmetic rather than a safety backstop, though, so there's no equivalent pressure to keep it below `REFRESH_RANKINGS_INTERVAL_SECONDS`'s 30s the way the moderation recheck interval is; it just needs to run after that stage within the same loop iteration (`main.py`'s ordering, not this throttle, guarantees that).

### Coordinated network detection

See the [Pipeline Internals](Pipeline-Internals#infranetwork_detectorpy) page's `infra/network_detector.py` section for why this signal (account-creation-date clustering) was chosen over the more obvious "many accounts, one domain" one. **Starting points, not empirically tuned** — treat any non-default value as unvalidated.

#### `NETWORK_DETECTOR_MIN_CLUSTER_ACCOUNTS` (optional, default `5`)

Minimum distinct accounts on one home domain to be a candidate cluster.

#### `NETWORK_DETECTOR_MAX_ACCOUNT_CREATION_SPAN_DAYS` (optional, default `14`)

How tightly those accounts' real creation dates must cluster.

#### `NETWORK_DETECTOR_MIN_CLUSTER_POST_COUNT` (optional, default `50`)

Volume floor so a handful of low-activity accounts on a big shared instance never gets flagged.

### Content moderation

#### `BLUESKY_ADULT_LABEL_VALUES` (optional, default `porn,sexual,graphic-media,nudity`)

`content_filter.py`'s own copy of the env var documented in full under `ingestion/` above — same name, independently read here for the self-applied-label check (not the moderation-stream check `ingestion/` does). Set it in both services to keep them in sync; Railway won't do that automatically.

### Bluesky AppView calls

Shared by every pipeline stage that calls Bluesky's public AppView directly — `quote_resolver.py`, `moderation_recheck.py`, and `author_resolver.py` (`util/bluesky_appview.py` holds the constants; see the [Pipeline Internals](Pipeline-Internals#quote_resolverpy) page's `quote_resolver.py` section for the batching/filtering mechanics common to all three).

#### `APPVIEW_REQUEST_TIMEOUT_SECONDS` (optional, default `10`)

Per-batch HTTP timeout for calls to Bluesky's public AppView (`getPosts`). `APPVIEW_BASE` and `GET_POSTS_MAX_URIS` are deliberately not env vars — the former is Bluesky's own canonical AppView URL, the latter is `getPosts`' documented max URIs per call; neither is something this project chooses.

### Language filter

See the [Pipeline Internals](Pipeline-Internals#language_filterpy) page's `language_filter.py` section for the load-once/fastText mechanics, and CLAUDE.md's Non-English content filtering section for why this exists and which posts it runs on.

#### `LANGUAGE_FILTER_CONFIDENCE_THRESHOLD` (optional, default `0.3`)

Minimum confidence for a post to actually be excluded as non-English — an inconclusive read below this is kept, not excluded.

#### `LANGUAGE_FILTER_NON_LATIN_RATIO` (optional, default `0.5`)

Fraction of a tagged Bluesky post's letters that must be outside the Latin script for the fastText re-check to run despite a self-reported `en` tag. Lower = more `en`-tagged Bluesky posts get re-checked.

#### `LANGUAGE_FILTER_FETCH_TIMEOUT_SECONDS` (optional, default `30`)

Timeout for the one-time fastText model download.

### Ranking

See the [Ranking](Ranking) page for the MMR mechanics and full reasoning. **Treat any non-default value as unvalidated** until re-checked against real production data.

#### `RANKING_POSITIVITY_THRESHOLD` (optional, default `0.3`)

Minimum sentiment score for a post to be eligible for ranking at all.

#### `RANKING_HALF_LIFE_HOURS` (optional, default `12.0`)

Hours until a post's recency weight halves. Must be greater than 0 (validated at startup — it's a divisor).

#### `RANKING_MMR_WINDOW_HOURS` (optional, default `72.0`)

The time-based ranking-pool window. See `CLAUDE.md`'s Data retention section before changing — it's deliberately left wider than current data retention.

#### `RANKING_MMR_CANDIDATE_POOL_SIZE` (optional, default `2000`)

Size-based cap on the ranking pool, applied on top of the time window — bounds the O(n²) similarity computation's memory regardless of how large the eligible pool grows.

#### `RANKING_MMR_LAMBDA` (optional, default `0.7`)

MMR's relevance-vs-diversity trade-off weight.

#### `RANKING_SIMILARITY_TFIDF_WEIGHT` / `RANKING_SIMILARITY_ENTITY_WEIGHT` (optional, default `0.5` / `0.5`)

How TF-IDF cosine similarity and entity-overlap similarity combine into MMR's single similarity signal.

### Thumbnail resolution

See the [Thumbnail Resolution](Thumbnail-Resolution) page for the SSRF-defense mechanics and full reasoning. **Treat any non-default value as unvalidated.**

#### `THUMBNAIL_RESOLVER_REQUEST_TIMEOUT_SECONDS` (optional, default `10`)

Per-request HTTP timeout for fetching a linked page.

#### `THUMBNAIL_RESOLVER_MAX_REDIRECTS` (optional, default `3`)

How many redirect hops `_fetch_html` will follow — each hop is re-validated against the SSRF safe-URL check before being followed.

#### `THUMBNAIL_RESOLVER_MAX_RESPONSE_BYTES` (optional, default `2097152` = 2MB)

How much of a page's body is read looking for `og:image`/`twitter:image` meta tags.

### Context dependency

See the [Pipeline Internals](Pipeline-Internals#context_dependencypy) page's `context_dependency.py` section for the full per-platform policy reasoning.

#### `CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER` (optional, default `0.4`)

The `base_score` multiplier applied to a Bluesky reply to a different author, instead of excluding it outright the way Mastodon's equivalent context-dependent posts are.

### Bare link-share devaluation

See the [Pipeline Internals](Pipeline-Internals#link_sharepy) page's `link_share.py` section and the [Ranking](Ranking#bare-link-share-devaluation) page for the full reasoning.

#### `LINK_SHARE_DEVALUE_MULTIPLIER` (optional, default `0.4`)

The `base_score` multiplier applied to a "bare link-share" — a post whose own text (URLs and hashtags stripped) is empty or a verbatim substring of its link card's title. Down-weighted, not excluded. Validated `0 < x ≤ 1` at startup.

#### `LINK_SHARE_MAX_ORIGINAL_CHARS` (optional, default `200`)

The ceiling on a post's own stripped text length for it to still count as a bare link-share — above this many characters the post has a take of its own and is never devalued, whatever the substring check says.

### Data retention

#### `RETENTION_HOURS` (optional, default `24`)

How long `raw_posts` (and, via cascade, `processed_posts`) are kept before `cleanup_old_data()` deletes them — an alpha-stage storage cap, not a correctness requirement itself. Several other TTLs are keyed off this window by convention (see `CLAUDE.md`'s Data retention section) — most importantly `DEDUP_BAND_TTL_SECONDS` below, which `pipeline.py` actively checks against this at startup, refusing to start if dedup state would expire first.

### Deduplication

See the [Deduplication](Deduplication) page for the algorithm itself and the full reasoning behind each of these — this is a quick-reference summary only. **Treat any non-default value as unvalidated** until re-checked against real near-duplicate pairs.

#### `DEDUP_NUM_PERM` / `DEDUP_NUM_BANDS` (optional, default `128` / `16`)

MinHash signature length, and how many LSH bands it splits into. `DEDUP_NUM_PERM` must be evenly divisible by `DEDUP_NUM_BANDS` — validated at startup, raising immediately on a bad combination rather than silently under-using part of the signature.

#### `DEDUP_SHINGLE_SIZE` (optional, default `4`)

Word-window size for the shingles similarity is measured over.

#### `DEDUP_JACCARD_THRESHOLD` (optional, default `0.7`)

The confirmation threshold applied to a full MinHash-estimated Jaccard similarity, once LSH banding has already produced a candidate pair.

#### `DEDUP_URL_JACCARD_THRESHOLD` (optional, default `0.2`)

Lower confirmation threshold applied only to candidates reached via a shared normalized source URL rather than an LSH band match — catches cross-account syndication/campaign networks reposting the same link whose surrounding text falls short of `DEDUP_JACCARD_THRESHOLD`. See the [Deduplication](Deduplication) page's "second candidate path" section for the empirical basis behind `0.2`.

#### `DEDUP_BAND_TTL_SECONDS` (optional, default `86400` = 24h)

How long dedup's Redis state (LSH bands, URL index, signatures, cluster mappings) lives. Must be at least `RETENTION_HOURS` in seconds — checked at startup, not just a "keep them in sync" convention — since a value *shorter* than actual retention would let a still-live post silently lose its dedup eligibility before it's deleted, a real correctness risk, not just a tidiness one.

### Bot Filter

See the [Bot Filter](Bot-Filter) page for the four scoring signals and the full reasoning behind each of these — this is a quick-reference summary only. **Treat any non-default value as unvalidated** until re-checked against real production data.

#### `BOT_FILTER_VELOCITY_WINDOW_SECONDS` / `BOT_FILTER_VELOCITY_THRESHOLD` (optional, default `3600` / `15`)

The posting-velocity window, and posts/hour within it at which the velocity component maxes out. The threshold must be at least 1 (validated at startup — it's used as a divisor).

#### `BOT_FILTER_SELF_DUP_TTL_SECONDS` (optional, default `86400` = 24h)

How long self-duplication cluster-membership state lives — matches [Deduplication](Deduplication)'s `DEDUP_BAND_TTL_SECONDS` by convention only, not an enforced correctness requirement the way that one is against `RETENTION_HOURS`.

#### `BOT_FILTER_URL_DENSITY_CAP` / `BOT_FILTER_HASHTAG_DENSITY_CAP` / `BOT_FILTER_CAPS_RATIO_CAP` (optional, default `0.3` / `0.4` / `0.6`)

The density/ratio a post needs to reach for that lexical spam signal to fully max out. Each must be greater than 0 (validated at startup — all three are used as divisors).

#### `BOT_FILTER_TEMPLATE_PREFIX_WORDS` / `BOT_FILTER_TEMPLATE_SUFFIX_WORDS` (optional, default `3` / `2`)

The skeleton window for template-repetition detection (see the [Bot Filter](Bot-Filter) page's Template repetition section).

#### `BOT_FILTER_TEMPLATE_REPEAT_TTL_SECONDS` / `BOT_FILTER_TEMPLATE_REPEAT_THRESHOLD` (optional, default `86400` / `5`)

The rolling TTL for template-repeat counters, and same-skeleton repeats from one author before the template component maxes out. The threshold must be at least 1 (validated at startup — it's used as a divisor).

#### `BOT_FILTER_VELOCITY_WEIGHT` / `BOT_FILTER_SELF_DUP_WEIGHT` / `BOT_FILTER_LEXICAL_WEIGHT` / `BOT_FILTER_TEMPLATE_WEIGHT` / `BOT_FILTER_BOT_SCORE_THRESHOLD` (optional, default `0.30` / `0.25` / `0.20` / `0.25` / `0.5`)

How the four components combine into `bot_score`, and the flag-as-bot cutoff.

### Topicality

See the [Topicality](Topicality) page for the algorithm itself and the full reasoning behind each of these — this is a quick-reference summary only. **Treat any non-default value as unvalidated** until re-checked against a real production sample.

#### `TOPICALITY_TFIDF_TOP_K` (optional, default `3`)

How many of a post's top TF-IDF-weighted terms are averaged for its salience score. Must be at least 1 (validated at startup).

#### `TOPICALITY_LENGTH_NORM_ALPHA` (optional, default `0.3`)

Exponent that discounts a post's raw TF-IDF salience by `token_count ^ ALPHA`, correcting a structural length bias (see the [Topicality](Topicality) page).

#### `TOPICALITY_DIVERSITY_PENALTY_GAMMA` (optional, default `0.5`)

Exponent on a further discount by `(token_count / nnz) ^ GAMMA` — catches a long post dominated by one or a few repeated words, which the length discount alone misses (see the [Topicality](Topicality) page).

#### `TOPICALITY_MIN_DISTINCT_TERMS` (optional, default `3`)

Distinct-term floor: a post with fewer than this many surviving distinct terms has its topicality scaled by `min(1, nnz / this)` and is denied the entity-burst boost — a near-wordless post (bare hashtag, link plus a word, emoji string) has no topic to score. Must be at least 1 (validated at startup — it's used as a divisor). `nnz >= this` is completely unaffected. See the [Topicality](Topicality) page.

#### `TOPICALITY_BURST_THRESHOLD` / `TOPICALITY_BURST_BOOST_WEIGHT` / `TOPICALITY_BURST_TTL_SECONDS` (optional, default `5` / `1.0` / `10800`)

How many mentions within the burst window count as "fully bursting" (must be at least 1 — validated at startup, it's used as a divisor), how much a fully-bursting entity boosts a post's score, and how long the burst window itself is.

#### `TOPICALITY_ENTITY_KEY_MAX_LEN` (optional, default `100`)

Redis key truncation length for entity names — spaCy NER can produce long multi-word entity strings with no length bound otherwise.

#### `TOPICALITY_RELEVANT_ENTITY_LABELS` (optional, default `PERSON,ORG,GPE,LOC,FAC,EVENT,NORP,WORK_OF_ART`)

Comma-separated spaCy entity labels treated as topic-relevant, excluding calendar/quantity-flavored ones (`DATE`, `CARDINAL`, `MONEY`, etc.).

## `api/`

Env vars are read directly (`process.env.X`), not through a shared config module the way `processing/` uses `config.py` — this service is small enough that each file reads what it needs inline.

### `DATABASE_URL` (required)

Postgres connection string. Checked in `server.ts` before the app starts listening.

### `DB_POOL_MAX_SIZE` (optional, default `5`)

`postgres.js` connection pool size. A separate, independent value from `processing/`'s own `DB_POOL_MAX_SIZE` — same name (both modules are called `db`), unrelated pools for unrelated services; they don't need to be kept in sync the way `BLUESKY_ADULT_LABEL_VALUES` does. See the [API Internals](API-Internals#dbts) page.

### `HEALTH_CHECK_TIMEOUT_MS` (optional, default `3000`)

How long `/health`'s database check waits before giving up and reporting the database unreachable, well under `postgres.js`'s own ~30s default connection timeout. See the [API Internals](API-Internals#dbts) page.

### `PORT` (optional, default `3000`)

The port the Fastify server listens on.

### `FEED_LIMIT_MAX` / `FEED_LIMIT_DEFAULT` (optional, default `100` / `20`)

The `maximum` and `default` for `/feed`'s `?limit=` query parameter, enforced by Fastify's schema validation (an out-of-range value 400s before the handler runs). See the [API Internals](API-Internals#routesfeedts) page.

### `GIT_COMMIT_SHA` / `RAILWAY_GIT_COMMIT_SHA` (optional)

The running deployment's commit SHA, reported by `/health`. `GIT_COMMIT_SHA` is set explicitly by `railway-deploy.sh`; `RAILWAY_GIT_COMMIT_SHA` is Railway's own auto-populated variable, currently unused in practice since this repo doesn't deploy via Railway's native GitHub trigger. See the [API Internals](API-Internals#routeshealthts) page.

### `RATE_LIMIT_MAX` / `RATE_LIMIT_TIME_WINDOW` (optional, default `100` / `1 minute`)

Requests per window per client IP (keyed on `X-Forwarded-For` via `trustProxy`, since there are no accounts to key on instead). **Treat as unvalidated** against real traffic patterns. See the [API Internals](API-Internals#appts) page.
