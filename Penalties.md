# Penalties

The `base_score` devalue layer: `pipeline_stages/penalties.py` is one registry that runs
every content-derived penalty on a post and returns their combined multiplier.

```
base_score = positivity(sentiment) × topicality × recency_decay × penalty_multiplier
```

`penalty_multiplier` is the product of every registered penalty's own multiplier (`1.0`
means that penalty didn't apply). `compute_base_score` and `refresh_rankings` read only
`penalty_multiplier`; the per-penalty breakdown is persisted verbatim as
`processed_posts.penalty_detail` (JSONB) for auditing, e.g.
`{"context": 0.4, "link_share": 1.0, "aggregator": 1.0, "shape": 0.3, "shape_name": "nowplaying"}`.

Every factor is content-derived — post text, link card, home instance, reply structure —
never an engagement signal. See the [no-engagement-signals constraint](https://github.com/goodgorithm/goodgorithm/blob/main/CLAUDE.md).

## The registry

`penalties.py` **composes** the existing stage modules, it doesn't absorb them. Each entry
in `PENALTIES` is a `Penalty(name, evaluate)` where `evaluate(PenaltyContext) -> (multiplier,
extra_detail)` is a thin adapter:

| name | module | multiplier | applies to |
|---|---|---|---|
| `context` | `context_dependency.py` (devalue half only) | `CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER`, default `0.4` | a Bluesky reply to a different author |
| `link_share` | `link_share.py` | `LINK_SHARE_DEVALUE_MULTIPLIER`, default `0.4` | a link card whose own text adds nothing beyond the card title |
| `hashtag_bag` | `hashtag_bag.py` | `HASHTAG_BAG_DEVALUE_MULTIPLIER`, default `0.5` | a linkless post that is mostly hashtags with almost no prose of its own |
| `aggregator` | `aggregator_demote.py` | `AGGREGATOR_DEMOTE_MULTIPLIER`, default `0.3` | a Mastodon post whose home instance is on `aggregator_instances` |
| `syndication` | in `penalties.py` | `SYNDICATION_DEMOTE_MULTIPLIER`, default `0.3` | a post (either platform) linking through a `syndication_domains` domain — a dedicated RSS→social auto-poster / share-shortener (`dlvr.it`, `ift.tt`, …) |
| `quote` | in `penalties.py` | `QUOTE_FILTERED_DEMOTE_MULTIPLIER`, default `0.4` | a Bluesky post whose quoted post failed moderation (`quote_content` `reason == "filtered"`) — `not_found` quotes are left untouched |
| `shape` | `post_shape.py` | the matched shape's `devalue_multiplier` (`post_shapes` DB row or registry literal) | a post matching a registered structured-automated shape |
| `political` | in `penalties.py` | `POLITICAL_DEMOTE_MULTIPLIER`, default `0.5` | a post the classifier scores at or above `POLITICAL_DEVALUE_THRESHOLD` (default `0.5`) that survived the stricter exclude gate |

`penalties.apply(ctx)` iterates the registry, multiplies the multipliers, and records each
one (plus any extras, like `shape`'s `shape_name`) into `PenaltyResult.detail`.
`PenaltyContext` is assembled once per post in `run_cycle` and carries `source`,
`author_id`, `raw_json`, `text`, the filter loop's already-computed
`context_dependency.classify` result, the moderation lists (`aggregator_instances`,
`syndication_domains`, `post_shapes` config), and the already-resolved `quote_content` blob.

## Adding a penalty

One `PENALTIES` entry plus its evaluator and a true/false-positive fixture set. Nothing in
`ranking.py` / `pipeline.py` / `db.py` changes — they only ever see the single
`penalty_multiplier` — and the new penalty shows up in `penalty_detail` automatically.
Keep the mechanism in code (a curated domain list or an instance list can live in a
moderator-editable DB table, but regex/pattern logic stays in code — `processing/` is one
long-lived loop with no `re` timeout).

## Per-penalty detail

- **`context`** — see [Context and Link-Share](Context-and-Link-Share#context_dependencypy).
  Its *exclude* action (a Mastodon reply / quote-inline) still runs in `run_cycle`'s filter
  loop and deletes the post; only its *devalue* action (a Bluesky reply to a different
  author) feeds the box.
- **`link_share`** — see [Context and Link-Share](Context-and-Link-Share#link_sharepy). The
  author's own text (URLs and hashtags stripped) adds nothing beyond the card title —
  empty, a verbatim substring, or a near-subset of its words
  (`LINK_SHARE_TITLE_OVERLAP_RATIO`, default `0.85`) — or there's no card at all but a link
  plus a short hashtag-bag caption (`LINK_SHARE_THIN_CAPTION_CHARS` `35` /
  `LINK_SHARE_HASHTAG_BAG_RATIO` `0.3`). `LINK_SHARE_MAX_ORIGINAL_CHARS` (default `200`)
  caps how much of its own text a post can carry and still count as bare. The
  hashtag-bag trigger deliberately catches some genuine one-line hashtag-heavy human
  shares — the hashtag-bag gate keeps a plain "Happy birthday X! `<link>`" out.
- **`hashtag_bag`** — the linkless counterpart of `link_share`'s shape (c): a post with **no
  link**, at least `HASHTAG_BAG_MIN_HASHTAGS` (default `3`) hashtags, at most
  `HASHTAG_BAG_MAX_PROSE_WORDS` (default `3`) words of its own once hashtags/mentions/URLs/
  emoji/punctuation are stripped (hashtags removed, **not** expanded), and the hashtags
  outnumber those words — `#GrandCanyon #Arizona #Sunset …`, a 14-tag self-promo run.
  Keyword soup that surface-valence sentiment over-rates. Narrow on purpose so it never
  bites "short + positive" in general (a tagless "New Kirby? Looks cute!" is untouched).
- **`syndication`** — any of the post's linked hosts (via `util.url_extract.extract_all_urls`
  — the platform's structured embed/card plus every URL in its own text, since the two can
  point to different places) resolves to a host on the moderator-curated `syndication_domains`
  table — dedicated RSS→social auto-posters and share-shorteners (`dlvr.it`, `ift.tt`,
  `cstu.io`, …), seeded narrow; general shorteners (`bit.ly`, `buff.ly`) are left off (~40%
  false positives). Works on **both** platforms. See
  [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md).
- **`aggregator`** — the post's Mastodon home instance (via
  `bot_filter.canonical_account_id`) is on the moderator-curated `aggregator_instances`
  table. Mastodon-only; Bluesky has no per-instance federation. A *demote*, not an exclude
  — a separate table from `suppressed_domains` precisely because that one hard-deletes. See
  [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md).
- **`quote`** — the post's Bluesky quote resolved to a moderation-filtered quoted post, so
  `quote_resolver.py` stored `quote_content = {"status": "unavailable", "reason": "filtered"}`
  (adult self-label / labeler adult label / excluded hashtag / suppressed-domain link on the
  *quoted* post). The outer post is scored only on its own text, so a caption over adult
  content otherwise ranks on the caption. A *demote*, not an exclude — many matches are
  art-community endorsements of an 18+-flagged account or post whose own content is tame.
  `not_found` quotes (deleted / detached / blocked) are **not** penalised — near-pure
  collateral. The check is an exact match on that blob; no sub-reason is recorded. See
  [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#quote_resolverpy).
- **`shape`** — `post_shape.py`'s registry of structured-automated patterns: `nowplaying`
  radio bots, and `promo` (prose-heavy marketing — content-farm reposts, directory-submission
  CTAs, affiliate/referral, asset-store listings, SEO listicles, B2B pitch). The
  `post_shapes` DB table carries per-shape knobs (`enabled` / `devalue_multiplier` /
  `repeat_threshold`); the regexes stay in code. Composes with the
  [Bot Filter](Bot-Filter#post-shape-override)'s repeat-gated `is_bot` override, which reads
  the same registry.
- **`political`** — see [Ranking](Ranking#political-content-devaluation) and
  [Political Content Detection](Political-Content-Detection). A *demote*, not an exclude —
  the stricter pair (the classifier **and** an independent nearest-centroid signal, both
  above their own higher thresholds) already excludes outright in `run_cycle`'s hard-exclude
  step (see [Content Policy](Content-policy#political-content)); this catches whatever
  survives that gate using the classifier score alone, at a looser threshold.

## How this evolves

This page describes `penalties.py` as it actually reads today. If it and the code disagree,
trust the code, and tell us.
