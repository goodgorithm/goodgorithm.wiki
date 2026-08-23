# Categorization

How a post gets assigned one of the 4 categories (`science_technology`, `arts_culture`, `food_dining`, `diaries_daily_life`) that `/feed`'s `?category=` filter and `web/`'s category selector use (displayed as "Daily Life" in the UI). This page covers the *mechanism* — `processing/src/pipeline_stages/category_model.py` and `taxonomy.py`. For *why* these 4 categories, why a trained classifier replaced the original keyword-only version, why the set was narrowed from an intermediate 8 down to 4 once real production data existed (issue #37), why `gaming` was later swapped for `diaries_daily_life` (issue #62, following issue #61's investigation), and why some categories (`animals`, `kindness_community`, `environment_nature`) were dropped entirely even earlier, see `CLAUDE.md`'s Category filtering section — that history isn't repeated here.

## Two paths, one process-wide choice

Exactly the same shape as [sentiment scoring](Pipeline-Internals#sentimentpy): a trained model if it loads, a simpler rule-based fallback if it doesn't, decided once per process and never revisited mid-run.

- **`category_model.py`** — a TF-IDF + one-vs-rest logistic regression classifier, trained on a trimmed subset of `cardiffnlp/tweet_topic_multi` and exported to ONNX (`training/category_classifier.ipynb`; see the `release-category-classifier` skill to train/publish a new version). This is the primary mechanism when available.
- **`taxonomy.py`** — a hand-curated keyword/phrase lookup table. The whole-process fallback for when the classifier can't load at all (R2 unconfigured, network error, nothing published yet) — the direct parallel to VADER's role for the sentiment CNN.

`category_model.categorize()` attempts `load_model()` exactly once, on its first call in a process's lifetime (`_load_attempted` gate, same pattern as `sentiment.py`'s `_load_attempted`). `CATEGORY_METHOD` (`"tfidf_lr_v1"` or `"keyword_v1"`) is stored on every scored post, so a mixed-history feed is always auditable after the fact.

## Label-order-mismatch validation

A model's ONNX graph declares its output width, but nothing statically guarantees that width's *order* matches `config.json`'s declared `labels` list — a corrupted or hand-edited `config.json` published after training would load without error and then confidently mislabel every post, a silent-wrong-answer failure a shape check alone wouldn't catch.

`load_model()` guards against this with a one-time smoke-test inference call right after loading — run `"smoke test"` through the model, and confirm the *actual* output width matches `len(labels)`. If they disagree, the load is treated as a failure (same as an R2 network error) and the process falls back to `taxonomy.py` for its whole lifetime, logged once.

## Confidence threshold

Unlike `sentiment.py` (no threshold — every post gets a score), the classifier only assigns a category if its top class's probability clears `confidence_threshold`, a value published *inside* `config.json` alongside the model itself, not a local constant or env var. Below threshold, `categorize()` returns `None` — "no confident category," the same semantic outcome as `taxonomy.py` matching nothing. This lives with the model version specifically so a retrained model can ship its own recalibrated threshold without a code or config change on the `processing/` side.

## Why category_model.py has no tunable env vars

`dedup.py`, `bot_filter.py`, and `topicality.py` all have thresholds baked into `processing/`'s own code, which is why those got `{MODULE}_*` env vars. `category_model.py` has no equivalent — its one tunable number (`confidence_threshold`) is data that ships with the trained model, resolved at load time, not a code-level constant. There's nothing here to env-configure. (`sentiment.py` has no threshold at all, baked-in or otherwise — every post always gets a score, no abstain concept; the only sentiment-related cutoff is `ranking.py`'s own `>= 0.3` eligibility floor, entirely outside this file. See [Pipeline Internals](Pipeline-Internals#sentimentpy).)

## Why taxonomy.py's term lists aren't env vars either

`CATEGORY_TERMS`, `CATEGORY_PHRASES`, and `CATEGORY_PRIORITY` are large curated data structures (a curated set of terms across 4 categories), not simple numeric knobs — putting them behind env vars wouldn't make them easier to tune, just harder to review (no diff, no code review trail for a moderation-adjacent list). They also encode the same 4-category set that's already hand-duplicated by necessity across `processing/`, `api/`, and `web/` (see `CLAUDE.md`'s Category taxonomy section) — a deliberate, existing design this doesn't try to change.

## taxonomy.py's two matching modes

The pipeline's TF-IDF `top_terms` (see [Topicality](Topicality)) are unigrams only — changing that would touch the live ranking signal, out of scope for a fallback categorizer. That means a category signal that's only unambiguous as a phrase — "farmers market," "video game" — can never appear whole in `top_terms`; only "farmers" and "market" separately, each too generic on its own to safely match. So `taxonomy.py` runs two independent checks and sums their hits:

- **`CATEGORY_TERMS`** — single words, matched via set intersection against `entities ∪ top_terms`.
- **`CATEGORY_PHRASES`** — multi-word phrases, matched as substrings against the post's own normalized text directly (not `top_terms`, which wouldn't contain them).

## Scoring and tie-break

For each of the 4 categories, `categorize()` sums term hits and phrase hits into one integer score. The category with the highest score wins; a tie is broken by `CATEGORY_PRIORITY`'s fixed order (roughly: how much a category benefits from unambiguous vocabulary vs. common words that could plausibly appear elsewhere). A post that scores zero across every category returns `None` — expected for a large share of posts, not a bug; `None` just means this post doesn't show up under any `?category=` filter.

## Tokenization and a known ONNX numerical-fidelity gap

As of `v5`, the trained classifier's `TfidfVectorizer` uses `stop_words=None` and a widened `token_pattern` (`\b\w+\b` instead of sklearn's default 2-character-minimum) — both exist to keep sklearn's own tokenization and skl2onnx's exported ONNX graph in agreement about which bigrams exist in a document. Either a removed stopword or a dropped short token fragment (e.g. the `s` in `it's`) leaves a gap that sklearn still bridges into a bigram from the surviving neighbors, but that skl2onnx's exported graph doesn't reproduce — see `CLAUDE.md`'s Category filtering section (issue #63) for the full diagnosis and why each fix takes the shape it does.

A separate, smaller gap is known and accepted rather than fixed: skl2onnx's export of `sublinear_tf=True` computes a measurably different weight than sklearn whenever a term repeats within one post. Bounded (audited at p99 diff 0.016 against the full `test_2021` set) and pre-existing in every version, not something `v5` introduced — the ONNX/sklearn parity check's tolerance (`atol=0.03` as of `v5`) is set with this in mind, not to paper over a regression. See `CLAUDE.md` for the full numbers.

## Batching

The category classifier's export uses `skl2onnx`'s `StringTensorType([None, 1])`, a genuinely dynamic first dimension (confirmed directly against `training/category_classifier.ipynb`'s export cell) — `sentiment.py`'s CNN gained the equivalent (`torch.onnx.export`'s `dynamic_axes`) as of issue #52, see the [Pipeline Internals](Pipeline-Internals#sentimentpy) page's Batching section; before that it was hard-fixed at batch=1. So `run_cycle` calls `category_model.categorize_batch(kept_posts, topicality_results)` once per cycle instead of looping `categorize()` per post — one ONNX inference call for the whole batch, same shape as [Topicality](Topicality)'s batched spaCy pass. `categorize()`/`_categorize_with_model` remain as single-post wrappers around the batch primitives (`categorize_batch`/`_categorize_with_model_batch`), matching `extract_entities_typed`'s relationship to `extract_entities_typed_batch`.

## How this evolves

This page describes `category_model.py`/`taxonomy.py` as they actually read today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
