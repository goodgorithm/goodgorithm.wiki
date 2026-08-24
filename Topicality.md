# Topicality

Runs after dedup/bot-filter in the processing cycle, scoring how substantive or newsworthy a post's subject matter is — distinct from sentiment (is it positive) and distinct from spam detection (is it bot-like). Implementation lives in `processing/src/pipeline_stages/topicality.py`.

## Two signals, combined

**TF-IDF salience** — how distinctive is this post's vocabulary within the current processing batch. **Entity burst** — is this post mentioning something currently spiking across the wider incoming stream, not just this one batch. Combined as:

```
score = tfidf_component * (1 + TOPICALITY_BURST_BOOST_WEIGHT * burst_component)
```

A fully-bursting entity mention can, at the default weight, double a post's score; a post that doesn't mention anything currently trending is scored on TF-IDF salience alone.

## TF-IDF salience

TF-IDF ("term frequency – inverse document frequency") scores each word in a document by how often it appears in that document, discounted by how common it is across the whole corpus — a word that's frequent in one post but rare everywhere else scores high; a word that's common everywhere (like "the") scores near zero regardless of how often it appears in any one post. This project fits a fresh `TfidfVectorizer` once per processing batch (`_compute_tfidf`), scoring every post's vocabulary relative to that batch.

A post's salience score is the mean of its **top-K** TF-IDF weights (`TOPICALITY_TFIDF_TOP_K`, 3 by default) — its most distinctive terms, not diluted by the rest of its (possibly much longer) text.

### Deliberate deviations from `TfidfVectorizer`'s defaults

Three choices in `_compute_tfidf` depart from sklearn's out-of-the-box behavior, each fixing a specific problem:

- **`norm=None`** — sklearn's default L2 row-normalization scales each document's weight vector to unit length. For a short document with only one or two terms, that concentrates the *entire* unit-length budget onto those terms, pushing a single-word or emoji-only post's score toward the same ceiling as a genuinely substantive post. Raw (unnormalized) weights instead compare terms by their real corpus-wide rarity, independent of how sparse any one document happens to be.
- **`sublinear_tf=True`** — replaces raw term frequency with `1 + log(term frequency)`, so a term repeated many times within one post (spam-style repetition) doesn't linearly inflate that post's score.
- **No `max_df` cutoff** — sklearn's default lets you drop terms appearing in "too large" a fraction of documents. Every term is trivially "100% of the batch" when the batch itself is small (even a single post), so any `max_df < 1.0` risks silently dropping the *entire* vocabulary on a quiet cycle. English stopword removal already handles genuinely generic filler words, without this failure mode.

### Length normalization

The raw top-K mean above has a structural bias: a longer post has more terms competing for a "top-3" slot, so it has more *chances* one of them lands in the corpus's high-IDF tail — independent of whether the post is actually more topical than a shorter one. This showed up as a real, measurable problem: scored against a real production sample, the undiscounted formula gave Mastodon's longer posts (~500-character cap) a consistent topicality edge over Bluesky's shorter ones (300-character cap), purely from length, not content.

`TOPICALITY_LENGTH_NORM_ALPHA` (default `0.3`) fixes this by discounting the raw top-K mean by `(distinct term count) ^ ALPHA`. The value was chosen empirically, replaying a real production sample through both formulas: the undiscounted formula gave Mastodon roughly a 13-14% average topicality edge over Bluesky; 0.3 brings that within about 1-2% of parity, without overcorrecting into a Bluesky-favoring gap in the other direction.

**Why `nnz == 1` is deliberately a no-op**: for a post with exactly one distinct term, `1 ^ ALPHA == 1` for *any* value of `ALPHA` — so a genuine single-term post's score still depends entirely on that one term's real rarity, completely undiscounted. This is what stops the length discount from reopening the exact single-word/emoji-spam scoring bug `norm=None` above was already chosen to close — a fix for one problem can't be allowed to quietly reopen the other.

## CamelCase hashtag splitting

Both TF-IDF fitting and entity extraction see a hashtag's words split apart (`util/text_normalize.py`'s `split_camel_hashtags`) rather than one opaque glued token — `#OfCourseItsGenocide` becomes `". Of Course Its Genocide"` before either stage ever sees it. TF-IDF gets this for free through its existing `normalize_text()` call (which runs the split first, before its own lowercasing — case boundaries are the whole signal a camelCase splitter has to work with). Entity extraction needed its own explicit call to `split_camel_hashtags` directly in `score_topicality`, since `normalize_text()` lowercases and spaCy's NER needs original casing to recognize proper nouns at all.

The leading `". "` (a sentence boundary, not just a space) is load-bearing: splitting words apart with a bare space can make NER *worse* rather than better, letting adjacent former-hashtags glue into one garbage multi-word entity now that the `#` boundary is gone with nothing replacing it. Inserting the period instead avoids this — it gives NER a real sentence-boundary signal to split on that a bare space doesn't.

## Entity burst

[spaCy](https://spacy.io)'s named-entity recognizer extracts people, organizations, places, and similar entities from each post's text (`extract_entities_typed`). Only entity types that plausibly signal a real topic or newsworthy subject are kept — `TOPICALITY_RELEVANT_ENTITY_LABELS` (default `PERSON,ORG,GPE,LOC,FAC,EVENT,NORP,WORK_OF_ART`), deliberately excluding spaCy's calendar/quantity-flavored labels (`DATE`, `CARDINAL`, `MONEY`, `PERCENT`, etc.), which are common but rarely a genuine topic signal on their own.

Every kept entity mention bumps a short-TTL Redis counter (`burst:entity:{name}`, `TOPICALITY_BURST_TTL_SECONDS`, 3 hours by default — a "spiking right now" signal, not a durable count). A post mentioning an entity that's crossed `TOPICALITY_BURST_THRESHOLD` (5 by default) mentions within that window gets the full burst boost; mentions below the threshold scale linearly toward it. This is a genuinely different signal from TF-IDF salience: TF-IDF only measures rarity *within the current batch*, while burst tracks activity across the wider incoming stream over the last few hours, catching a story that's actually unfolding right now even if this particular batch only has one or two posts about it.

Redis keys truncate entity names to `TOPICALITY_ENTITY_KEY_MAX_LEN` characters (100 by default) — spaCy NER can produce long multi-word entity strings (a `WORK_OF_ART` or `EVENT` label especially) with no length bound otherwise, an unbounded-length key risk (see the [Configuration](Configuration) page's Redis capacity section). This only affects the Redis key name, never the `entities` field actually persisted per post.

`RedisBurstIndex.bump_entities` catches and degrades to the same shape it already returns for "no entities at all" (`[{} for _ in entities_by_post]`) if the Redis pipeline itself fails — every post's burst component becomes 0 for the batch, so `score` just falls back to plain `tfidf_component`. A pure ranking-input weakening, no false signal in either direction, unlike [Bot Filter](Bot-Filter)'s or [Deduplication](Deduplication)'s own degrade paths. Calls `infra/degradation.py`'s `record("topicality", ...)`, readable from `processing/`'s status endpoint. See CLAUDE.md's Service resilience section.

## Batch processing

Both the spaCy NER pass and the Redis burst-bump run once for the *whole processing batch*, not once per post — the same "batch, don't loop" shape `_compute_tfidf` already uses for TF-IDF fitting, applied consistently across the module:

- **Entity extraction** (`extract_entities_typed_batch`) runs every post's text through spaCy's `nlp.pipe()` in one call, which is more efficient than calling the NER pipeline once per text in a loop. The single-text `extract_entities_typed`/`extract_entities` functions still exist as convenience wrappers (and are what the tests exercise directly), but `score_topicality` itself calls the batch function directly, not the single-text ones.
- **Burst bumping** (`RedisBurstIndex.bump_entities`) takes every post's entity list at once and queues all of them into a single pipelined Redis call, rather than one pipelined call per post. This is lossless: Redis executes a pipeline's commands strictly in order, so a later post in the same batch still sees an earlier post's bump to a shared entity, exactly as it would if they were bumped one call at a time — just in one round trip for the whole batch instead of one per post.

## Parameters

All seven below are environment-configurable; the numeric defaults are an empirically-validated configuration — **treat any change as unvalidated** until re-checked against a real production sample, the same caution the [Configuration](Configuration) page gives `BLUESKY_SAMPLE_RATE`.

- **`TOPICALITY_TFIDF_TOP_K`** (default `3`) — how many of a post's top TF-IDF-weighted terms are averaged for its salience score. Must be at least 1 (validated at startup).
- **`TOPICALITY_LENGTH_NORM_ALPHA`** (default `0.3`) — the length-discount exponent; see above.
- **`TOPICALITY_BURST_THRESHOLD`** (default `5`) — mentions within the burst window needed to reach a "fully bursting" entity. Must be at least 1 (validated at startup — it's used as a divisor).
- **`TOPICALITY_BURST_BOOST_WEIGHT`** (default `1.0`) — how much a fully-bursting entity can boost a post's score; at the default, up to double.
- **`TOPICALITY_BURST_TTL_SECONDS`** (default `10800` = 3h) — how long the burst window is.
- **`TOPICALITY_ENTITY_KEY_MAX_LEN`** (default `100`) — Redis key truncation length for entity names; see above.
- **`TOPICALITY_RELEVANT_ENTITY_LABELS`** (default `PERSON,ORG,GPE,LOC,FAC,EVENT,NORP,WORK_OF_ART`) — comma-separated spaCy entity labels treated as topic-relevant.

## How this evolves

This page describes the topicality algorithm and its tuning as it actually reads today. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
