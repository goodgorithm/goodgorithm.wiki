# API internals

A deeper, implementation-level companion for `api/` — the actual function-by-function structure of the service and the reasoning behind it, for anyone about to modify it. One `##` section per source file, filled in as each goes through the [module-by-module refactor](https://github.com/goodgorithm/goodgorithm/issues/48). Feature-level policy reasoning — why a field gets included, why a category exists — stays in `CLAUDE.md` and on the [Content Policy](Content-Policy) page; this page only covers how the code itself is put together.

## `attachments.ts`

Turns a raw `processed_posts`/`raw_posts` row into the `Attachment[]` array and `sensitive` flag `/feed` actually serves. See `CLAUDE.md`'s Post attachments & embeds section for the full *why* — why this lives in `api/` and does zero network calls of its own (pure string-templating off already-stored data), why video/quote resolution work the way they do on the `processing/` side. This page only covers the parsing mechanism.

### Untrusted input, throughout

Every parsing function in this file treats its input as untrusted and returns `null`/`[]` rather than throwing on anything unexpected — `bluesky_embed`, `mastodon_media`, `mastodon_card`, and `quote_content` all ultimately trace back to a Jetstream/Mastodon relay or a Bluesky AppView response, none of which come with a schema Fastify (or Postgres) enforces before this file sees them. `parseQuoteContent` is a good example: despite `quote_content` being written by `processing/`'s own `quote_resolver.py` in a known shape, this function is still a full defensive validation pass, not a trusting transform — a corrupt or future-format row degrades to `null` instead of crashing the whole `/feed` response for every post in the batch.

### Bluesky CDN URLs are constructed, not fetched

`blueskyImageUrls` and the video-playlist URL in `parseBlueskyVideo` both build a URL directly from `did`+`cid`/`videoCid` against Bluesky's own CDN (`cdn.bsky.app`, `video.bsky.app`) — no AppView call, no network round trip at request time. Both endpoints are Bluesky-operated, external protocol facts rather than operator-tunable settings, so they're plain hardcoded constants, not environment variables (same treatment `processing/`'s AppView base URL gets). Video's `thumbnailUrl` is a deliberate exception: a poster-frame thumbnail is only available via the AppView's hydrated view shape, not the raw record this file works from, and that's judged not worth a network call for — it ships `null`.

### Generated-thumbnail fallback order

Both `parseBlueskyExternal` (Bluesky link cards) and `parseMastodonCard` (Mastodon link cards) apply the same precedence: a source-provided thumbnail (Bluesky's `external.thumb`, Mastodon's `card.image`) always wins when present; `generated_thumbnail_url` — `processing/`'s `thumbnail_resolver.py` output, see [Thumbnail Resolution](Thumbnail-Resolution) — only fills in when there's no source thumbnail at all, and only if it's a genuine `http(s)` URL (`isHttpUrl`, the same defensive check every externally-sourced URL in this file goes through before being trusted).

### Quote posts and `recordWithMedia`'s nesting

`parseBlueskyQuote` only builds a quote attachment when the referenced AT-URI's collection is `app.bsky.feed.post` — a generic Bluesky record reference can just as easily point at a list, starter pack, or feed generator, none of which are a "quote" in this product's sense. `app.bsky.embed.recordWithMedia` (a quote with attached media) nests the actual quote record one level deeper than a plain `app.bsky.embed.record` does — `embed.record.record`, not `embed.record` — the same nesting fact `processing/`'s `quote_resolver.py` extracts on the Python side (see its [Pipeline Internals](Pipeline-Internals#quote_resolverpy) section); both sides learned this from the same real row, and both must keep agreeing on it since there's no shared type across that language boundary.

### `isSensitive`: two independent signals, computed defensively

A post is sensitive if *either* Mastodon's own self-reported `sensitive` boolean is `true`, *or* Bluesky's `record.labels.values` array is non-empty. Deliberately computed here in TypeScript rather than in `db.ts`'s SQL (e.g. `jsonb_array_length`) — a SQL-level check would throw the *entire* `/feed` query if even one row's `labels.values` isn't actually an array, since Jetstream relays whatever a client sent with no schema validation of its own. Checking defensively per-row in application code means one malformed row degrades gracefully (that post just isn't flagged sensitive) instead of taking down the whole page's response.

## `db.ts`

The one query behind `/feed`, plus the real `/health` check. A shared `postgres.js` connection pool (`DB_POOL_MAX_SIZE`), opened once at module load.

### `FeedRow` vs. `FeedPost`

`FeedRow` (this file) is the raw shape one Postgres row comes back as; `FeedPost` (`types.ts`) is the public `/feed` response shape. They're named differently on purpose so they can never be confused for each other — `routes/feed.ts` assembles a `FeedPost` from a `FeedRow` plus `buildAttachments()`'s output, `FeedRow` never escapes this file's boundary.

### `fetchFeed`: cursor pagination and the eligibility gate

`WHERE p.rank_score IS NOT NULL` is the eligibility gate — a post `processing/`'s `refresh_rankings()` hasn't (yet, or ever) assigned a rank to is invisible to `/feed`, not just deep in it. See `processing/`'s [Ranking](Ranking) page for why most eligible posts never get a `rank_score` at all (a size-capped candidate pool, not a bug). Pagination compares the tuple `(rank_score, id)` against the cursor's, not `rank_score` alone — `rank_score` isn't unique, so a tie-break on `id` is required for a stable sort order across pages; `ORDER BY p.rank_score DESC, r.id DESC` and the cursor comparison use the same tuple, so a page boundary can never split or duplicate a group of same-`rank_score` posts.

### `checkDatabaseConnection`: bounded, not just present

Runs an actual `SELECT 1`, not a "the process is still alive" check — `/health` backs both Railway's own `healthcheckPath` and an external uptime monitor, and neither is useful if it can't detect a genuinely unreachable database. Explicitly time-bounded via `Promise.race` against `HEALTH_CHECK_TIMEOUT_MS`, well under `postgres.js`'s own ~30s default `connect_timeout` — a health check that takes half a minute to report "unhealthy" is nearly as useless as one that never answers at all.

### Parameters

- **`DB_POOL_MAX_SIZE`** (default `5`) — `postgres.js` connection pool size.
- **`HEALTH_CHECK_TIMEOUT_MS`** (default `3000`) — how long `/health`'s DB check waits before giving up and reporting unreachable.

## How this evolves

This page describes `api/` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
