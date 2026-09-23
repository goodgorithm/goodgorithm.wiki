# Context

For a post whose meaning depends on unstated context — a reply, a quote — resolving and
scoring what it references, rather than judging it standalone. Content-derived, never
engagement-derived: the referenced post's own text feeds a `quality_score` the same way
any post's does; nothing here ever reads likes, reposts, or follower counts. This page
covers the *mechanism*; implementation lives in `processing/src/pipeline_stages/context_dependency.py`
(classification), `quote_resolver.py` (Bluesky-side resolution), `mastodon_resolver.py`
(Mastodon-side resolution), and `pipeline.py`'s `resolve_context()` (the sweep tying them
together).

## `context_dependency.py`

Platform-differentiated classification for whether a post's full meaning depends on
unstated context — a Bluesky reply or quote, or Mastodon's structured reply /
`quote-inline` / `RE:`-text conventions. One registry (`PLATFORM_POLICIES`, keyed by
source platform) instead of per-platform conditionals scattered through
`pipeline.py`/`ranking.py` — adding a new platform later means adding one entry here,
nothing else changes.

`classify()` returns one of three actions:

- **`"none"`** — an ordinary post, unaffected.
- **`"pending"`** — a genuine reply/quote. The post is *kept*, not excluded — it's
  written with `context_status = 'pending'` and `quality_score = NULL` and continues
  through the rest of `run_cycle` (dedup, entity extraction, thumbnail resolution,
  bot filter) exactly like an ordinary post; only its `quality_score`/`base_score` are held back
  until `resolve_context()` resolves its target. `quality_score = NULL` deliberately
  sinks it to the bottom of ranking — `compute_base_score`'s existing model-outage
  fail-open path already returns `0.0` for a `NULL` `quality_score`, so no new
  `ranking.py` logic was needed for this.
- **`"exclude"`** — a Mastodon `quote-inline` marker whose href didn't parse into a
  usable target. Stays hard-excluded (deleted in `run_cycle`'s filter loop, same as a
  content-filter match) rather than silently letting an unresolvable context-dependent
  post through as ordinary.

### Bluesky: quote takes priority over reply

`quote_resolver.extract_context_target` checks for a quote-embed first, a reply-thread-root
second — on the rare post that's both, only the quote is resolved. No same-author
carve-out: a reply is nonsensical without its context regardless of who wrote the
original post, so every Bluesky reply is `"pending"`.

### Mastodon: three signals, resolver chosen by the target's own shape

Any one of these makes a post `"pending"` (or `"exclude"` for signal 2/3 if the href/URL
doesn't parse):

1. **`in_reply_to_id` is set** — a structured reply. Target resolves via
   `mastodon_resolver.py` (Mastodon's own API).
2. **`content` contains a `quote-inline` class** — Bridgy Fed's marker for a bridged
   Bluesky quote-post. Target resolves via `quote_resolver.py` (Bluesky's AppView) —
   this reference is to a *Bluesky* post, even though the referencing post is Mastodon.
3. **The post's own text matches `\bre:\s*https://bsky\.app/profile/\S+/post/\S+`** —
   a person manually typing `"RE: <bsky.app post URL>"` themselves, no Bridgy Fed
   wrapper. Also resolves via `quote_resolver.py`, same reason as signal 2.

`pipeline.resolve_context()` dispatches each pending post's target to the right resolver
by the **target string's own shape** — an `at://` URI goes to `quote_resolver.py`, an
`{instance}/{id}` pair goes to `mastodon_resolver.py` — not by the referencing post's own
platform, since signals 2 and 3 are exactly the case where a Mastodon post's target is a
Bluesky one.

## Full-chain resolution for replies

A reply resolves to its thread's *original* post, not just the immediate parent — with
no iterative walking needed on either platform, since both expose the whole chain in a
single call:

- **Bluesky**: `record.reply` carries a client-declared `root` URI alongside `parent`,
  required on every reply record by the lexicon. `quote_resolver.extract_reply_root_uri`
  reads `root` — the same single `getPosts` call as resolving the parent would take,
  just a different URI.
- **Mastodon**: `mastodon_resolver.py`'s target is the referencing post's own id (not
  `in_reply_to_id`'s value); `resolve_context()` calls `GET /api/v1/statuses/:id/context`
  and reads `ancestors[0]` — the thread root, computed server-side by that instance
  regardless of chain depth. Still exactly one request per target.

Quote resolution stays single-level on both platforms — a quote-of-a-quote chain isn't
walked, since neither platform offers an equivalent single-call shortcut for that case.

## `pipeline.resolve_context()`: the sweep

A separate, throttled sweep (`CONTEXT_RESOLVE_INTERVAL_SECONDS`, default 10s) — not
inline in `run_cycle` — since reply volume alone is roughly half of Bluesky's stream, far
more than resolving synchronously could absorb without hurting throughput.
`db.fetch_context_pending` selects on `processed_posts.context_status = 'pending'` alone
(a partial index, no `raw_posts` scan needed); `context_dependency.classify()` is re-run
per post each sweep to re-derive its target fresh, the same "re-derive, don't persist a
second copy" discipline `moderation_recheck.py` follows for its own AT-URIs.

### Filtering a resolved target

A resolved target goes through the same checks a regular post gets before it's ever
stored, applied to its own text/labels independently of the post referencing it:

- `content_filter.is_content_excluded` (hashtag/self-label/domain/sensitive-media/
  home-instance).
- The Bluesky-specific label checks (`ADULT_LABEL_VALUES`/`EXCLUDE_LABEL_VALUES` on
  either the post's or author's labels, `!no-unauthenticated`, self-declared `bot`) or
  the Mastodon-specific equivalent (`discoverable`/`indexable`/`noindex`/`bot` on the
  target's own account) — see CLAUDE.md's Content moderation section.
- `language_filter.is_non_english`.
- `political_exclude.is_political_excluded`.
- A recent `is_bot` verdict on the target's own author (`db.recent_bot_verdict`) — a
  read-only lookup against whatever we've already flagged from our *own* real ingestion,
  reused instead of calling `bot_filter.score_bot()` fresh against the target's author,
  which would pollute that account's own real velocity/template Redis state with a
  resolution-driven bump. Checked against the **target's own platform**, not the
  referencing post's — a Mastodon post's Bluesky-targeted quote-inline reference needs
  the Bluesky-side verdict, not a Mastodon one.

Any of these failing excludes the **whole referencing post** (`delete_raw_post`), not
just a devalue — since this genuinely looks at what's being referenced, unlike a generic
demote signal.

### Scoring

A target that resolves cleanly gets its own `quality_score` computed the same batched way
`quality_model.score_batch` scores anything else. The combined score is
`min(pending post's own quality_score, target's quality_score)` — a conservative floor,
never a boost: a thread never scores better than its weaker half. `db.apply_context_resolution`
writes that combined `quality_score` *and* a freshly-recomputed `base_score` in the same
call — not left for the next `refresh_rankings()` pass to compute, since that stage's own
candidate query (`fetch_rankable_posts`) selects by *stored* `base_score`; a row left at
its pending-pass `0.0` would never re-enter that query's result to get recomputed at all,
a permanent deadlock once eligible volume exceeds the candidate pool size, not just a
one-cycle lag.

A target that can't be resolved at all (deleted, network failure, or its own batch
failed) falls back to scoring the pending post standalone on its own `quality_score`
alone, marked `context_status = 'unavailable'` — a note that it happened, not currently
surfaced in the UI. A target absent from a *successful* batch response maps to an
explicit `not_found` reason instead; a genuinely failed batch just leaves the post
`pending`, naturally retried since `fetch_context_pending` re-selects anything still in
that state every sweep.

## `mastodon_resolver.py`

Resolves a Mastodon structured reply's thread root — the one target that genuinely needs
a Mastodon-side lookup (`quote-inline`/`RE:` targets are Bluesky posts, resolved by
`quote_resolver.py` instead, see above). Mirrors `quote_resolver.py`'s shape (extract a
target, resolve a batch into the same display dict), so `resolve_context()` can treat
either resolver uniformly.

One request per target — Mastodon's `.../context` endpoint has no batch-lookup endpoint
like Bluesky's `getPosts`, and each target can be on a different instance anyway. Text
is HTML-stripped with a simplified Python port of `ingestion/src/mastodon.ts`'s
`stripHtml` (block-tag spacing + tag stripping, stdlib `html.unescape()` for entities
instead of porting the hand-rolled TS entity table) — not full-fidelity, but this text
feeds scoring/display of a resolved target, not primary ingestion, so exact parity isn't
required. The mapped result's `url` is Mastodon's own canonical permalink for the status
(`status.get("url")`) — unlike a Bluesky AT-URI, a bare status id (even qualified by
instance) isn't a real clickable URL without the author's username, which isn't known
without this live fetch.

The author-identity side channel (for the `db.recent_bot_verdict` check above) qualifies
a bare local `acct`/`username` to `{acct}@{instance}` using the target's own origin
instance — best-effort, not full cross-instance canonicalization: it only finds a match
when that account is also one we've independently ingested via one of our own polled
instances under the exact raw `{instance}/{acct}` shape `db.recent_bot_verdict` compares
against.

## Parameters

- **`CONTEXT_RESOLVE_INTERVAL_SECONDS`** (default `10`) — the sweep's own throttle. See
  [Configuration: processing](Configuration-Processing).
- **`CONTEXT_RESOLVE_BATCH_SIZE`** (default `500`) — max pending posts fetched per sweep.
- **`MASTODON_STATUS_REQUEST_TIMEOUT_SECONDS`** (default `10`) — per-request HTTP timeout
  for `mastodon_resolver.py`'s calls to each polled instance.
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** / **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** —
  `quote_resolver.py`'s Bluesky-side constants, shared with the other AppView resolvers.
  See the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers) page.

## How this evolves

This page describes `context_dependency.py`/`quote_resolver.py`/`mastodon_resolver.py`/
`pipeline.resolve_context()` as they actually read today, not a permanent contract. If
this page and the code ever disagree, trust the code, and tell us — that means this page
is stale.
