# Topicality

Runs after dedup/bot-filter in the processing cycle, scoring how substantive or newsworthy a post's subject matter is — distinct from sentiment (is it positive) and distinct from spam detection (is it bot-like). Implementation lives in `processing/src/pipeline_stages/topicality.py`.

`topicality_score` (the combined signal below) is stored per post but isn't a `base_score` input today — see the [Ranking](Ranking) page — and isn't exposed via `/v1/feed` either. The entity list this module extracts still does real work, though: `RankablePost.entities` feeds MMR's diversity similarity matrix (shared-entity overlap between posts), independent of the scalar score.

## Two signals, combined

**TF-IDF salience** — how distinctive is this post's vocabulary within the current processing batch. **Entity burst** — is this post mentioning something currently spiking across the wider incoming stream, not just this one batch. Combined as:

```
score = tfidf_component * (1 + TOPICALITY_BURST_BOOST_WEIGHT * burst_component)
```

A fully-bursting entity mention can, at the default weight, double a post's score; a post that doesn't mention anything currently trending is scored on TF-IDF salience alone. A post with fewer than `TOPICALITY_MIN_DISTINCT_TERMS` distinct surviving terms has `burst_component` forced to `0` regardless of what it mentions — a near-wordless post riding a trending entity has no topic of its own to boost (see the distinct-term floor below).

## TF-IDF salience

TF-IDF ("term frequency – inverse document frequency") scores each word in a document by how often it appears in that document, discounted by how common it is across the whole corpus — a word that's frequent in one post but rare everywhere else scores high; a word that's common everywhere (like "the") scores near zero regardless of how often it appears in any one post. This project fits a fresh `TfidfVectorizer` once per processing batch (`_compute_tfidf`), scoring every post's vocabulary relative to that batch.

A post's salience score is the mean of its **top-K** TF-IDF weights (`TOPICALITY_TFIDF_TOP_K`, 3 by default) — its most distinctive terms, not diluted by the rest of its (possibly much longer) text.

### Deliberate deviations from `TfidfVectorizer`'s defaults

Three choices in `_compute_tfidf` depart from sklearn's out-of-the-box behavior, each fixing a specific problem:

- **`norm=None`** — sklearn's default L2 row-normalization scales each document's weight vector to unit length. For a short document with only one or two terms, that concentrates the *entire* unit-length budget onto those terms, pushing a single-word or emoji-only post's score toward the same ceiling as a genuinely substantive post. Raw (unnormalized) weights instead compare terms by their real corpus-wide rarity, independent of how sparse any one document happens to be.
- **`sublinear_tf=True`** — replaces raw term frequency with `1 + log(term frequency)`, so a term repeated many times within one post (spam-style repetition) doesn't linearly inflate that post's score.
- **No `max_df` cutoff** — sklearn's default lets you drop terms appearing in "too large" a fraction of documents. Every term is trivially "100% of the batch" when the batch itself is small (even a single post), so any `max_df < 1.0` risks silently dropping the *entire* vocabulary on a quiet cycle. English stopword removal already handles genuinely generic filler words, without this failure mode.

### Length, diversity, and distinct-term discounts

The raw top-K mean above has a structural bias: a longer post has more terms competing for a "top-3" slot, so it has more *chances* one of them lands in the corpus's high-IDF tail — independent of whether the post is actually more topical than a shorter one. Three discounts, applied as multiplicative factors on the raw top-K mean in `_top_k_mean`, correct for different facets of this. All are keyed on two per-post counts: **`token_count`** (every token the vectorizer's own tokenizer matched, stopwords and repeats included) and **`nnz`** (the number of *distinct* terms that survived stopword filtering into a nonzero TF-IDF weight).

- **Length** — `TOPICALITY_LENGTH_NORM_ALPHA` (default `0.3`): divides the top-K mean by `token_count ^ ALPHA`. Without it, Mastodon's longer posts (~500-character cap) carry roughly a 13–14% average topicality edge over Bluesky's shorter ones (300-character cap) purely from length, not content; `0.3` brings that within about 1–2% of parity without overcorrecting into a Bluesky-favoring gap (validated against a production sample).
- **Diversity** — `TOPICALITY_DIVERSITY_PENALTY_GAMMA` (default `0.5`): divides further by `(token_count / nnz) ^ GAMMA`. That ratio is large when a post's text is dominated by one or a few *repeated* words rather than varied vocabulary — the case the length discount alone can't catch, because a post that repeats one non-stopword term many times collapses to `nnz == 1` (like a genuinely short post) while `token_count` stays large. Real posts' `token_count / nnz` maxes around 14 even at the 99th percentile (median ~1.6), while a post degenerating to a single repeated term sits at 20+; `0.5` pushes that degenerate case into the bottom ~7% of the sample while leaving the length-discount parity essentially untouched (validated against a production sample). The two are deliberately orthogonal — a length discount strong enough to suppress repetition on its own would overshoot parity long before it did.
- **Distinct-term floor** — `TOPICALITY_MIN_DISTINCT_TERMS` (default `3`): scales the result by `min(1, nnz / TOPICALITY_MIN_DISTINCT_TERMS)`. Neither ratio discount above touches a genuinely near-wordless post — `token_count == nnz` there, so both collapse to `1`. That leaves a one- or two-distinct-term post (a bare hashtag, a link plus a word, an emoji string) carrying its full batch-relative IDF, routinely the batch *maximum* topicality, since one rare token in a two-token post is "100% distinctive". The floor attenuates any post with fewer than K surviving distinct terms in proportion to how few it has (`nnz == 1` → ×1/3, `nnz == 2` → ×2/3 at the default), and such a post is additionally denied the entity-burst boost entirely (see Entity burst). The `nnz ≤ 1` bucket is entirely vacuous or link-only, `nnz == 2` overwhelmingly so, and `nnz ≥ 3` — where the length discount and the Bluesky/Mastodon parity above operate — is completely unaffected (`min(1, nnz / 3) == 1`); validated against a production sample, and re-validate before changing, same as the other two.

## CamelCase hashtag splitting

Both TF-IDF fitting and entity extraction see a hashtag's words split apart (`util/text_normalize.py`'s `split_camel_hashtags`) rather than one opaque glued token — `#OfCourseItsGenocide` becomes `". Of Course Its Genocide"` before either stage ever sees it. TF-IDF gets this for free through its existing `normalize_text()` call (which runs the split first, before its own lowercasing — case boundaries are the whole signal a camelCase splitter has to work with). Entity extraction needed its own explicit call to `split_camel_hashtags` directly in `score_topicality`, since `normalize_text()` lowercases and spaCy's NER needs original casing to recognize proper nouns at all.

The leading `". "` (a sentence boundary, not just a space) is load-bearing: splitting words apart with a bare space can make NER *worse* rather than better, letting adjacent former-hashtags glue into one garbage multi-word entity now that the `#` boundary is gone with nothing replacing it. Inserting the period instead avoids this — it gives NER a real sentence-boundary signal to split on that a bare space doesn't.

## Entity burst

[spaCy](https://spacy.io)'s named-entity recognizer extracts people, organizations, places, and similar entities from each post's text (`extract_entities_typed`). Only entity types that plausibly signal a real topic or newsworthy subject are kept — `TOPICALITY_RELEVANT_ENTITY_LABELS` (default `PERSON,ORG,GPE,LOC,FAC,EVENT,NORP,WORK_OF_ART`), deliberately excluding spaCy's calendar/quantity-flavored labels (`DATE`, `CARDINAL`, `MONEY`, `PERCENT`, etc.), which are common but rarely a genuine topic signal on their own.

Every kept entity mention bumps a short-TTL Redis counter (`burst:entity:{name}`, `TOPICALITY_BURST_TTL_SECONDS`, 3 hours by default — a "spiking right now" signal, not a durable count). A post mentioning an entity that's crossed `TOPICALITY_BURST_THRESHOLD` (5 by default) mentions within that window gets the full burst boost; mentions below the threshold scale linearly toward it. A post below the `TOPICALITY_MIN_DISTINCT_TERMS` distinct-term floor gets no burst boost at all, whatever its entities are doing — see the distinct-term floor above. This is a genuinely different signal from TF-IDF salience: TF-IDF only measures rarity *within the current batch*, while burst tracks activity across the wider incoming stream over the last few hours, catching a story that's actually unfolding right now even if this particular batch only has one or two posts about it.

Redis keys truncate entity names to `TOPICALITY_ENTITY_KEY_MAX_LEN` characters (100 by default) — spaCy NER can produce long multi-word entity strings (a `WORK_OF_ART` or `EVENT` label especially) with no length bound otherwise, an unbounded-length key risk (see the [Configuration](Configuration) page's Redis capacity section). This only affects the Redis key name, never the `entities` field actually persisted per post.

`RedisBurstIndex.bump_entities` catches and degrades to the same shape it already returns for "no entities at all" (`[{} for _ in entities_by_post]`) if the Redis pipeline itself fails — every post's burst component becomes 0 for the batch, so `score` just falls back to plain `tfidf_component`. A pure signal weakening, no false signal in either direction, unlike [Bot Filter](Bot-Filter)'s or [Deduplication](Deduplication)'s own degrade paths — and it only touches the burst component of `topicality_score`, not the entity list itself, which comes from spaCy NER independent of Redis. Calls `infra/degradation.py`'s `record("topicality", ...)`, readable from `processing/`'s status endpoint. See CLAUDE.md's Service resilience section.

## Batch processing

Both the spaCy NER pass and the Redis burst-bump run once for the *whole processing batch*, not once per post — the same "batch, don't loop" shape `_compute_tfidf` already uses for TF-IDF fitting, applied consistently across the module:

- **Entity extraction** (`extract_entities_typed_batch`) runs every post's text through spaCy's `nlp.pipe()` in one call, which is more efficient than calling the NER pipeline once per text in a loop. The single-text `extract_entities_typed`/`extract_entities` functions still exist as convenience wrappers (and are what the tests exercise directly), but `score_topicality` itself calls the batch function directly, not the single-text ones.
- **Burst bumping** (`RedisBurstIndex.bump_entities`) takes every post's entity list at once and queues all of them into a single pipelined Redis call, rather than one pipelined call per post. This is lossless: Redis executes a pipeline's commands strictly in order, so a later post in the same batch still sees an earlier post's bump to a shared entity, exactly as it would if they were bumped one call at a time — just in one round trip for the whole batch instead of one per post.

## Parameters

All nine below are environment-configurable; the numeric defaults are an empirically-validated configuration — **treat any change as unvalidated** until re-checked against a real production sample, the same caution the [Configuration](Configuration) page gives `BLUESKY_SAMPLE_RATE`.

- **`TOPICALITY_TFIDF_TOP_K`** (default `3`) — how many of a post's top TF-IDF-weighted terms are averaged for its salience score. Must be at least 1 (validated at startup).
- **`TOPICALITY_LENGTH_NORM_ALPHA`** (default `0.3`) — the length-discount exponent; see above.
- **`TOPICALITY_DIVERSITY_PENALTY_GAMMA`** (default `0.5`) — the diversity-discount exponent (`(token_count / nnz) ^ GAMMA`); see above.
- **`TOPICALITY_MIN_DISTINCT_TERMS`** (default `3`) — the distinct-term floor: topicality is scaled by `min(1, nnz / this)` and the burst boost is suppressed below it. Must be at least 1 (validated at startup — it's used as a divisor). See above.
- **`TOPICALITY_BURST_THRESHOLD`** (default `5`) — mentions within the burst window needed to reach a "fully bursting" entity. Must be at least 1 (validated at startup — it's used as a divisor).
- **`TOPICALITY_BURST_BOOST_WEIGHT`** (default `1.0`) — how much a fully-bursting entity can boost a post's score; at the default, up to double.
- **`TOPICALITY_BURST_TTL_SECONDS`** (default `10800` = 3h) — how long the burst window is.
- **`TOPICALITY_ENTITY_KEY_MAX_LEN`** (default `100`) — Redis key truncation length for entity names; see above.
- **`TOPICALITY_RELEVANT_ENTITY_LABELS`** (default `PERSON,ORG,GPE,LOC,FAC,EVENT,NORP,WORK_OF_ART`) — comma-separated spaCy entity labels treated as topic-relevant.

## How this evolves

This page describes the topicality algorithm and its tuning as it actually reads today. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
