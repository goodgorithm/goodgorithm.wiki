# The algorithm

This walks through exactly what happens to a post between the moment it's ingested and the moment it might appear in the ranked feed — every stage, every threshold, in the order they actually run. It's the mechanism behind the "no engagement signals, no LLM" claims on the [Mission](Mission) page.

For the function-level detail behind the scoring stages below — the exact order `processing/`'s pipeline runs its checks in, and why — see [Pipeline Internals](Pipeline-Internals).

**Ingestion → Dedup → Bot filter → Topicality → Sentiment → Category → Base score → Ranking (MMR) → API**

## 1. Ingestion

Two independent, always-on consumers write into a single `raw_posts` table, each post keyed by `(source, source_id)` so re-ingesting the same post is a no-op rather than a duplicate row.

**Bluesky** — a persistent WebSocket connection to the public Jetstream firehose, subscribed specifically to `app.bsky.feed.post` creation events. Reconnects with exponential backoff (5s → 60s cap) on any drop. Only posts with no language tag or an explicit `en` tag are kept.

**Mastodon** — polls the public timelines of eight instances (`fosstodon.org`, `hachyderm.io`, `sciences.social`, `journa.host`, `universeodon.com`, `mstdn.social`, `mas.to`, `mastodon.world`) every 30 seconds — each individually confirmed to have a genuinely open, unauthenticated public timeline, not assumed from a "popular instances" list. Only `public`-visibility, English posts are kept; HTML is stripped to plain text. Accounts that have opted out of discovery or search-engine indexing (the `discoverable`/`indexable` account fields) are skipped — public visibility isn't the same thing as consent for reuse.

Neither path touches an authenticated endpoint or a paid API.

## 2. Deduplication

Runs first in the processing cycle, since later stages need to know which posts are near-duplicates of each other.

Text is normalized (lowercased, URLs and @mentions stripped), broken into overlapping 4-word shingles, and hashed into a 128-permutation MinHash signature. The signature is banded into 16 LSH bands and checked against Redis for candidate matches from other recently-seen posts. A candidate is confirmed using the full MinHash Jaccard similarity — 0.7 or above counts as a near-duplicate.

The first post seen for a cluster is canonical; later near-duplicates join the same cluster as non-canonical. Only canonical posts are eligible for ranking. Redis state has a 24-hour TTL — a fixed window, not one that resets on every hit.

## 3. Bot filter

Defensive-only: this stage can exclude a post from ranking, but never boost one. Four purely content- and behavior-derived signals — nothing here reads likes, follows, or reposts:

- **Posting velocity** — posts in the last hour, capped at 15/hour for scoring.
- **Self-duplication** — has this author already posted into this exact dedup cluster before?
- **Lexical spam patterns** — link density, hashtag density, and ALL-CAPS ratio, each capped independently; the *worst* of the three counts, not the average.
- **Template repetition** — the same fixed skeleton (an author's first and last few words) wrapped around varying middle content, repeated across their posts — the shape dedup's whole-text similarity misses.

These combine into a weighted score — velocity 30%, self-duplication 25%, lexical 20%, template repetition 25% — and 0.5 or above flags a post as bot-like, excluding it from ranking. Velocity alone, even maxed out, can never cross that threshold by itself — a genuinely active person during breaking news shouldn't get flagged from that signal alone.

Some structured automated patterns are handled separately from the weighted score — a registry of "post shapes", of which a "now playing on `<station>`" radio/stream post is the first. Their individual signals are each too weak to add up, but the structure is unmistakable, so once one account repeats a shape a few times it's flagged outright. A one-off "now playing on …" from a real person can't reach that count.

## 4. Topicality

Combines two signals:

**TF-IDF salience** — within each processing batch, a post is scored by the mean weight of its top 3 TF-IDF terms, so it's judged by its most distinctive words, not diluted by length. Discounts pull down posts dominated by one repeated word and posts with almost no words at all (a bare hashtag, a link plus a word, an emoji string) — a couple of rare tokens aren't a topic.

**Entity burst** — [spaCy](https://spacy.io)'s named-entity recognizer extracts people, organizations, places, events, and similar entities. Each mention bumps a short-lived (3-hour) Redis counter per entity across the whole incoming stream. A post mentioning an entity currently spiking (up to 5 mentions in that window) gets its topicality score boosted, up to double.

## 5. Sentiment

A small convolutional neural network ([Kim 2014](https://arxiv.org/abs/1408.5882)-style: parallel convolutions over word embeddings, global max-pooling, dropout, a linear 3-way classifier), trained on five public sentiment datasets — [Sentiment140](https://help.sentiment140.com/for-students), [TweetEval](https://github.com/cardiffnlp/tweeteval)/[SemEval-2017](https://aclanthology.org/S17-2088/), [Tweet Sentiment Extraction](https://www.kaggle.com/competitions/tweet-sentiment-extraction), [GoEmotions](https://arxiv.org/abs/2005.00547), and [dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion) — harmonized into one negative/neutral/positive scheme, with Sentiment140's large, weakly-labeled bulk down-weighted so the four smaller human-labeled sets aren't drowned out — and exported to ONNX for lightweight, GPU-free inference.

Output is a single score from -1 to 1. If no trained model can be loaded, the pipeline falls back automatically to [VADER](https://ojs.aaai.org/index.php/ICWSM/article/view/14550), a rule-based sentiment lexicon — which scorer produced a given score is recorded alongside it, never hidden after the fact.

## 6. Category

Each post is also assigned one of four content categories — **science & technology, arts & culture, food & dining, diaries / daily life** — used to let a reader filter the feed to one subject. The primary mechanism is a trained TF-IDF + logistic-regression classifier (classical ML, same constraint as sentiment); a keyword/phrase matcher is the whole-process fallback when the classifier can't load, and which one produced a label is recorded per post. A post whose text doesn't clear a confidence threshold gets no category and simply won't appear under a category filter.

Category is deliberately **not** an input to the base score or the ranking below — it's a post-hoc filter on top of `rank_score`, never a scoring signal, so it can't quietly become a thumb on the scale.

## 7. Base score

Every post gets a single content-derived base score:

```
base_score = positivity(sentiment) × topicality × recency_decay × context_penalty × link_share_penalty × aggregator_penalty × shape_penalty
```

`positivity` is the sentiment score floored at zero. `recency_decay` halves every 12 hours and is a pure function of post age. `context_penalty`, `link_share_penalty`, `aggregator_penalty`, and `shape_penalty` are content-derived devalue multipliers, `1.0` for most posts: the first down-weights a Bluesky reply to a different author, the second a "bare link-share" whose own text adds nothing beyond its link card's title, the third a post from a Mastodon aggregator instance that only syndicates automated headline reposts, the fourth a post matching a registered "post shape" (a "now playing on `<station>`" radio bot, say) the bot filter didn't already exclude. There is no field anywhere in this computation that could carry a like, repost, or follower count, even accidentally.

## 8. Ranking (MMR)

Every processing cycle, the eligible pool is re-ranked from scratch. Eligible means: not bot-flagged, dedup-canonical, and sentiment score at or above 0.3. The pool is windowed to the last 72 hours — bounded tighter in practice by the current 24-hour data retention — and capped at the top 2,000 posts by base score if it's larger than that, so ranking stays computationally bounded.

Ranking uses [Maximal Marginal Relevance (MMR)](https://doi.org/10.1145/290941.291025): it greedily builds the ranked list one post at a time, picking whichever remaining post maximizes `0.7 × base_score − 0.3 × (similarity to posts already selected)`. Similarity blends three signals: TF-IDF cosine similarity and shared-entity overlap (the two content signals, weighted equally), plus a same-author term weighted much more heavily — two posts from one account count as "similar" for the diversity penalty regardless of topic, so a single prolific source can't keep refilling the feed from its own backlog once genuinely diverse alternatives run out. This is what stops one big story, or one loud source, from filling the feed.

## 9. Serving

The API is stateless, read-only, and unauthenticated — no login, nothing user-specific about the response. The feed is paginated with an opaque cursor so results stay stable as new posts get scored between requests. Every post includes its full component scores, not just its final position.

## Model training and publishing

The two trained models — the sentiment CNN and the category classifier — are trained separately from the always-on pipeline: periodically, by a human, in a notebook (the CNN on a free Colab or Kaggle GPU; the classifier needs no GPU). Each is published as an immutable, versioned artifact alongside audit metadata (dataset composition, evaluation metrics, the exact commit it was trained against). Promoting a version to "live" is a separate, deliberately-gated step from publishing it.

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
