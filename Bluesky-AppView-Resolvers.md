# Bluesky AppView resolvers

Four pipeline stages that call Bluesky's public, unauthenticated AppView (`app.bsky.feed.getPosts`) to fill in — or re-verify — data Jetstream's firehose doesn't carry: `quote_resolver.py` (a reply's or quoted post's own text/author — up to the thread root for a reply, not just the immediate parent), `moderation_recheck.py` (a post's current moderation labels and client-side visibility hints), `author_resolver.py` (a post's own author name/avatar), and `existence_recheck.py` (whether the post still resolves at all). All four share the same batched-`getPosts` shape — dedup the URIs, chunk into groups of `GET_POSTS_MAX_URIS` (25), isolate each batch's failures — and import `APPVIEW_BASE`/`GET_POSTS_MAX_URIS`/`APPVIEW_REQUEST_TIMEOUT_SECONDS` from `util/bluesky_appview.py`. This page covers the *mechanism*; implementation lives in `processing/src/pipeline_stages/quote_resolver.py`, `moderation_recheck.py`, `author_resolver.py`, and `existence_recheck.py`. See the [Context](Context) page for `quote_resolver.py`'s role in the reply/quote resolution sweep, and `mastodon_resolver.py` — its Mastodon-side counterpart, calling Mastodon's own API rather than Bluesky's AppView, so it isn't covered on this page.

- [`quote_resolver.py`](#quote_resolverpy) — extracting the reply-root/quote URI, batching/dedup/failure isolation, re-filtering the resolved target.
- [`moderation_recheck.py`](#moderation_recheckpy) — post-level and profile-level label rechecks against the current AppView.
- [`author_resolver.py`](#author_resolverpy) — why it's scoped to ranked posts, the mapping/storage, the `api/` boundary.
- [`existence_recheck.py`](#existence_recheckpy) — rolling re-check that drops a post once its source is gone (delete, detach, account takedown).

## `quote_resolver.py`

Resolves a Bluesky reply's or quote-post's own text/author for display. See CLAUDE.md's Post attachments & embeds section for *why* this exists and lives in `processing/` rather than `api/`, the not_found-vs-null distinction, and the no-engagement-signals rule — this section only covers the mechanism. See also the [Bluesky Protocol](Bluesky-Protocol) page's AT-URI and AppView sections for the underlying protocol concepts, and the [Context](Context) page for how this fits into the pending/resolved sweep and `min()` scoring.

### Extracting the target URI

`extract_quote_uri` mirrors `api/src/attachments.ts`'s embed-nesting exactly: a direct quote embed (`app.bsky.embed.record`) carries the quoted URI at `embed.record.uri`, but Bluesky's "quote with attached media" embed (`app.bsky.embed.recordWithMedia`) nests one level deeper, at `embed.record.record.uri`. Only URIs pointing at an actual post (`/app.bsky.feed.post/` in the URI) are returned — a quote of a list, starter pack, or feed generator isn't a quote-post and has nothing for this module to resolve. `extract_reply_root_uri` reads `record.reply.root.uri` (not `.parent`) — Bluesky's own reply record carries a client-declared root URI alongside the immediate parent's, required on every reply record by the lexicon, so resolving the thread's *original* post costs no extra lookup over resolving the immediate parent. `extract_context_target` picks whichever of the two applies, quote taking priority on the rare post that's both.

### Batching, dedup, and per-batch failure isolation

`resolve_context` de-dupes the input URIs first (multiple posts referencing the same URI shouldn't cost multiple `getPosts` calls), then chunks the unique set into groups of `GET_POSTS_MAX_URIS` (25, Bluesky's own documented per-call max — not a tunable, since raising it would just fail against Bluesky's own enforcement). Each batch's failure (network error, non-2xx, malformed JSON) is caught and logged independently — one bad batch doesn't prevent any other batch in the same cycle from resolving, and the URIs in the failed batch are simply absent from the returned dict. Unlike a one-shot resolution, an omitted URI here isn't lost for good — the caller (`pipeline.resolve_context()`) re-selects anything still `context_status = 'pending'` on its next throttled sweep, so a failed batch is naturally retried.

### Re-filtering and shape-mapping

`_map_post_view` re-runs the same `content_filter.is_content_excluded` check a regular post gets, against the resolved target's own text — a target's moderation status is independent of the post referencing it. It additionally checks `postView.labels` *and* `postView.author.labels` (both free in the same response) against `content_filter.ADULT_LABEL_VALUES | EXCLUDE_LABEL_VALUES` (the adult-content categories plus a labeler-applied `!hide`/`!warn`), the author-only `!no-unauthenticated` self-label, and a self-declared `bot` label — see CLAUDE.md's Content moderation section for what each of these means. Any match maps to `{"status": "unavailable", "reason": "filtered"}`, which `pipeline.resolve_context()` treats as excluding the *whole* referencing post, not just devaluing it — this is effectively a free, always-current check for resolved content, since `getPosts` already returns current label state with no separate labeler-stream subscription needed the way `ingestion/`'s primary posts get via `blueskyLabels.ts`. The mapped output only ever carries `status`, `author` (`displayName`/`handle`/`avatarUrl`), `text`, `createdAt`, and `url` (the resolved target's own bsky.app permalink, built from its own resolved AT-URI rather than whatever identifier form the referencing post originally typed) — every engagement-count field `getPosts` returns (`likeCount`, `repostCount`, etc.) is read from the response but never carried into the mapped shape.

`not_found` is left as-is — the referencing post falls back to scoring standalone (see [Context](Context)) rather than being excluded outright, since a deleted/detached target isn't itself a moderation signal. The `filtered` check is an exact match on the blob — every cause (self-label / labeler label / hashtag / suppressed-domain link / visibility opt-out) is treated the same; no sub-reason is recorded.

### Parameters

- **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** (default `10`) — per-batch HTTP request timeout. See [Configuration: processing](Configuration-Processing).
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** — deliberately *not* env-configurable. `APPVIEW_BASE` is Bluesky's own canonical public AppView URL, not an operator-tunable setting (same treatment as `ingestion/`'s Jetstream URL); `GET_POSTS_MAX_URIS` is a fact about Bluesky's API, not a value this project chooses.

All three constants live in `util/bluesky_appview.py`, shared by all three modules (same pattern as `util/url_extract.py` for `dedup.py`/`content_filter.py`).

## `moderation_recheck.py`

An independent backstop that re-verifies an already-scored Bluesky post's current moderation status against the public AppView, rather than trusting `ingestion/`'s real-time labeler-stream listener (`blueskyLabels.ts`) alone. Mirrors `quote_resolver.py`'s batching/dedup/per-batch-failure-isolation shape closely enough that it imports `APPVIEW_BASE`/`GET_POSTS_MAX_URIS`/`APPVIEW_REQUEST_TIMEOUT_SECONDS` from `util/bluesky_appview.py` rather than redefining them — real shared facts (the same endpoint, the same external per-call limit, the same timeout knob), not a coincidence worth diverging on. Keeps its own thin `requests.get` call rather than factoring out a shared HTTP client, matching this repo's per-module-owns-its-constants convention for everything *except* these three genuinely-shared facts (`thumbnail_resolver.py` keeps its own thin call too, for its own unrelated fetches).

### `_post_uri` and what gets checked

`_post_uri` converts a stored `source_id` (`ingestion/`'s `{did}/{rkey}` shape, see the [Bluesky Protocol](Bluesky-Protocol) page) into the `at://{did}/app.bsky.feed.post/{rkey}` form `getPosts` takes. `check_posts` then batches those URIs through `getPosts` and checks both `postView.labels` (the post's own current moderation labels — independent of, and redundant with, the real-time listener when that's working) and `postView.author.labels` (the author's profile-level self-label, `app.bsky.actor.profile/self`) — this is the only place a directly-ingested Bluesky post's own author's profile self-label gets checked at all, since Jetstream never carries it at ingestion time. Either subject matching `ADULT_LABEL_VALUES | EXCLUDE_LABEL_VALUES` (the adult-content categories, or a labeler-applied `!hide`/`!warn`), or the author's own `!no-unauthenticated` self-label, maps to `"excluded"`; the author's own self-declared `bot` label maps to a separate `"bot"` outcome instead — same vocabulary and reasoning as `quote_resolver.py`'s target checks, see CLAUDE.md's Content moderation section. `"excluded"` and `"bot"` are mutually exclusive per post, checked in that priority order.

Returns `{raw_post_id: "excluded" | "bot" | "clean"}`. `pipeline.recheck_moderation()` handles the three differently: `"excluded"` → `delete_raw_post`; `"bot"` → `db.mark_as_bot` (flips `is_bot`, a ranking-eligibility judgment `bot_filter.py` owns, not a content-safety exclude — the row stays); `"clean"` → just marked checked. A URI absent from a successful response also maps to `"clean"`, not omitted — there's nothing left to purge (deleted/blocked/never existed), but the caller still needs to mark it checked so `fetch_unchecked_bluesky_posts` stops returning it. A *failed* batch's posts are omitted from the result entirely — because the caller re-queries `moderation_checked_at IS NULL` on every throttled tick rather than picking rows up exactly once, an omitted post is naturally retried on the next sweep instead of lost.

## `author_resolver.py`

Resolves a Bluesky post's *own* author display name/avatar — the third module built on this same batched-`getPosts` shape, after `quote_resolver.py` (a quoted post's author) and `moderation_recheck.py` (moderation status). Exists because Jetstream's firehose carries only a post's DID, never profile data, unlike Mastodon's API response which embeds `display_name`/`avatar` for free.

### Why scoped to ranked posts only

Resolving *every* ingested Bluesky post would be too expensive to justify — a 24h production sample found ~56,887 distinct Bluesky authors across ~87,408 ingested posts. Only ~8% of processed Bluesky posts ever get `rank_score IS NOT NULL` (actually clear ranking and become feed-visible) — 3,121 of 38,804 in the sampled window, 2,685 distinct authors — so `infra.db.fetch_bluesky_posts_needing_author_resolution`'s candidate query is scoped to `r.source = 'bluesky' AND p.rank_score IS NOT NULL AND p.author_resolved_at IS NULL`, capturing only that cheaper population: roughly 108 batched `getPosts` calls per 24h window, on par with `quote_resolver.py`'s existing ~120-call baseline, rather than the ~2,276 calls resolving everything would take.

This is also why `resolve_authors()` must run *after* `refresh_rankings()` in `main.py`'s loop, not before — its candidate population depends on `rank_score` already being set by that stage earlier in the same cycle. A post resolved before its first rank_score write would just get re-queried and resolved fine on the next sweep, but running the two in the "wrong" order would silently make every sweep a whole cycle late for no reason.

### Mapping and failure handling

`_map_author` produces the same `{"displayName", "avatarUrl"}` shape `quote_resolver.py`'s `_map_post_view` already produces for a quoted post's author, reused here for a post's own author for internal consistency between the two Bluesky-author-resolution code paths. `None` is a definitive "nothing to report" result (no displayName, no avatar), not a failure — distinct from a post whose batch call itself failed, which is simply absent from `resolve_authors`' returned dict and left for the next sweep to retry (`author_resolved_at` stays `NULL`, so `fetch_bluesky_posts_needing_author_resolution` picks it up again). A URI absent from a *successful* response (deleted/blocked) also maps to `None` — checked, nothing found, not retried forever.

### Storage and the `api/` boundary

`bluesky_author`/`author_resolved_at` (migration `0016`, additive/nullable) hold the result — `bluesky_author` stays `NULL` for Mastodon rows (which read display name/avatar straight from `raw_json` instead, no resolution needed) and for not-yet-swept or genuinely unresolvable Bluesky rows. `infra.db.mark_authors_resolved` can't reuse `mark_moderation_checked`'s shape (one shared `NOW()` written to many ids) since each row here carries its own distinct JSONB value — it's its own chunked multi-row `UPDATE ... FROM (VALUES ...)`, the same pattern `update_rank_scores` already uses.

The wire shape (`FeedPostAuthor { display_name, avatar_url }`) is source-agnostic. `api/src/db.ts`'s `fetchFeedQuery` SQL selects `p.bluesky_author->>'displayName'` / `->>'avatarUrl'` (as `bluesky_author_display_name` / `bluesky_author_avatar_url`) alongside the Mastodon columns, and `api/src/author.ts`'s `buildAuthor()` coalesces `mastodon_display_name ?? bluesky_author_display_name` (same for avatar) — exactly one side is non-null per row, by source. `web/`'s `PostCard.tsx` renders the name span only when `post.author.display_name` is truthy.

### Parameters

- **`AUTHOR_RESOLVE_INTERVAL_SECONDS`** (default `60`) — sweep throttle. Cosmetic, not a safety backstop like `MODERATION_RECHECK_INTERVAL_SECONDS` — no need to chase Bluesky's AppView aggressively for this. See [Configuration: processing](Configuration-Processing).
- **`AUTHOR_RESOLVE_BATCH_SIZE`** (default `500`) — max candidates fetched per sweep.
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** / **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** — shared with `quote_resolver.py`/`moderation_recheck.py`, from `util/bluesky_appview.py`. See that module's note above.

## `existence_recheck.py`

Deletes an already-ranked Bluesky post (`db.delete_raw_post`, which cascades to `processed_posts` via the `0003` FK) once its URI stops appearing in a *successful* `getPosts` response. One check covers three separate ways a post's source disappears — the author deleting it, the quoted/embedded post being detached, and the whole account being taken down / suspended / deleted — none of which emit a `com.atproto.label` event, so neither `ingestion/`'s `blueskyLabels.ts` nor `moderation_recheck.py` ever sees them. `check_existence` returns `"present"` / `"gone"` per post; a *failed* batch's posts are omitted and retried on the next sweep, the same contract as the other three modules. Reads only `postView.uri` — no engagement fields, same discipline as the rest of this page.

### Rolling, not one-shot

This is the one structural difference from `moderation_recheck.py` / `author_resolver.py`. Those stamp a done-once column (`moderation_checked_at` / `author_resolved_at`) roughly a minute after a post is scored and never look again. An account takedown typically lands *hours* after ingestion — the motivating case was ~6h — so a one-shot check would already have passed. `existence_checked_at` (migration `0028`, additive/nullable) instead records the *last time the post was confirmed present*; `fetch_bluesky_posts_needing_existence_recheck` re-selects a row once that timestamp is older than `EXISTENCE_RECHECK_STALE_HOURS` (default `3`), so every ranked post is re-verified repeatedly across its whole 24h feed life. The partial index `processed_posts_existence_pending_idx` is ordered `existence_checked_at ASC NULLS FIRST` so "never checked, then longest-ago checked" is a forward range scan that stops at `LIMIT`.

Scoped to `rank_score IS NOT NULL` for the same reason as `author_resolver.py` — most ingested Bluesky posts never rank, and a dead "View original" link only matters on a post someone can actually see — and for the same reason must run *after* `refresh_rankings()` in `main.py`'s loop.

### Relationship to the real-time path

`ingestion/src/bluesky.ts` also handles this in real time: it acts on Jetstream `operation:"delete"` commits (→ `deleteBySourceId`, mirroring `blueskyLabels.ts`, with the same `pendingExclusions.ts` guard for a delete that races its own insert) and `kind:"account"` frames reporting `active:false` with a terminal status (`takendown`/`suspended`/`deleted` — not the reversible `deactivated`) (→ `deleteByAuthor`, a direct `DELETE FROM raw_posts` for that DID — `processed_posts` cascades — with **no** `blocked_authors` row: a dead account emits nothing more, so a persistent block would only accrete unbounded firehose noise, ~90% of it for accounts we never ingested from). That path is near-instant but incomplete on its own: `bluesky.ts`'s Jetstream connection carries no cursor, so any frame arriving during a reconnect is lost for good, and the account-frame handler is DID-scoped (not per-post), so it has no `pendingExclusions.ts`-style guard against a `create` for that author landing just after the account frame. `existence_recheck.py` is the processing-side backstop for both gaps — the same real-time-listener-plus-independent-sweep pairing the adult-label path already uses (`blueskyLabels.ts` + `moderation_recheck.py`).

### Parameters

- **`EXISTENCE_RECHECK_INTERVAL_SECONDS`** (default `300`) — sweep throttle. A safety backstop like `MODERATION_RECHECK_INTERVAL_SECONDS`, but a takedown is never urgent to the second, so it's throttled in minutes. See [Configuration: processing](Configuration-Processing).
- **`EXISTENCE_RECHECK_STALE_HOURS`** (default `3`) — how long after a post's last confirmed-present check it becomes a re-check candidate again.
- **`EXISTENCE_RECHECK_BATCH_SIZE`** (default `500`) — max candidates fetched per sweep.
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** / **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** — shared with the other three modules, from `util/bluesky_appview.py`.

## How this evolves

This page describes `quote_resolver.py`/`moderation_recheck.py`/`author_resolver.py`/`existence_recheck.py` as they actually read today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
