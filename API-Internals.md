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

## How this evolves

This page describes `api/` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
