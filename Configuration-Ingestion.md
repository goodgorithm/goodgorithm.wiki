# Configuration: ingestion

Every environment variable `ingestion/` reads, what it controls, and why the default is what it is. Variable *names* are also listed in `.env.example` at the repo root; real values are never committed — they're set per-service, per-environment in Railway (or a local `.env`). See [Configuration](Configuration) for the other services and the [Infrastructure](Infrastructure) page for the hosting setup these plug into.

Every numeric var below is parsed through a shared `parseNumberEnv` helper: an unset var falls back to its default, but a var that's set to something non-numeric (or left blank) throws at startup rather than silently becoming `NaN`/`0`. A typo in Railway will fail the deploy's health check immediately instead of misbehaving in a hard-to-diagnose way at runtime.

## `DATABASE_URL` (required)

Postgres connection string. Ingestion can't start without it — checked at boot, before any connection is opened.

## `BLUESKY_SAMPLE_RATE` (optional, default `1.0`)

Randomly drops a fraction of incoming Jetstream posts before they're ever written to `raw_posts`. `1.0` keeps everything; `0.06` keeps roughly 1 in 17.

Bluesky Jetstream's full firehose runs at a far higher volume than `processing/` can score in real time. Keeping every post just means an ever-deepening backlog, where posts age past the 24-hour retention window before processing ever reaches them — so throttling at ingestion time, rather than letting the backlog grow unbounded, is the fix. The right value is a function of two numbers that both drift over time: Jetstream's actual post volume, and `processing/`'s actual scoring throughput. Re-derive it from current numbers rather than trusting an old one — pull a short live sample of Jetstream volume, check `processing/`'s recent cycle throughput from its logs, and size the rate so sampled-in volume stays comfortably under capacity (a margin of a few tens of percent, not zero — throughput and volume both vary hour to hour).

Mastodon's polled volume is small enough in comparison that it isn't throttled at all.

## `BLUESKY_RECONNECT_BASE_MS` / `BLUESKY_RECONNECT_MAX_MS` (optional, default `5000` / `60000`)

Exponential-backoff bounds for both Bluesky WebSocket connections (`bluesky.ts`'s Jetstream firehose and `blueskyLabels.ts`'s moderation-label stream) — first retry after `BASE_MS`, doubling on each subsequent failed attempt, capped at `MAX_MS`. One pair of variables controls both connections; they're not tuned independently today.

Widen the gap between these (or raise the base) if reconnect attempts are ever hitting Bluesky-side rate limiting; narrow it if a connection needs to recover faster after a brief, known-transient drop.

## `BLUESKY_ADULT_LABEL_VALUES` (optional, default `porn,sexual,graphic-media,nudity`)

Comma-separated override for which Bluesky global label values count as adult content (see the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section). Lets ops react to a new Bluesky label value without a redeploy.

Read independently by two services checking two different things — `ingestion/`'s `blueskyLabels.ts` (moderation-service-applied labels, from the label stream) and `processing/`'s `content_filter.py` (self-applied labels, embedded directly in the post record) — same env var name in both, each with its own `config`/`process.env` read and its own default. Railway doesn't share env vars across services, so a non-default value needs setting in *both* services' variables to keep them in sync — same name, but not automatically linked.

## `BLUESKY_BOT_LABEL_VALUE` (optional, default `bot`)

Override for which Bluesky global label value `blueskyLabels.ts` treats as "this account is automated" (routed to `blocked_authors`, not a post deletion).

## `MODERATION_LISTS_REFRESH_SECONDS` (optional, default `60`)

Same env var name `processing/` reads for its own `fetch_moderation_lists()` cache. `ingestion/`'s `db.ts` reads it for a separate, `blocked_authors`-only in-process cache: `bluesky.ts` and `mastodon.ts` skip a blocked author's post before it's ever written to `raw_posts`, and this is how long a blocklist snapshot is reused before the next read re-queries. A moderator's `blocked_authors` edit takes effect at ingestion within one window. The ingestion check fails open — a query error serves the last good snapshot (or an empty set on a cold start) — with `processing/`'s `purge_blocked_authors()` sweep as the retroactive safety net for anything ingested during a fail-open window. `processing/` does not re-check `blocked_authors` per post. See the [Pipeline Internals](Pipeline-Internals) page's hard-exclude section.

## `DISABLE_LABEL_FILTER` (optional, unset = enabled)

Kill switch for `blueskyLabels.ts`'s connection to Bluesky's moderation-label stream only — set to any value to disable it without touching the primary Jetstream/Mastodon ingestion paths. Useful if that specific connection starts misbehaving in production and needs to be turned off without a full redeploy. Does not affect the hashtag/self-label/spoiler-text hard-excludes in `processing/src/pipeline_stages/content_filter.py`, which run independently.

## `BLUESKY_PENDING_EXCLUSION_TTL_MS` (optional, default `30000`)

How long `ingestion/src/pendingExclusions.ts` remembers a moderation-label delete that found no matching row yet, in case `bluesky.ts`'s own Jetstream-driven insert for that exact post is still in flight — real insert-latency gaps run a few seconds, so this default gives real headroom above that. Raise it if `[bluesky] skipped insert for ... -- pending exclusion` log lines stop appearing where `[bluesky-labels] ... -> marked pending exclusion` ones did moments earlier, which would suggest the real race window is wider than this TTL covers.

## `MASTODON_INSTANCES` (optional, default the current 8-instance list)

Comma-separated list of Mastodon instance domains to poll. See the [Mastodon](Mastodon) page's Instance selection section before adding one — a candidate needs to be individually verified for both open public-timeline access and content-policy fit, not added because it's popular.

## `MASTODON_POLL_INTERVAL_MS` / `MASTODON_REQUEST_TIMEOUT_MS` (optional, default `30000` / `10000`)

How often each instance's public timeline is polled, and how long a single poll request waits before timing out. One pair of values applies to every instance in `MASTODON_INSTANCES`.

## `MASTODON_DEGRADED_ERROR_RATIO` (optional, default `1.0`)

Fraction of currently-polled Mastodon instances that must be erroring for `/health`'s `status` (and `/health/strict`'s `503`) to report `"degraded"`. `1.0` = all of them: only a systemic polling failure counts, not one or two public instances flaking — that's routine and stays visible only in the per-instance `mastodon` map. Set `0.5` for "majority". Must be in `(0, 1]` (validated at startup). See the [Ingestion Internals](Ingestion-Internals) page's `computeStatus` section.

## `HEARTBEAT_URL_INGESTION` (optional) / `HEARTBEAT_INTERVAL_MS` (optional, default `300000`)

Dead-man's-switch ping URL (e.g. a Healthchecks.io check) and how often to check whether to ping it. Unset URL means no heartbeat is sent — never blocks startup either way. Pings only if at least one post was actually inserted since the last check, since a quiet zero-insert window is exactly the failure this exists to catch (see the [Infrastructure](Infrastructure) page's Monitoring section).
