# The algorithm

This walks through exactly what happens to a post between the moment it's ingested and the moment it might appear in the ranked feed — every stage, every threshold, in the order they actually run. It's the mechanism behind the "no engagement signals, no LLM" claims on the [Mission](Mission) page.

For the function-level detail behind the scoring stages below — the exact order `processing/`'s pipeline runs its checks in, and why — see [Pipeline Internals](Pipeline-Internals).

**Ingestion → Political screening → Quality screening → Dedup → Topicality → Category → Sentiment → Bot filter → Base score → Ranking (MMR) → API**

Only two of these stages actually determine a post's `base_score`: quality screening produces the score itself, and the base score step applies a recency half-life on top of it. Dedup and bot filter decide *whether* a post is eligible to be ranked at all, not how highly. Topicality, category, and sentiment are computed and stored on every post — for the API response, for audit, and (topicality's extracted entities specifically) for ranking's own diversity check — but none of the three feeds `base_score`.

## 1. Ingestion

Two independent, always-on consumers write into a single `raw_posts` table, each post keyed by `(source, source_id)` so re-ingesting the same post is a no-op rather than a duplicate row.

**Bluesky** — a persistent WebSocket connection to the public Jetstream firehose, subscribed specifically to `app.bsky.feed.post` creation events. Reconnects with exponential backoff (5s → 60s cap) on any drop. Only posts with no language tag or an explicit `en` tag are kept.

**Mastodon** — polls the public timelines of eight instances (`fosstodon.org`, `hachyderm.io`, `sciences.social`, `journa.host`, `universeodon.com`, `mstdn.social`, `mas.to`, `mastodon.world`) every 30 seconds — each individually confirmed to have a genuinely open, unauthenticated public timeline, not assumed from a "popular instances" list. Only `public`-visibility, English posts are kept; HTML is stripped to plain text. Accounts that have opted out of discovery, search-engine indexing, or a local instance's own indexing (the `discoverable`/`indexable`/`noindex` account fields) are skipped — public visibility isn't the same thing as consent for reuse.

Neither path touches an authenticated endpoint or a paid API.

## 2. Political screening

A TF-IDF + logistic-regression classifier and a separate nearest-centroid signal over word embeddings each independently score how likely a post is to be political, right after content/language filtering and before dedup — a post this stage excludes never spends the downstream compute. Only when **both** clear their own threshold is the post hard-excluded — a deliberately strict pairing, since exclusion here is irreversible and invisible to the user. A post the exclude gate doesn't catch is left at full rank — the classifier's score is persisted for audit, but nothing currently devalues `base_score` off it. See the [Political Content Detection](Political-Content-Detection) page for the full mechanics.

## 3. Quality screening

A TF-IDF + logistic-regression classifier trained to judge overall feed-quality substance (see [Quality Classifier](Quality-Classifier)) scores every post from 0 to 1, right after political screening. A post scoring below `QUALITY_EXCLUDE_THRESHOLD` (default `0.39`) is hard-excluded here — this is the real quality floor for the whole feed, not a downstream ranking penalty. A post that clears it carries its score forward as `quality_score`, which becomes the *entire* content-quality input to the base score in step 9 below — the only one of this page's numbered stages, besides recency, that actually determines a post's rank.

Both this classifier and political screening's load once per process from R2 and fail open (never exclude) if the model can't load — a model outage degrades the feed, it doesn't take it down.

## 4. Deduplication

Text is normalized (lowercased, URLs and @mentions stripped), broken into overlapping 4-word shingles, and hashed into a 128-permutation MinHash signature. The signature is banded into 16 LSH bands and checked against Redis for candidate matches from other recently-seen posts. A candidate is confirmed using the full MinHash Jaccard similarity — 0.7 or above counts as a near-duplicate.

The first post seen for a cluster is canonical; later near-duplicates join the same cluster as non-canonical. Only canonical posts are eligible for ranking. Redis state has a 24-hour TTL — a fixed window, not one that resets on every hit.

## 5. Topicality

Combines two signals:

**TF-IDF salience** — within each processing batch, a post is scored by the mean weight of its top 3 TF-IDF terms, so it's judged by its most distinctive words, not diluted by length. Discounts pull down posts dominated by one repeated word and posts with almost no words at all (a bare hashtag, a link plus a word, an emoji string) — a couple of rare tokens aren't a topic.

**Entity burst** — [spaCy](https://spacy.io)'s named-entity recognizer extracts people, organizations, places, events, and similar entities. Each mention bumps a short-lived (3-hour) Redis counter per entity across the whole incoming stream. A post mentioning an entity currently spiking (up to 5 mentions in that window) gets its topicality score boosted, up to double.

The resulting `topicality_score` is stored per post but isn't a `base_score` input (see Base score below) — it's the extracted entity list, not the scalar, that still does real work: MMR's diversity term (see Ranking below) uses shared entities between posts to judge topical overlap.

## 6. Category

Each post is also assigned one of four content categories — **science & technology, arts & culture, food & dining, diaries / daily life**. The primary mechanism is a trained TF-IDF + logistic-regression classifier (classical ML, same constraint as sentiment); a keyword/phrase matcher is the whole-process fallback when the classifier can't load, and which one produced a label is recorded per post. A post whose text doesn't clear a confidence threshold gets no category.

Category is deliberately **not** an input to the base score or the ranking below — it's a post-hoc filter available through `api/`'s `?category=` param (used by evaluation tooling, not by any shipped UI today), never a scoring signal, so it can't quietly become a thumb on the scale.

## 7. Sentiment

A small convolutional neural network ([Kim 2014](https://arxiv.org/abs/1408.5882)-style: parallel convolutions over word embeddings, global max-pooling, dropout, a linear 3-way classifier), trained on five public sentiment datasets — [Sentiment140](https://help.sentiment140.com/for-students), [TweetEval](https://github.com/cardiffnlp/tweeteval)/[SemEval-2017](https://aclanthology.org/S17-2088/), [Tweet Sentiment Extraction](https://www.kaggle.com/competitions/tweet-sentiment-extraction), [GoEmotions](https://arxiv.org/abs/2005.00547), and [dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion) — harmonized into one negative/neutral/positive scheme, with Sentiment140's large, weakly-labeled bulk down-weighted so the four smaller human-labeled sets aren't drowned out — and exported to ONNX for lightweight, GPU-free inference.

Output is a single score from -1 to 1. If no trained model can be loaded, the pipeline falls back automatically to [VADER](https://ojs.aaai.org/index.php/ICWSM/article/view/14550), a rule-based sentiment lexicon — which scorer produced a given score is recorded alongside it, never hidden after the fact.

`sentiment_score` is stored and returned by the API on every post, but — like `topicality_score` — it isn't a `base_score` input; the quality classifier judges overall substance directly rather than being handed a separate positivity signal to combine. It stays computed and exposed because the shipped Android app's API contract still depends on the field being present.

## 8. Bot filter

Defensive-only: this stage can exclude a post from ranking, but never boost one. Four purely content- and behavior-derived signals — nothing here reads likes, follows, or reposts:

- **Posting velocity** — posts in the last hour, capped at 15/hour for scoring.
- **Self-duplication** — has this author already posted into this exact dedup cluster before?
- **Lexical spam patterns** — link density, hashtag density, and ALL-CAPS ratio, each capped independently; the *worst* of the three counts, not the average.
- **Template repetition** — the same fixed skeleton (an author's first and last few words) wrapped around varying middle content, repeated across their posts — the shape dedup's whole-text similarity misses.

These combine into a weighted score — velocity 30%, self-duplication 25%, lexical 20%, template repetition 25% — and 0.5 or above flags a post as bot-like, excluding it from ranking. Velocity alone, even maxed out, can never cross that threshold by itself — a genuinely active person during breaking news shouldn't get flagged from that signal alone.

Some structured automated patterns are handled separately from the weighted score — a registry of "post shapes", of which a "now playing on `<station>`" radio/stream post is the first. Their individual signals are each too weak to add up, but the structure is unmistakable, so once one account repeats a shape a few times it's flagged outright. A one-off "now playing on …" from a real person can't reach that count.

Scored last among this page's stages, immediately before base score below — but it can only ever exclude a post from ranking, never change its `base_score` value.

## 9. Base score

Every post that survives quality screening gets a single content-derived base score:

```
base_score = quality_score × recency_decay
```

`recency_decay` halves every 12 hours and is a pure function of post age. `quality_score` is the score from stage 3 above — the same value that gated whether the post reached this far at all. There is no field anywhere in this computation that could carry a like, repost, or follower count, even accidentally.

A separate, content-derived devalue registry (currently just aggregator-instance syndication — see the [Penalties](Penalties) page) is computed and stored per post, but purely for audit: it doesn't multiply into `base_score` above. Same for the political classifier's own audit-only score from step 2.

## Reply and quote context resolution

A Bluesky reply or quote-post, or Mastodon's equivalent conventions (a structured reply, or a `quote-inline`/`RE:` reference to a Bluesky post), doesn't carry enough meaning on its own to judge fairly, so the pipeline resolves what it's replying to or quoting before scoring it. The post is written with no `quality_score` on its first pass — sinking it to the bottom of ranking, the same fail-open path a quality-model outage uses — while a separate, throttled sweep fetches the reference: for a Bluesky reply, the thread's *original* post, not just the immediate parent (Bluesky's own reply record already names the thread root, so this costs no extra lookup); for a quote, the quoted post; for a Mastodon reply, the thread root via Mastodon's own thread-context API.

The referenced post goes through the same content/language/political checks a normal post gets, and gets its own `quality_score` the same way. The final score is `min(the reply's own quality_score, the referenced post's quality_score)` — a conservative floor, never a boost: a thread never scores better than its weaker half. If the referenced content fails any check, the whole post is excluded, not just devalued. If it can't be resolved at all (deleted, network failure), the post falls back to scoring on its own merit alone.

See [Pipeline Internals](Pipeline-Internals) and [Context](Context) for the mechanism.

## 10. Ranking (MMR)

Every processing cycle, the eligible pool is re-ranked from scratch. Eligible means: not bot-flagged and dedup-canonical — the quality floor has already been applied as a hard exclude in stage 3, so there's no separate score-based eligibility check here. The pool is windowed to the last 72 hours — bounded tighter in practice by the current 24-hour data retention — and capped at the top 2,000 posts by base score if it's larger than that, so ranking stays computationally bounded.

Ranking uses [Maximal Marginal Relevance (MMR)](https://doi.org/10.1145/290941.291025): it greedily builds the ranked list one post at a time, picking whichever remaining post maximizes `0.7 × base_score − 0.3 × (similarity to posts already selected)`. Similarity blends three signals: TF-IDF cosine similarity and shared-entity overlap (the two content signals, weighted equally), plus a same-author term weighted much more heavily — two posts from one account count as "similar" for the diversity penalty regardless of topic, so a single prolific source can't keep refilling the feed from its own backlog once genuinely diverse alternatives run out. This is what stops one big story, or one loud source, from filling the feed.

## 11. Serving

The API is stateless, read-only, and unauthenticated — no login, nothing user-specific about the response. The feed is paginated with an opaque cursor so results stay stable as new posts get scored between requests. Every post includes its full component scores, not just its final position.

## Model training and publishing

Five trained classifiers run through this pipeline — the sentiment CNN, the category classifier, the political classifier, the political centroid signal, and the quality classifier — each trained separately from the always-on pipeline: periodically, by a human, in a notebook (the CNN needs a free Colab/Kaggle GPU; the others don't). Each is published as an immutable, versioned artifact alongside audit metadata (dataset composition, evaluation metrics, the exact commit it was trained against). Promoting a version to "live" is a separate, deliberately-gated step from publishing it.

Every time a version is promoted to production, its weights are also mirrored to a public GitHub Release, so the exact models running in production are genuinely downloadable by anyone — not just claimed to be open.

## Data retention

Both Postgres and Redis retain the last 24 hours of posts and pipeline state — an alpha-stage cap to limit storage growth, not a correctness requirement.

## What's deliberately excluded

- **No account-level engagement metrics** — likes, reposts, replies, follower counts — anywhere in scoring or ranking.
- **No LLM anywhere in this pipeline.** Every stage above is classical ML/NLP.
- **No personalization.** Everyone sees the same ranked feed.

See the [Mission](Mission) page for why these are non-negotiable, not just current defaults.

## Caveats

This is a young, actively-changing pipeline — thresholds and weights may shift as real data comes in. The full source code is public if you want the exact current numbers.
