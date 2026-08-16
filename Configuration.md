# Configuration

Every environment variable each service reads, what it controls, and why the default is what it is. Variable *names* are also listed in `.env.example` at the repo root — this page is where the reasoning behind each one lives, so code comments can stay short and point here instead of re-explaining it inline every time.

Real values are never committed anywhere — they're set per-service, per-environment in Railway (or a local `.env` for development). See the [Infrastructure](Infrastructure) page for the hosting setup these plug into.

This page is filled in module by module as each one goes through the [refactor pass](https://github.com/goodgorithm/goodgorithm/issues/45) currently underway. Right now it covers `ingestion/` only.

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

Comma-separated override for which Bluesky global label values `blueskyLabels.ts` treats as adult content (see the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section). Lets ops react to a new Bluesky label value without a redeploy.

`processing/src/pipeline_stages/content_filter.py` hand-mirrors this same set for a separate check (self-applied labels on the post record itself, not the moderation-service stream) and has no way to read this env var — if you change this from its default, update that file's `ADULT_LABEL_VALUES` to match by hand.

### `BLUESKY_BOT_LABEL_VALUE` (optional, default `bot`)

Override for which Bluesky global label value `blueskyLabels.ts` treats as "this account is automated" (routed to `blocked_authors`, not a post deletion).

### `DISABLE_LABEL_FILTER` (optional, unset = enabled)

Kill switch for `blueskyLabels.ts`'s connection to Bluesky's moderation-label stream only — set to any value to disable it without touching the primary Jetstream/Mastodon ingestion paths. Useful if that specific connection starts misbehaving in production and needs to be turned off without a full redeploy. Does not affect the hashtag/self-label/spoiler-text hard-excludes in `processing/src/pipeline_stages/content_filter.py`, which run independently.

### `MASTODON_INSTANCES` (optional, default the current 8-instance list)

Comma-separated list of Mastodon instance domains to poll. See the [Mastodon](Mastodon) page's Instance selection section before adding one — a candidate needs to be individually verified for both open public-timeline access and content-policy fit, not added because it's popular.

### `MASTODON_POLL_INTERVAL_MS` / `MASTODON_REQUEST_TIMEOUT_MS` (optional, default `30000` / `10000`)

How often each instance's public timeline is polled, and how long a single poll request waits before timing out. One pair of values applies to every instance in `MASTODON_INSTANCES`.

### `HEARTBEAT_URL_INGESTION` (optional) / `HEARTBEAT_INTERVAL_MS` (optional, default `300000`)

Dead-man's-switch ping URL (e.g. a Healthchecks.io check) and how often to check whether to ping it. Unset URL means no heartbeat is sent — never blocks startup either way. Pings only if at least one post was actually inserted since the last check, since a quiet zero-insert window is exactly the failure this exists to catch (see the [Infrastructure](Infrastructure) page's Monitoring section).
