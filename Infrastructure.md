# Infrastructure

This page documents the tools and architecture behind Goodgorithm's pipeline, published for transparency. It's meant to give anyone — contributors, journalists, or the curious — a clear picture of what the system is built on and why, without having to read the whole codebase to get the gist.

This is a description of our setup, not a tutorial guaranteed to reproduce it exactly. Provider pricing, free-tier limits, and product names change over time — verify current details with each provider before relying on them.

## Architecture overview

The pipeline is five distinct workloads, not one:

1. **Ingestion** — a long-lived process consuming the Bluesky Jetstream WebSocket, plus periodic Mastodon polling. Needs an always-on process, not serverless/request-triggered compute.
2. **Processing pipeline** — political and quality screening (a trained classifier's quality score is what actually drives ranking), deduplication, bot filtering, and diversity-aware ranking. CPU-bound at inference time; runs as its own long-lived service.
3. **API / backend** — serves the ranked feed to the app. A standard stateless, read-only HTTP service.
4. **Web frontend** — a PWA that consumes the API's `/feed` endpoint. Static assets, no server component of its own.
5. **ML training** — periodic (not continuous) retraining of the political and quality classifiers as language and labels shift. Run manually, not as a deployed service.

## Components, and why we chose them

### Data sources

Bluesky Jetstream and Mastodon public timelines — both open, unauthenticated protocols. No paid APIs, no scraping behind logins. This was a deliberate constraint: it keeps the data pipeline reproducible by anyone without needing special access or paid agreements.

### Domain & DNS — Cloudflare

DNS management and domain proxying. Also handles Email Routing for the project's `@goodgorithm.com` addresses (`contact@`, `security@`, `conduct@`), each forwarding to a real inbox.

### Relational storage — Postgres (via Supabase)

Stores post metadata and computed scores. We chose a managed Postgres provider with first-class branching support, so schema and pipeline changes can be tested against a staging database before touching production data. Schema changes are additive-only by policy (nullable/defaulted new columns, no drops/renames/type-narrowing in a single migration) — the backend services deploy sequentially, not atomically, so there's a routine multi-minute window where they run mismatched code, and a breaking schema change landing in that window would be a real problem.

### Cache / counters — Redis (self-hosted Valkey on Railway)

A self-hosted Valkey instance, running as its own Railway service on the same private network as the ingestion/processing/API services, holds dedup signature lookups and bot-filter velocity/self-duplication tracking. All of it is ephemeral, TTL'd state — Postgres holds every durable result, Redis is disposable, so the lack of managed backups/HA on this instance is a non-issue.

### Object storage — Cloudflare R2

The `goodgorithm-models` bucket stores model checkpoints, training datasets, and — in the interest of transparency — periodic public samples of what the pipeline ingested and selected. R2 is used specifically because it charges no egress fees: since training data and model weights are published publicly, letting people download them shouldn't cost anything extra.

A second bucket, `goodgorithm-corpus`, holds a long-lived archive of feed-eligible post text (text and light metadata only — no identities, no engagement signals, same moderation bar as the feed), being accumulated toward eventually training a domain-matched embedding. It is not used for anything today and is not yet public; if and when it is used for training, both the corpus and the resulting model will be published like everything else here.

### Backend hosting — Railway

Runs the always-on ingestion, processing, and API services, each independently deployable. We use separate staging and production environments so pipeline or schema changes can be verified before they reach the live feed.

### Static hosting — Cloudflare Workers (static assets)

Serves the PWA frontend. Workers rather than Cloudflare Pages, even though Pages is the more common choice for a static site, so that deploys stay CI-driven like every other service in this project rather than relying on Pages' dashboard-based git integration.

### ML training compute — Colab / Kaggle or local

Every model is small, classical ML (TF-IDF + logistic regression, a nearest-centroid over pretrained word embeddings), so training runs on CPU in minutes — in a free-tier notebook or any local Python environment, with no dedicated training infrastructure. Production inference (scoring incoming posts in real time) runs on CPU too.

### Source control & docs — GitHub

Code and version history live in the public GitHub repo. Public documentation — including this page — lives in the GitHub Wiki attached to that same repo. Planning, research notes, and the record of why past decisions were made live in the repo's GitHub issues (open and closed), not a separate system.

### Monitoring — Healthchecks.io & Better Stack

Healthchecks.io provides dead-man's-switch heartbeat monitoring for the ingestion and processing services (per environment) — catching silent failures where a service keeps crash-looping and restarting without ever surfacing as an infra-level alert. The processing heartbeat also carries its degraded state: a cycle that completes while anything is degraded pings the check's `/fail` endpoint instead, which alerts immediately and clears on the next plain ping — `processing/` has no public domain, so this is how an alive-but-degraded processing service pages. Better Stack runs external uptime checks against the API's health endpoint and the web frontend in both environments, plus a production-only check against `ingestion/`'s `GET /health/strict` — which returns `503` when ingestion reports `status: "degraded"`, so a degraded-but-still-running ingestion pages instead of staying invisible until someone looks. Checked every ~3 minutes, alert after 2 consecutive failures.

## Setting up an equivalent stack

Roughly, in order:

1. Register a domain and point its DNS at Cloudflare.
2. Create a Cloudflare account; set up Workers for static hosting and an R2 bucket for object storage.
3. Create a managed Postgres database (we use Supabase) for post metadata and scores, with a separate branch or instance for staging.
4. Deploy a self-hosted Redis or Valkey instance (we run Valkey on Railway, alongside the app services) for counters and dedup caching.
5. Create an always-on host for the ingestion/processing/API services (we use Railway), with separate staging and production environments for each.
6. Set up a GitHub repo and connect it to your host for git-based deploys.
7. Use a notebook environment (Colab, Kaggle, or local Jupyter) for periodic model retraining; everything runs on CPU.
8. Wire service credentials into your host's environment variables — see `.env.example` in the repo for the variable names required. Actual values are never committed to the repo, and account-specific details (IDs, connection strings, pricing tier) aren't published here either.

## What we deliberately didn't build

No paid data APIs and no authenticated scraping — Bluesky Jetstream and Mastodon public timelines are unauthenticated by design. This limits which sources we can pull from, but keeps the project reproducible without paid access or special agreements.

No GPU infrastructure — training, ranking, and inference all run on CPU; training is periodic and small.

Ranking never reads engagement signals — likes, reposts, replies, follower counts — from the source platform. That's an architectural constraint enforced by what data the pipeline even collects, not just a stated policy. See the [Mission](Mission) page for more on why.

## Caveats

This page describes architecture and reasoning, not exact account configuration, pricing, or setup steps guaranteed to work verbatim — those are specific to our own accounts and change over time. Treat it as a map of the system's shape, not a tutorial.
