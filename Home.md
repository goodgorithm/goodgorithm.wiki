# Goodgorithm docs

Goodgorithm is an open-source, free-forever, ad-free algorithmic feed of positive/uplifting public social posts. This wiki is the public documentation for the project — what it is, how it decides what to show you, and what it deliberately excludes.

- **[Mission](Mission)** — what Goodgorithm is for, and the three non-negotiable constraints every feature gets checked against.
- **[Algorithm](Algorithm)** — a step-by-step walkthrough of exactly what happens to a post between ingestion and the ranked feed.
- **[Content Policy](Content-Policy)** — what gets excluded from the feed, and why.
- **[Infrastructure](Infrastructure)** — the hosting/tooling stack behind the pipeline, and why each piece was chosen.

For code, issues, and contributing, see the [GitHub repo](https://github.com/goodgorithm/goodgorithm). If you're looking for quick answers rather than the full picture, the app itself has an in-app FAQ page.

## Dev

- **[Local Development](Local-Development)** — running the full stack (Postgres, Redis, ingestion/processing/api/web) on your own machine instead of staging, from zero to a post flowing end to end.
- **[Pipeline Internals](Pipeline-Internals)** — a deeper, implementation-level companion to the Algorithm page: the actual function-by-function structure of `processing/`'s pipeline, for anyone about to modify it.
- **[API Internals](API-Internals)** — the same, for `api/`: how a raw DB row becomes `/feed`'s response, starting with `attachments.ts`'s Bluesky/Mastodon embed parsing.
- **[Web Internals](Web-Internals)** — the same, for `web/`: the PWA-and-Capacitor-native dual-target build, infinite scroll and anti-repeat cursor persistence, and the score-bar scaling math.
- **[Ingestion Internals](Ingestion-Internals)** — the same, for `ingestion/`'s service structure and resilience: crash handling, connection-state tracking, and the status endpoint (protocol-level concepts live on the Bluesky Protocol/Mastodon pages instead).
- **[Deduplication](Deduplication)** — how near-duplicate detection actually works (MinHash, LSH banding, Jaccard confirmation), explained from scratch, plus every tuning parameter.
- **[Bot Filter](Bot-Filter)** — the four bot/spam signals, their weights, and the Redis state behind them.
- **[Topicality](Topicality)** — how TF-IDF salience and entity-burst detection combine to score newsworthiness, explained from scratch, plus every tuning parameter.
- **[Categorization](Categorization)** — how a post gets assigned one of the 8 categories: the trained classifier, its keyword-matching fallback, and why neither has env-configurable tunables.
- **[Thumbnail Resolution](Thumbnail-Resolution)** — how a missing link-card thumbnail gets filled in, and the SSRF defense (safe-URL checking, redirect re-validation) that makes fetching arbitrary poster-supplied URLs safe to do.
- **[Ranking](Ranking)** — how MMR turns the eligible pool into `rank_score`, the vectorized similarity computation behind it, and why there's both a time- and size-based cap on the candidate pool.
- **[Configuration](Configuration)** — every environment-variable-driven tunable across the services: what it controls, and why the default is what it is.
- **[Bluesky Protocol](Bluesky-Protocol)** — the AT Protocol / Bluesky concepts this codebase touches (AT-URIs, facets, moderation labels, event-stream framing, Jetstream), with links to the official specs.
- **[Mastodon](Mastodon)** — how polled instances are chosen, the account opt-out fields we respect, and the content-rendering quirks we work around.


