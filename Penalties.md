# Penalties

`pipeline_stages/penalties.py` is a registry of content-derived, observational-only
devalue signals. It computes and persists a `penalty_multiplier`/`penalty_detail` per
post, but **`compute_base_score` doesn't read it** — see the [Ranking](Ranking) page.
`base_score = quality_score × recency_decay` only; `penalty_multiplier` is audit data,
the same observational role `political_score` holds.

## The registry

One entry today:

| name | module | multiplier | applies to |
|---|---|---|---|
| `aggregator` | `aggregator_demote.py` | `AGGREGATOR_DEMOTE_MULTIPLIER`, default `0.3` | a Mastodon post whose home instance is on `aggregator_instances` |

`penalties.apply(ctx)` iterates the registry, multiplies the multipliers, and records
each one into `PenaltyResult.detail`, e.g. `{"aggregator": 1.0}`.
`PenaltyContext` is assembled once per post in `run_cycle` and carries just `source`,
`author_id`, and `aggregator_instances` — everything the one entry needs.

A reply/quote-dependent post carries no entry in this registry at all — see
[Context](Context): its referenced content is resolved and folded directly into its own
`quality_score` via `min()`, so there's nothing left for a devalue multiplier to track
for it.

## Per-entry detail

- **`aggregator`** — the post's Mastodon home instance (via
  `bot_filter.canonical_account_id`) is on the moderator-curated `aggregator_instances`
  table. Mastodon-only; Bluesky has no per-instance federation. A separate table from
  `suppressed_domains` precisely because that one hard-deletes. See
  [`doc/MODERATION.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/MODERATION.md).

## What's tracked but not read by anything

A few other signals are still fetched or computed each cycle without feeding
`penalty_multiplier` or `base_score`:

- **`political_score`** — persisted per post for audit, same as `penalty_detail`, but
  nothing devalues `base_score` off it. See [Political Content Detection](Political-Content-Detection) for the (separate, still-live) hard-exclude gate.

`post_shapes` carries only `enabled`/`repeat_threshold` — see [Bot Filter](Bot-Filter#post-shape-override).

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
