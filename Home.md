# Goodgorithm docs

Goodgorithm is an open-source, free-forever, ad-free algorithmic feed of positive/uplifting public social posts. This wiki is the public documentation for the project — what it is, how it decides what to show you, and what it deliberately excludes.

- **[Mission](Mission)** — what Goodgorithm is for, and the three non-negotiable constraints every feature gets checked against.
- **[Algorithm](Algorithm)** — a step-by-step walkthrough of exactly what happens to a post between ingestion and the ranked feed.
- **[Content Policy](Content-Policy)** — what gets excluded from the feed, and why.
- **[Infrastructure](Infrastructure)** — the hosting/tooling stack behind the pipeline, and why each piece is used.

For code, issues, and contributing, see the [GitHub repo](https://github.com/goodgorithm/goodgorithm). If you're looking for quick answers rather than the full picture, the app itself has an in-app FAQ page.

## Dev

- **[Local Development](Local-Development)** — running the full stack (Postgres, Redis, ingestion/processing/api/web) on your own machine instead of staging, from zero to a post flowing end to end.

**Per-service structure:**

- **[Pipeline Internals](Pipeline-Internals)** — the orchestration core of `processing/` (the loop, the cadences, `run_cycle`'s stage order), and a map to every stage's own page below.
- **[API Internals](API-Internals)** — for `api/`: how a raw DB row becomes `/feed`'s response, starting with `attachments.ts`'s Bluesky/Mastodon embed parsing.
- **[Web Internals](Web-Internals)** — for `web/`: the PWA-and-Capacitor-native dual-target build, the `lib/`/`api/` layers, and the static first-paint shell.
- **[Web Components](Web-Components)** — for `web/`'s `components/` tree: the feed core, attachments/media rendering, and app chrome.
- **[Ingestion Internals](Ingestion-Internals)** — for `ingestion/`'s service structure and resilience: crash handling, connection-state tracking, and the status endpoint (protocol-level concepts live on the Bluesky Protocol/Mastodon pages instead).

**`processing/` stages and infrastructure:**

- **[Content Filtering](Content-Filtering)** — `content_filter.py`'s seven hard-exclude checks and `language_filter.py`'s non-English detection.
- **[Political Content Detection](Political-Content-Detection)** — the classifier + nearest-centroid signals and the AND-gate exclude.
- **[Quality Classifier](Quality-Classifier)** — the trained classifier behind `quality_score`, the hard-exclude gate, and how it became the sole input to `base_score`.
- **[Deduplication](Deduplication)** — how near-duplicate detection actually works (MinHash, LSH banding, Jaccard confirmation), explained from scratch, plus every tuning parameter.
- **[Bot Filter](Bot-Filter)** — the four bot/spam signals, their weights, and the Redis state behind them.
- **[Topicality](Topicality)** — how TF-IDF salience and entity-burst detection combine to score newsworthiness, explained from scratch, plus every tuning parameter.
- **[Penalties](Penalties)** — `penalties.py`'s one-entry registry (aggregator instance), computed and persisted purely for audit — not a `base_score` input.
- **[Context](Context)** — resolving a reply's/quote's target and folding it into `quality_score` via `min()`.
- **[Sentiment](Sentiment)** — the trained CNN, the VADER fallback, the ONNX I/O contract, and per-batch inference.
- **[Categorization](Categorization)** — how a post gets assigned one of the categories: the trained classifier, its keyword-matching fallback, and why neither has env-configurable tunables.
- **[Bluesky AppView Resolvers](Bluesky-AppView-Resolvers)** — `quote_resolver.py`, `moderation_recheck.py`, `author_resolver.py`, `existence_recheck.py`: the shared batched-`getPosts` shape.
- **[Thumbnail Resolution](Thumbnail-Resolution)** — how a missing link-card thumbnail gets filled in, and the SSRF defense (safe-URL checking, redirect re-validation) that makes fetching arbitrary poster-supplied URLs safe to do.
- **[Ranking](Ranking)** — how MMR turns the eligible pool into `rank_score`, the vectorized similarity computation behind it, and why there's both a time- and size-based cap on the candidate pool.
- **[Processing Infrastructure](Processing-Infrastructure)** — the `infra/` code: Postgres access, the Redis-capacity guard, heartbeat/degradation signals, the status endpoint, the model registry, coordinated-network detection.

**Configuration** — every environment-variable-driven tunable, one page per service:

- **[Configuration: ingestion](Configuration-Ingestion)** · **[Configuration: processing](Configuration-Processing)** · **[Configuration: api](Configuration-Api)** (index: **[Configuration](Configuration)**)

**Protocols:**

- **[Bluesky Protocol](Bluesky-Protocol)** — the AT Protocol / Bluesky concepts this codebase touches (AT-URIs, facets, moderation labels, event-stream framing, Jetstream), with links to the official specs.
- **[Mastodon](Mastodon)** — how polled instances are chosen, the account opt-out fields we respect, and the content-rendering quirks we work around.


