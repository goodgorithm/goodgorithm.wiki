# Bluesky AppView resolvers

Three pipeline stages that call Bluesky's public, unauthenticated AppView (`app.bsky.feed.getPosts`) to fill in data Jetstream's firehose doesn't carry: `quote_resolver.py` (a quoted post's own text/author), `moderation_recheck.py` (a post's current moderation labels), and `author_resolver.py` (a post's own author name/avatar). All three share the same batched-`getPosts` shape — dedup the URIs, chunk into groups of `GET_POSTS_MAX_URIS` (25), isolate each batch's failures — and import `APPVIEW_BASE`/`GET_POSTS_MAX_URIS`/`APPVIEW_REQUEST_TIMEOUT_SECONDS` from `util/bluesky_appview.py`. This page covers the *mechanism*; implementation lives in `processing/src/pipeline_stages/quote_resolver.py`, `moderation_recheck.py`, and `author_resolver.py`.

- [`quote_resolver.py`](#quote_resolverpy) — extracting the quote URI, batching/dedup/failure isolation, re-filtering the quoted post.
- [`moderation_recheck.py`](#moderation_recheckpy) — post-level and profile-level label rechecks against the current AppView.
- [`author_resolver.py`](#author_resolverpy) — why it's scoped to ranked posts, the mapping/storage, the `api/` boundary.

## `quote_resolver.py`

Resolves a Bluesky quote-post's own text/author for display. See CLAUDE.md's Post attachments & embeds section for *why* this exists and lives in `processing/` rather than `api/`, the not_found-vs-null distinction, and the no-engagement-signals rule — this section only covers the mechanism. See also the [Bluesky Protocol](Bluesky-Protocol) page's AT-URI and AppView sections for the underlying protocol concepts.

### Extracting the quote URI

`extract_quote_uri` mirrors `api/src/attachments.ts`'s embed-nesting exactly: a direct quote embed (`app.bsky.embed.record`) carries the quoted URI at `embed.record.uri`, but Bluesky's "quote with attached media" embed (`app.bsky.embed.recordWithMedia`) nests one level deeper, at `embed.record.record.uri`. Only URIs pointing at an actual post (`/app.bsky.feed.post/` in the URI) are returned — a quote of a list, starter pack, or feed generator isn't a quote-post and has nothing for this module to resolve.

### Batching, dedup, and per-batch failure isolation

`resolve_quotes` de-dupes the input URIs first (multiple posts quoting the same URI shouldn't cost multiple `getPosts` calls), then chunks the unique set into groups of `GET_POSTS_MAX_URIS` (25, Bluesky's own documented per-call max — not a tunable, since raising it would just fail against Bluesky's own enforcement). Each batch's failure (network error, non-2xx, malformed JSON) is caught and logged independently — one bad batch doesn't prevent any other batch in the same cycle from resolving, and the URIs in the failed batch are simply absent from the returned dict.

### Re-filtering and shape-mapping

`_map_post_view` re-runs the same `content_filter.is_content_excluded` check a regular post gets, against the quoted post's own text — a quoted post's moderation status is independent of the outer post quoting it. It additionally checks `postView.labels` (externally-applied moderation labels, e.g. from `mod.bsky.app`, as of resolution time) against `content_filter.ADULT_LABEL_VALUES` — this is effectively a free, always-current label check for quoted content, since `getPosts` already returns current label state with no separate labeler-stream subscription needed the way `ingestion/`'s primary posts get via `blueskyLabels.ts`. The mapped output only ever carries `status`, `author` (`displayName`/`handle`/`avatarUrl`), `text`, and `createdAt` — every engagement-count field `getPosts` returns (`likeCount`, `repostCount`, etc.) is read from the response but never carried into the mapped shape.

### Parameters

- **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** (default `10`) — per-batch HTTP request timeout. See [Configuration: processing](Configuration-Processing).
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** — deliberately *not* env-configurable. `APPVIEW_BASE` is Bluesky's own canonical public AppView URL, not an operator-tunable setting (same treatment as `ingestion/`'s Jetstream URL); `GET_POSTS_MAX_URIS` is a fact about Bluesky's API, not a value this project chooses.

All three constants above live in `util/bluesky_appview.py`, not this module — promoted there once `moderation_recheck.py` and `author_resolver.py` needed the same facts (same reasoning `util/url_extract.py` was promoted for `dedup.py`/`content_filter.py`), rather than importing from whichever module happened to define them first.

## `moderation_recheck.py`

An independent backstop that re-verifies an already-scored Bluesky post's current moderation status against the public AppView, rather than trusting `ingestion/`'s real-time labeler-stream listener (`blueskyLabels.ts`) alone. Mirrors `quote_resolver.py`'s batching/dedup/per-batch-failure-isolation shape closely enough that it imports `APPVIEW_BASE`/`GET_POSTS_MAX_URIS`/`APPVIEW_REQUEST_TIMEOUT_SECONDS` from `util/bluesky_appview.py` rather than redefining them — real shared facts (the same endpoint, the same external per-call limit, the same timeout knob), not a coincidence worth diverging on. Keeps its own thin `requests.get` call rather than factoring out a shared HTTP client, matching this repo's per-module-owns-its-constants convention for everything *except* these three genuinely-shared facts (`thumbnail_resolver.py` keeps its own thin call too, for its own unrelated fetches).

### `_post_uri` and what gets checked

`_post_uri` converts a stored `source_id` (`ingestion/`'s `{did}/{rkey}` shape, see the [Bluesky Protocol](Bluesky-Protocol) page) into the `at://{did}/app.bsky.feed.post/{rkey}` form `getPosts` takes. `check_posts` then batches those URIs through `getPosts` and marks a post `"excluded"` if *either* `postView.labels` (the post's own current moderation labels — independent of, and redundant with, the real-time listener when that's working) *or* `postView.author.labels` (the author's profile-level self-label, `app.bsky.actor.profile/self`) contains an `ADULT_LABEL_VALUES` match. The second check is a genuinely separate gap this module closes essentially for free — nothing else in the codebase looks at profile-level self-labels, since `getPosts` already returns them alongside everything else in the same response. Same discipline as `quote_resolver.py`: no engagement-count field (`likeCount`/`repostCount`/etc.) is ever read from `postView`.

A URI absent from a successful response maps to `"clean"`, not omitted — there's nothing left to purge (deleted/blocked/never existed), but the caller still needs to mark it checked so `fetch_unchecked_bluesky_posts` stops returning it. This is the one place this module's contract diverges from `quote_resolver.py`'s: a *failed* batch's posts are omitted from the result entirely here too, but because the caller (`pipeline.recheck_moderation()`) re-queries `moderation_checked_at IS NULL` on every throttled tick rather than picking rows up exactly once, an omitted post is naturally retried on the next sweep instead of permanently lost.

## `author_resolver.py`

Resolves a Bluesky post's *own* author display name/avatar — the third module built on this same batched-`getPosts` shape, after `quote_resolver.py` (a quoted post's author) and `moderation_recheck.py` (moderation status). Exists because Jetstream's firehose carries only a post's DID, never profile data, unlike Mastodon's API response which embeds `display_name`/`avatar` for free.

### Why scoped to ranked posts only

Resolving *every* ingested Bluesky post would be too expensive to justify — a 24h production sample found ~56,887 distinct Bluesky authors across ~87,408 ingested posts. Only ~8% of processed Bluesky posts ever get `rank_score IS NOT NULL` (actually clear ranking and become feed-visible) — 3,121 of 38,804 in the sampled window, 2,685 distinct authors — so `infra.db.fetch_bluesky_posts_needing_author_resolution`'s candidate query is scoped to `r.source = 'bluesky' AND p.rank_score IS NOT NULL AND p.author_resolved_at IS NULL`, capturing only that cheaper population: roughly 108 batched `getPosts` calls per 24h window, on par with `quote_resolver.py`'s existing ~120-call baseline, rather than the ~2,276 calls resolving everything would take.

This is also why `resolve_authors()` must run *after* `refresh_rankings()` in `main.py`'s loop, not before — its candidate population depends on `rank_score` already being set by that stage earlier in the same cycle. A post resolved before its first rank_score write would just get re-queried and resolved fine on the next sweep, but running the two in the "wrong" order would silently make every sweep a whole cycle late for no reason.

### Mapping and failure handling

`_map_author` produces the same `{"displayName", "avatarUrl"}` shape `quote_resolver.py`'s `_map_post_view` already produces for a quoted post's author, reused here for a post's own author for internal consistency between the two Bluesky-author-resolution code paths. `None` is a definitive "nothing to report" result (no displayName, no avatar), not a failure — distinct from a post whose batch call itself failed, which is simply absent from `resolve_authors`' returned dict and left for the next sweep to retry (`author_resolved_at` stays `NULL`, so `fetch_bluesky_posts_needing_author_resolution` picks it up again). A URI absent from a *successful* response (deleted/blocked) also maps to `None` — checked, nothing found, not retried forever.

### Storage and the `api/` boundary

`bluesky_author`/`author_resolved_at` (migration `0016`, additive/nullable) hold the result — `bluesky_author` stays `NULL` for Mastodon rows (which read display name/avatar straight from `raw_json` instead, no resolution needed) and for not-yet-swept or genuinely unresolvable Bluesky rows. `infra.db.mark_authors_resolved` can't reuse `mark_moderation_checked`'s shape (one shared `NOW()` written to many ids) since each row here carries its own distinct JSONB value — it's its own chunked multi-row `UPDATE ... FROM (VALUES ...)`, the same pattern `update_rank_scores` already uses.

No `api/src/types.ts` change was needed — the wire shape (`FeedPostAuthor { display_name, avatar_url }`) is already source-agnostic. `api/src/db.ts`'s `fetchFeed` SQL just adds `p.bluesky_author->>'displayName'`/`->>'avatarUrl'` alongside the existing Mastodon columns, and `api/src/author.ts`'s `buildAuthor()` coalesces `mastodon_display_name ?? bluesky_author_display_name` (same for avatar) — exactly one side is ever non-null per row, by source. No `web/` changes needed either: `PostCard.tsx` already renders the name span only when truthy, so it works the moment the API returns non-null values.

### Parameters

- **`AUTHOR_RESOLVE_INTERVAL_SECONDS`** (default `60`) — sweep throttle. Cosmetic, not a safety backstop like `MODERATION_RECHECK_INTERVAL_SECONDS` — no need to chase Bluesky's AppView aggressively for this. See [Configuration: processing](Configuration-Processing).
- **`AUTHOR_RESOLVE_BATCH_SIZE`** (default `500`) — max candidates fetched per sweep.
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** / **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** — shared with `quote_resolver.py`/`moderation_recheck.py`, from `util/bluesky_appview.py`. See that module's note above.

## How this evolves

This page describes `quote_resolver.py`/`moderation_recheck.py`/`author_resolver.py` as they actually read today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
