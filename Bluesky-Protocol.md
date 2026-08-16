# Bluesky protocol reference

A working reference for the AT Protocol / Bluesky concepts this codebase actually touches — not a full protocol tutorial. Code comments in `ingestion/`'s Bluesky-facing files point here instead of re-explaining these each time; this page links onward to the official specs for the full detail.

## AT-URI (`at://...`)

Bluesky's identifier scheme for referencing a record or a repo (account): `at://<authority>/<collection>/<rkey>` for a record, or a bare `at://<authority>` for the account itself. `<authority>` is a DID or handle. Used to parse post/account references out of moderation labels (`ingestion/src/blueskyLabels.ts`) and reply/quote targets (`processing/src/pipeline_stages/context_dependency.py`, `quote_resolver.py`).

Spec: https://atproto.com/specs/at-uri-scheme

## Rich text facets

A post's `facets` array annotates byte ranges of its `text` with links, mentions, or hashtags. `ingestion/src/bluesky.ts`'s `resolveFacetLinks` uses the link facets to recover a post's real link target when the visible text is just a shortened display string. Byte offsets in a facet's `index` are UTF-8 byte offsets, not JS string (UTF-16 code unit) indices.

Spec: https://docs.bsky.app/docs/advanced-guides/post-richtext

## Moderation labels

A label is `{src, uri, val, neg, cts}`, applied by a labeler service to either a post or an account (`uri`'s shape tells you which — see AT-URI above). `neg: true` retracts an earlier label. Global label values — the adult-content categories, the "bot" account label, etc. — are a shared, Bluesky-defined vocabulary that can grow over time. `ingestion/src/blueskyLabels.ts` subscribes to the official moderation service's label stream and acts on a configurable subset of these values (see the [Configuration](Configuration) page).

Spec: https://atproto.com/specs/label

## Event stream framing (`subscribeLabels`)

The label stream is one of AT Protocol's generic `com.atproto.sync` subscriptions, which all share the same WebSocket framing: each message is two consecutive DAG-CBOR values — a header (`{op, t}`) then a payload. `op: -1` is an error frame (close the stream). The payload's shape is given by the header's `t` field; `blueskyLabels.ts` handles `#info` (informational notices, e.g. a stale resumption cursor) and `#labels` (the actual label payload), and per spec, ignores any other `t` rather than treating it as an error. The stream is resumable via a `cursor` query param carrying the last-seen `seq`.

Spec: https://atproto.com/specs/event-stream

## AppView

The read service that resolves raw protocol records (bare AT-URIs, DIDs) into hydrated, display-ready views — profile info, post text, current label state — the same hydration a Bluesky client itself uses to render a post. `public.api.bsky.app` is Bluesky's own public, unauthenticated instance of it ("cached... intended for public web use cases," per Bluesky's own docs), not a service this project runs. `processing/src/pipeline_stages/quote_resolver.py` calls its `app.bsky.feed.getPosts` endpoint (batched, up to 25 URIs/call — a documented API limit, not a tunable) to resolve a Bluesky quote-post's own text/author for display; see the [Pipeline Internals](Pipeline-Internals) page's `quote_resolver.py` section for how that's used.

Spec: https://docs.bsky.app/docs/api/app-bsky-feed-get-posts

## Jetstream

A separate, Bluesky-operated service that re-publishes the raw AT Protocol firehose as plain JSON over WebSocket, filtered to requested collections. `ingestion/src/bluesky.ts` uses this instead of the raw firehose specifically so the main ingestion path never needs CBOR decoding or event-stream framing — only the (much lower-volume) labels stream does.
