# Quality Classifier

How a post gets scored for overall feed-quality substance, and how that score became the
entire content-quality half of `base_score`. This page covers the *mechanism* —
`processing/src/pipeline_stages/quality_model.py` and `quality_exclude.py`. See
`CLAUDE.md`'s constraint #2 (No engagement signals in ranking) for the policy-level why.

## One signal, one hard-exclude gate

`quality_model.py` — a TF-IDF + logistic regression classifier, exported to ONNX
(`training/quality_classifier.ipynb`, R2 prefix `quality-classifier`) — scores
`P(genuinely_uplifting_and_substantive)` per post: positivity and substance judged
together as one learned signal, not sentiment and topicality combined mechanically. Unlike
the sentiment CNN or category classifier, it trains directly on Goodgorithm's own
hand-labelled evaluation set (`training/data/feed-quality-labels.json`, exported from the
`labeling` schema — see [`doc/LABEL_EXPORT.md`](https://github.com/goodgorithm/goodgorithm/blob/main/doc/LABEL_EXPORT.md)), not a public dataset — there's no existing corpus that
already encodes "would a human call this good for this feed specifically."

`quality_exclude.py`'s `is_quality_excluded(quality_score)` hard-excludes a post scoring
below `QUALITY_EXCLUDE_THRESHOLD` (default `0.39`). Unlike political detection's AND-gate,
this is a single-signal threshold — no structural combination (a second signal paired via
AND-gate, a majority-vote ensemble) beat the classifier alone at matched retention volume
when this was evaluated, so there's nothing else worth pairing it with. A missing score
(model not loaded) never excludes on its own — fail-open, same discipline as every other
model-backed stage.

A post that clears the gate carries its score forward as `quality_score`, which becomes
`RankablePost.quality_score` — the entire input to `compute_base_score` alongside
`recency_decay`. See the [Ranking](Ranking) page.

## Threshold

`QUALITY_EXCLUDE_THRESHOLD` (default `0.39`) is a good-retention-floor-constrained
measurement, not an unconstrained "best separation" point — chosen to keep enough of the
eligible pool ranking-eligible while still cutting the low end. Re-derived, not re-decided
ad hoc, on every training run — see the `release-quality-classifier` skill. Deliberately a
plain env var, same as `POLITICAL_EXCLUDE_CLASSIFIER_THRESHOLD`, not shipped inside
`config.json` the way `category_model.py`'s confidence threshold is.

## Model loading and fail-open behavior

Loads lazily, once per process, on first use (`_load_attempted` gate, same pattern as
`sentiment.py`/`category_model.py`/`political_model.py`). No fallback exists if the model
fails to load — there's no cheap keyword-matching equivalent worth building for "would a
human call this genuinely good" the way `taxonomy.py` covers category. A failed load
just means `quality_score`/`quality_method` stay `NULL` for every post for the rest of
that process's life, and `quality_exclude.py` fails open (nothing gets excluded on quality
grounds) until the next process restart.

`QUALITY_METHOD`/`QUALITY_MODEL_LOADED_VERSION` are `None` until a successful load, then
`"tfidf_lr_v1"` plus the resolved R2 version. Both are persisted per-post as
`processed_posts.quality_score`/`quality_method`.

## `/health` reporting

Reports into `/health`'s `models` dict, same `{method, version}` shape as
`sentiment`/`category`/`political` — see the Processing Infrastructure page's
`infra/status_server.py` section.

## How this evolves

This page describes `quality_model.py`/`quality_exclude.py` as they actually read today,
not a permanent contract. If this page and the code ever disagree, trust the code, and
tell us — that means this page is stale.
