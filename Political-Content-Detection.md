# Political Content Detection

How a post gets excluded or devalued for being political content. This page covers the *mechanism* — `processing/src/pipeline_stages/political_model.py`, `political_centroid.py`, and `political_exclude.py`. See `CLAUDE.md`'s Political content detection section for the policy-level why.

## Two signals, one exclude gate

Two independent signals score a post's likelihood of being political content, both classical (no LLM):

- **`political_model.py`** — a TF-IDF + logistic regression classifier, trained on `cardiffnlp/tweet_topic_multi` plus a hand-labelled political/civic-tone evaluation set, exported to ONNX (`training/political_classifier.ipynb`). R2 prefix `political-classifier`.
- **`political_centroid.py`** — a nearest-centroid signal: two mean word-vectors (political / non-political), computed from the same hand-labelled evaluation set over `glove-twitter-100` word embeddings (`gensim`), scored by comparing a post's own mean word-vector's cosine similarity to each. R2 prefix `political-centroid`.

Neither has a fallback if its model fails to load — unlike `sentiment.py`/`category_model.py`, there's no cheap keyword-matching equivalent worth building for this. A failed load just means that signal's score stays unavailable for the rest of that process's life.

`political_exclude.py`'s `is_political_excluded(classifier_score, centroid_score)` hard-excludes a post only when **both** scores clear their own threshold — not either alone. A missing score (either model unloaded) always returns `False`: a fail-open exclude, same discipline as every model-backed stage in this codebase.

## Thresholds

Two different operating points, deliberately:

- **Exclude** (`POLITICAL_EXCLUDE_CLASSIFIER_THRESHOLD` / `POLITICAL_EXCLUDE_CENTROID_THRESHOLD`, default `0.7128` / `0.0058`) — the strict pairing. Excluding is irreversible and invisible to the user, so both signals have to independently agree.
- **Devalue** (`penalties.py`'s `POLITICAL_DEVALUE_THRESHOLD`, default `0.5`) — the classifier's own natural decision boundary, used alone. Devalue is lower-stakes (a post stays visible, just ranked lower), so it doesn't need the centroid signal's agreement too.

Unlike `category_model.py`'s `confidence_threshold` (shipped inside `config.json` alongside the model), all four of these are plain env vars — see [Configuration: processing](Configuration-Processing).

## Why this doesn't protect civic-warm content

Neither signal measures tone — only topic. A genuinely warm, civic-minded post (a naturalization-ceremony photo, a first-time voter's excitement) scores just as "political" as a sharply partisan or negative one, and gets excluded or devalued at the same rate. This is a deliberate scope choice: catching political-topic content broadly was judged more valuable than the smaller cost of also catching its positive slice. A real, accepted gap, not a hidden one.

## Model loading and fail-open behavior

Both models load lazily, once per process, on first use (`_load_attempted` gate, same pattern as `sentiment.py`/`category_model.py`). `political_centroid.py`'s load additionally downloads `glove-twitter-100` itself (via `gensim`, from gensim's own remote host, not R2) — a real, accepted cold-start cost on every process restart, separate from the R2 fetch for the two centroid vectors.

`POLITICAL_METHOD`/`POLITICAL_MODEL_LOADED_VERSION` and `POLITICAL_CENTROID_METHOD`/`POLITICAL_CENTROID_MODEL_LOADED_VERSION` are `None` until a successful load, then `"tfidf_lr_v1"`/`"nearest_centroid_v1"` plus the resolved R2 version. The classifier's score and method are persisted per-post as `processed_posts.political_score`/`political_method`; the centroid signal's score is used only for the exclude decision and isn't separately persisted anywhere.

## `/health` reporting

Both signals report into `/health`'s `models` dict, same `{method, version}` shape as `sentiment`/`category` — see the Processing Infrastructure page's `infra/status_server.py` section.

## How this evolves

This page describes `political_model.py`/`political_centroid.py`/`political_exclude.py` as they actually read today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
