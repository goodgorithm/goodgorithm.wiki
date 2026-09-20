# Penalties

`pipeline_stages/penalties.py` is a registry of content-derived, observational-only
devalue signals. It computes and persists a `penalty_multiplier`/`penalty_detail` per
post, but **`compute_base_score` doesn't read it** — see the [Ranking](Ranking) page.
`base_score = quality_score × recency_decay` only; `penalty_multiplier` is audit data,
the same observational role `political_score` holds.

## The registry

Two entries today:

| name | module | multiplier | applies to |
|---|---|---|---|
| `context` | `context_dependency.py` (devalue half only) | `CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER`, default `0.4` | a Bluesky reply to a different author |
| `aggregator` | `aggregator_demote.py` | `AGGREGATOR_DEMOTE_MULTIPLIER`, default `0.3` | a Mastodon post whose home instance is on `aggregator_instances` |

`penalties.apply(ctx)` iterates the registry, multiplies the multipliers, and records
each one into `PenaltyResult.detail`, e.g. `{"context": 0.4, "aggregator": 1.0}`.
`PenaltyContext` is assembled once per post in `run_cycle` and carries `source`,
`author_id`, `raw_json`, `text`, the filter loop's already-computed
`context_dependency.classify` result, and `aggregator_instances`.

The labelled evaluation set behind the pipeline's own validation carries no
`author_id`/raw platform JSON to compute either signal from, so neither has measured
evidence either way yet — both stay active pending real data rather than being assumed
safe or unsafe to drop.

## Per-entry detail

- **`context`** — see [Context](Context). Its *exclude* action (a Mastodon reply /
  quote-inline) still runs in `run_cycle`'s filter loop and deletes the post; only its
  *devalue* action (a Bluesky reply to a different author) feeds this box.
- **`aggregator`** — the post's Mastodon home instance (via
  `bot_filter.canonical_account_id`) is on the moderator-curated `aggregator_instances`
  table. Mastodon-only; Bluesky has no per-instance federation. A separate table from
  `suppressed_domains` precisely because that one hard-deletes. See
  [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md).

## What's tracked but not read by anything

A few other signals are still fetched or computed each cycle without feeding
`penalty_multiplier` or `base_score`:

- **`syndication_domains`** — still loaded into `db.ModerationLists` every cycle, but
  `penalties.py`'s registry has no entry that reads it.
- **`post_shapes`**' `devalue_multiplier` column — `post_shape.py`'s shape match still
  feeds `bot_filter.py`'s repeat-gated `is_bot` override (see [Bot Filter](Bot-Filter#post-shape-override)), but its `devalue_multiplier` config isn't read by anything.
- **`political_score`** — persisted per post for audit, same as `penalty_detail`, but
  nothing devalues `base_score` off it. See [Political Content Detection](Political-Content-Detection) for the (separate, still-live) hard-exclude gate.
- **Quote-filtered content** — `quote_resolver.py` still marks a quoted post that failed
  moderation as `reason == "filtered"` on `quote_content`, and the web client still hides
  that embed, but nothing devalues the outer post's `base_score` for it.

None of these are wired into `ranking.py` today. Re-wiring any of them (or adding a new
entry) means one `PENALTIES` entry plus its evaluator — nothing in `ranking.py`/
`pipeline.py`/`db.py` needs to change, since they only ever see the single
`penalty_multiplier`.

## Adding a penalty

One `PENALTIES` entry plus its evaluator and a true/false-positive fixture set. Keep the
mechanism in code (a curated domain list or an instance list can live in a
moderator-editable DB table, but regex/pattern logic stays in code — `processing/` is one
long-lived loop with no `re` timeout).

## How this evolves

This page describes `penalties.py` as it actually reads today. If it and the code disagree,
trust the code, and tell us.
