# Context and link-share

The `context` and `link_share` entries of the `base_score` [penalty box](Penalties):
`context_dependency.py` (a post whose meaning depends on unstated context — a reply, a
quote-inline) and `link_share.py` (a "bare link-share" that adds nothing beyond its link
card's title). `penalties.py` composes these alongside `aggregator_demote.py` and
`post_shape.py` (covered on the [Ranking](Ranking) page) into one `penalty_multiplier`. All
are content-derived, never engagement-derived. This page covers the *mechanism* of the
first two; implementation lives in `processing/src/pipeline_stages/context_dependency.py`
and `link_share.py`.

## `context_dependency.py`

Platform-differentiated handling for a post whose full meaning depends on unstated context — a reply, or Mastodon's `quote-inline` convention. One registry (`PLATFORM_POLICIES`, keyed by source platform) instead of per-platform conditionals scattered through `pipeline.py`/`ranking.py` — adding a new platform later means adding one entry here, nothing else changes.

### Why Bluesky and Mastodon get different policies

Resolving context the way `quote_resolver.py` resolves a Bluesky quote-post (a live AppView call) doesn't scale to replies — reply volume runs orders of magnitude higher than quote-resolution's footprint, and Mastodon replies would additionally mean trusting arbitrary, unvetted instances' content. So instead of resolving context, each platform gets a cheap policy: exclude outright, or keep the post with a devalue multiplier.

The two platforms aren't the same shape of problem: Bluesky replies are roughly half of Bluesky's eligible pool, with an eligibility rate almost identical to non-replies — too large a volume and too small a quality gap to justify a hard exclude, so Bluesky replies are kept but devalued (`CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER`, applied as a `base_score` multiplier). Mastodon's structured replies and quote-inline posts are each a much smaller share of its eligible pool, and structured replies specifically skew notably less positive — cheap to exclude outright without denting Mastodon's contribution to the feed.

### Bluesky: self-reply-thread exception

A reply only counts as context-dependent if it's replying to a *different* author — a self-reply-thread continuation (an author replying to their own prior post) reads more like one coherent post than a reply to someone else. The reply-parent's author is embedded directly in its AT-URI (`at://<did>/<collection>/<rkey>`), so this is a free structural check against the parent URI's DID segment, no resolution call needed.

### Mastodon: three independent exclude signals

Any one of these is sufficient to exclude:

1. **`in_reply_to_id` is set** — a structured reply.
2. **`content` contains a `quote-inline` class** — Bridgy Fed's marker for a bridged Bluesky quote-post.
3. **The post's own text matches `\bre:\s*https://bsky\.app/profile/\S+/post/\S+`** — catches a person manually typing `"RE: <bsky.app post URL>"` themselves, with no Bridgy Fed wrapper at all. Matched directly against the text because the actual signal is "this post's meaning depends on an unstated quoted post," not "Bridgy Fed specifically generated this" — both DID-based and handle-based profile URL forms match.

### Parameters

- **`CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER`** (default `0.4`) — the `base_score` multiplier applied to a Bluesky reply to a different author. See [Configuration: processing](Configuration-Processing).

## `link_share.py`

A second `base_score` devalue multiplier source alongside `context_dependency.py`, for a different low-value shape: a "bare link-share" — a post whose own text (URLs and hashtags stripped, whitespace collapsed, casefolded) is empty or a verbatim substring of its link card's title, i.e. an auto-crosspost or a link drop with no take of its own. `classify` returns `LINK_SHARE_DEVALUE_MULTIPLIER` (default `0.4`) in that case, `1.0` otherwise.

Unlike `context_dependency.py`, this only ever devalues, never excludes, so it runs in `run_cycle`'s per-post scoring loop rather than the earlier filter loop. It reads the card title from the platform's structured embed (`app.bsky.embed.external.title` for Bluesky, `card.title` for Mastodon) — no card, no devalue. Text-length is capped by `LINK_SHARE_MAX_ORIGINAL_CHARS` (default `200`): a post carrying more of its own words than that is never treated as bare, whatever the substring check says. The check deliberately uses local regex stripping rather than `util/text_normalize.normalize_text`, whose `split_camel_hashtags` would expand `#DallasCowboys` into words and break the substring match for a genuine bare share. See the [Ranking](Ranking#bare-link-share-devaluation) page.

### Parameters

- **`LINK_SHARE_DEVALUE_MULTIPLIER`** (default `0.4`) — the `base_score` multiplier for a bare link-share. Validated `0 < x ≤ 1` at startup. See [Configuration: processing](Configuration-Processing).
- **`LINK_SHARE_MAX_ORIGINAL_CHARS`** (default `200`) — the ceiling on a post's own stripped text length for it to still count as bare.

## How this evolves

This page describes `context_dependency.py`/`link_share.py` as they actually read today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
