# API internals

A deeper, implementation-level companion for `api/` — the actual function-by-function structure of the service and the reasoning behind it, for anyone about to modify it. One `##` section per source file. Feature-level policy reasoning — why a field gets included, why a category exists — stays in `CLAUDE.md` and on the [Content Policy](Content-Policy) page; this page only covers how the code itself is put together.

- [`attachments.ts`](#attachmentsts)
- [`db.ts`](#dbts)
- [`routes/feed.ts`](#routesfeedts)
- [`routes/health.ts`](#routeshealthts)
- [`types.ts`](#typests)
- [`pagination.ts`](#paginationts)
- [`permalink.ts`](#permalinkts)
- [`app.ts`](#appts)
- [`server.ts`](#serverts)

## `attachments.ts`

Turns a raw `processed_posts`/`raw_posts` row into the `Attachment[]` array and `sensitive` flag `/feed` actually serves. See `CLAUDE.md`'s Post attachments & embeds section for the full *why* — why this lives in `api/` and does zero network calls of its own (pure string-templating off already-stored data), why video/quote resolution work the way they do on the `processing/` side. This page only covers the parsing mechanism.

### Untrusted input, throughout

Every parsing function in this file treats its input as untrusted and returns `null`/`[]` rather than throwing on anything unexpected — `bluesky_embed`, `mastodon_media`, `mastodon_card`, and `context_content` all ultimately trace back to a Jetstream/Mastodon relay or a Bluesky/Mastodon resolver response, none of which come with a schema Fastify (or Postgres) enforces before this file sees them. `parseContextContent` is a good example: despite `context_content` being written by `processing/`'s own `quote_resolver.py`/`mastodon_resolver.py` in a known shape, this function is still a full defensive validation pass, not a trusting transform — a corrupt or future-format row degrades to `null` instead of crashing the whole `/feed` response for every post in the batch. `quote_content` is the older column, read only as a fallback for a row scored before `context_content` existed.

### Bluesky CDN URLs are constructed, not fetched

`blueskyImageUrls` and the video-playlist URL in `parseBlueskyVideo` both build a URL directly from `did`+`cid`/`videoCid` against Bluesky's own CDN (`cdn.bsky.app`, `video.bsky.app`) — no AppView call, no network round trip at request time. Both endpoints are Bluesky-operated, external protocol facts rather than operator-tunable settings, so they're plain hardcoded constants, not environment variables (same treatment `processing/`'s AppView base URL gets). Video's `thumbnailUrl` is a deliberate exception: a poster-frame thumbnail is only available via the AppView's hydrated view shape, not the raw record this file works from, and that's judged not worth a network call for — it ships `null`.

### Generated-thumbnail fallback order

Both `parseBlueskyExternal` (Bluesky link cards) and `parseMastodonCard` (Mastodon link cards) apply the same precedence: a source-provided thumbnail (Bluesky's `external.thumb`, Mastodon's `card.image`) always wins when present; `generated_thumbnail_url` — `processing/`'s `thumbnail_resolver.py` output, see [Thumbnail Resolution](Thumbnail-Resolution) — only fills in when there's no source thumbnail at all, and only if it's a genuine `http(s)` URL (`isHttpUrl`, the same defensive check every externally-sourced URL in this file goes through before being trusted).

### Quote posts and `recordWithMedia`'s nesting

`parseBlueskyQuote` only builds a quote attachment when the referenced AT-URI's collection is `app.bsky.feed.post` — a generic Bluesky record reference can just as easily point at a list, starter pack, or feed generator, none of which are a "quote" in this product's sense. `app.bsky.embed.recordWithMedia` (a quote with attached media) nests the actual quote record one level deeper than a plain `app.bsky.embed.record` does — `embed.record.record`, not `embed.record` — the same nesting fact `processing/`'s `quote_resolver.py` extracts on the Python side (see the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#quote_resolverpy) page); both sides encode this nesting fact and must keep agreeing on it since there's no shared type across that language boundary.

### `isSensitive`: two independent signals, computed defensively

A post is sensitive if *either* Mastodon's own self-reported `sensitive` boolean is `true`, *or* Bluesky's `record.labels.values` array is non-empty. Deliberately computed here in TypeScript rather than in `db.ts`'s SQL (e.g. `jsonb_array_length`) — a SQL-level check would throw the *entire* `/feed` query if even one row's `labels.values` isn't actually an array, since Jetstream relays whatever a client sent with no schema validation of its own. Checking defensively per-row in application code means one malformed row degrades gracefully (that post just isn't flagged sensitive) instead of taking down the whole page's response.

## `db.ts`

The one query behind `/feed`, plus the real `/health` check. A shared `postgres.js` connection pool (`DB_POOL_MAX_SIZE`), opened once at module load.

### `FeedRow` vs. `FeedPost`

`FeedRow` (this file) is the raw shape one Postgres row comes back as; `FeedPost` (`types.ts`) is the public `/feed` response shape. They're named differently on purpose so they can never be confused for each other — `routes/feed.ts` assembles a `FeedPost` from a `FeedRow` plus `buildAttachments()`'s output, `FeedRow` never escapes this file's boundary.

### `fetchFeed`: cursor pagination and the eligibility gate

`WHERE p.rank_score IS NOT NULL` is the eligibility gate — a post `processing/`'s `refresh_rankings()` hasn't (yet, or ever) assigned a rank to is invisible to `/feed`, not just deep in it. See `processing/`'s [Ranking](Ranking) page for why most eligible posts never get a `rank_score` at all (a size-capped candidate pool, not a bug). Pagination compares the tuple `(rank_score, id)` against the cursor's, not `rank_score` alone — `rank_score` isn't unique, so a tie-break on `id` is required for a stable sort order across pages; `ORDER BY p.rank_score DESC, r.id DESC` and the cursor comparison use the same tuple, so a page boundary can never split or duplicate a group of same-`rank_score` posts.

### `checkDatabaseConnection`: bounded, not just present

Runs an actual `SELECT 1`, not a "the process is still alive" check — `/health` backs both Railway's own `healthcheckPath` and an external uptime monitor, and neither is useful if it can't detect a genuinely unreachable database. Explicitly time-bounded via the shared `withTimeout()` helper against `HEALTH_CHECK_TIMEOUT_MS`, well under `postgres.js`'s own ~30s default `connect_timeout` — a health check that takes half a minute to report "unhealthy" is nearly as useless as one that never answers at all.

Returns `{reachable, latencyMs, error}`, not a bare boolean — a bare boolean would collapse "slow", "connection-refused", and "auth failure" into the same undifferentiated result. The real error is logged on failure too, not just returned in the response.

### `withTimeout`: shared by `checkDatabaseConnection` and `fetchFeed`

Unlike `checkDatabaseConnection`'s `SELECT 1`, `fetchFeed`'s actual query has its own timeout too — without one, a hung query (lock contention, a bad index) could exhaust the whole `DB_POOL_MAX_SIZE`-sized pool while `/health` keeps reporting green, since it's a completely separate, much cheaper query. `withTimeout<T>(promise, ms, message)` is the shared `Promise.race` pattern both rely on, gated by `FEED_QUERY_TIMEOUT_MS` for `fetchFeed` (a generous default — this guards against a truly stuck query, not normal latency variance, unlike `HEALTH_CHECK_TIMEOUT_MS`'s tight bound on a trivial `SELECT 1`). Directly unit-testable with a fake never-resolving promise, no live/slow database needed. `routes/feed.ts`'s call site catches the specific `"feed query timed out"` message and returns a `503` instead of letting it fall through to Fastify's generic `500`; any other error `fetchFeed` throws propagates normally.

### Parameters

- **`DB_POOL_MAX_SIZE`** (default `5`) — `postgres.js` connection pool size.
- **`HEALTH_CHECK_TIMEOUT_MS`** (default `3000`) — how long `/health`'s DB check waits before giving up and reporting unreachable.
- **`FEED_QUERY_TIMEOUT_MS`** (default `10000`) — how long `/v1/feed`'s actual query is allowed to run before it's treated as stuck.

## `routes/feed.ts`

The `/feed` handler: validates the query string, fetches one extra row beyond `limit` to know whether a next page exists without a second query, and assembles each `FeedPost` from a `db.ts` row plus `attachments.ts`'s output.

### Schema-level validation, not hand-rolled checks

`limit`/`category` are validated by Fastify's AJV integration via `feedQuerySchema`, not manual `if` checks in the handler — an out-of-range `limit` or an unrecognized `category` value never reaches the handler body at all, returning a `400` before `fetchFeed` (or anything else) runs. `category`'s `enum` is `CATEGORIES` itself (from `types.ts`), so the valid-category list only ever needs to change in one place.

### The "fetch one extra row" pagination trick

`fetchFeed(limit + 1, ...)` fetches one more row than the page size; if that extra row exists (`rows.length > limit`), there's a next page, and the cursor for it is built from the *last row actually returned* (`page[page.length - 1]`, not the extra row). This answers "is there a next page?" without a separate `COUNT` query or a second round trip.

### Parameters

- **`FEED_LIMIT_MAX`** (default `100`) — the schema's `maximum` for `?limit=`.
- **`FEED_LIMIT_DEFAULT`** (default `20`) — the schema's `default`, and the handler's own fallback if `request.query.limit` is somehow still unset.

## `routes/health.ts`

The `/health` handler: an actual `checkDatabaseConnection()` call (see [db.ts](API-Internals#dbts)), a `version` field, a `timestamp`, and a `config` block of public/safe values (rate limits, feed limits, pool size, both DB timeouts — never `DATABASE_URL`). An auditable first-look, not a log replacement — see CLAUDE.md's Service resilience section. `RATE_LIMIT_MAX`/`RATE_LIMIT_TIME_WINDOW` are re-read from their env vars here rather than imported from `app.ts`, since `app.ts` imports `healthRoute` from this file — importing back would be circular. Matches this codebase's existing per-file env-var convention anyway (no shared config module in `api/src/`).

### Two commit-SHA env vars, for one deploy-mechanism quirk

`VERSION` reads `GIT_COMMIT_SHA` first, falling back to `RAILWAY_GIT_COMMIT_SHA`, then `"unknown"`. Railway only auto-populates `RAILWAY_GIT_COMMIT_SHA` for deploys it triggers itself via its native GitHub integration — this repo instead deploys via `railway up` from GitHub Actions (`railway-deploy.sh`), which Railway doesn't treat as a "GitHub-triggered" deploy even though the service's source is configured with a repo/branch, so that variable is never actually populated in practice today. `GIT_COMMIT_SHA` is set explicitly by `railway-deploy.sh` from GitHub Actions' `$GITHUB_SHA` before each deploy to make this work regardless; `RAILWAY_GIT_COMMIT_SHA` is kept as a fallback in case the deploy mechanism ever reverts to Railway's native trigger. `"unknown"` covers everywhere neither is set (local dev). See CLAUDE.md's Versioning & migration section for *why* the version needs to be observable at all (the same non-atomic multi-service deploy skew that motivates `pipeline_version`).

## `types.ts`

The canonical shapes `api/`'s HTTP responses actually return — every route/parsing module imports these instead of defining them inline. See CLAUDE.md's `api/` ↔ `web/` contract section for the mechanism that keeps `web/`'s copy (`web/src/api/types.generated.ts`) in sync: it's generated from this file by `scripts/sync-api-types.mjs`, comments included, not hand-duplicated — **run that script after touching this file**, or CI's `web-tests` job will catch the drift and fail.

`FeedRow` (in [db.ts](API-Internals#dbts)) and `FeedPost` (here) are deliberately separate types for the same conceptual post — see that section for why.

### What happens when `CATEGORIES` and the DB disagree

`CATEGORIES` is hand-duplicated in three independently-deployable places (`processing/src/pipeline_stages/taxonomy.py`, this file, and `web/`'s generated mirror of it) — see CLAUDE.md's Category taxonomy section for why there's no DB `CHECK` constraint tying them together. The practical effect for this file specifically: `Category` is a TypeScript union of the current 4 values, but nothing stops `processed_posts.category` from holding a value outside that set (a new category `processing/` starts writing before `api/`'s copy of `CATEGORIES` is updated, for instance) — such a row still flows straight through an unfiltered `/feed` response with no crash, since there's no output-side schema check. It only becomes visible as an error when that value is used in a `?category=` *filter* — `feedQuerySchema`'s AJV `enum` (see [feed.ts](API-Internals#routesfeedts)) correctly 400s a category it doesn't recognize yet.

## `pagination.ts`

`Cursor` (`{ rank_score, id }`) round-trips through `encodeCursor`/`decodeCursor` as base64url-encoded JSON — opaque to the client, but not encrypted or signed; it's a convenience encoding, not a security boundary (a client could decode and inspect it, which is fine, there's nothing sensitive in a `rank_score`/`id` pair). `decodeCursor` validates the decoded shape field-by-field (`rank_score` is a number, `id` is a string) before returning it, throwing a single generic `"invalid cursor"` for every failure mode — malformed base64, invalid JSON, or valid JSON in the wrong shape all collapse to the same error, which `routes/feed.ts` turns into one `400` response without needing to distinguish which way the cursor was bad.

## `permalink.ts`

`buildBlueskyPostUrl` (did+rkey → `bsky.app` URL) is factored out and shared by `buildPermalink` here and `attachments.ts`'s quote-link parsing — both need to turn a Bluesky identifier pair into the same permalink shape, just sourced from different fields (`source_id` vs. a quote embed's `at://` URI). `buildPermalink` itself branches on platform for a structural reason, not a stylistic one: Bluesky's Jetstream firehose carries no profile/permalink data at all, but a working `bsky.app` URL is fully constructible client-side from the DID + rkey already present in `source_id`; Mastodon's `raw_json` already contains the real permalink straight from that instance's API, so there's nothing to construct there.

## `app.ts`

Assembles the Fastify app: CORS, rate limiting, then the route registrations. No auth anywhere — this is a deliberately public, read-only, unauthenticated API, so `cors` is registered with `origin: true` (any origin) rather than an allowlist.

### `trustProxy` and why rate limiting keys on it

`trustProxy: true` makes Fastify read the real client IP from `X-Forwarded-For` instead of seeing every request as coming from Railway's edge proxy. This matters specifically for `@fastify/rate-limit`, which keys its per-client bucket on the request IP by default — without `trustProxy`, every request would appear to come from the same proxy IP, and the whole service would share one rate-limit bucket instead of one per real client.

### Rate limiting is the only identity signal available

There are no accounts, so a client's IP is the only thing this service can key spam/scraping protection on. `RATE_LIMIT_MAX`/`RATE_LIMIT_TIME_WINDOW` are sized to absorb normal feed-scrolling traffic while still blocking bursts — see [Configuration](Configuration) for the current values, and treat them as unvalidated against real traffic patterns, same caveat as most numeric defaults elsewhere in this codebase.

### `/v1/feed` only, no unversioned fallback

`feedRoute` is registered once, only under `{ prefix: "/v1" }` — no unprefixed route alongside it. `feed.test.ts` asserts the unversioned path 404s, locking in that there is no unversioned route.

### Parameters

- **`RATE_LIMIT_MAX`** (default `100`) — requests per window per client IP.
- **`RATE_LIMIT_TIME_WINDOW`** (default `1 minute`) — the window, in `@fastify/rate-limit`'s own string format.

## `server.ts`

The process entrypoint: checks `DATABASE_URL` is set (failing fast before `buildApp` even runs), builds the app, registers a `SIGTERM` handler that closes both the Fastify app and the DB pool before exiting, then listens.

Binds to `0.0.0.0`, not `localhost` — deliberately not configurable, since binding to all interfaces is required for Railway/container networking to reach the process at all, not a per-environment preference the way `PORT` is.

## How this evolves

This page describes `api/` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
