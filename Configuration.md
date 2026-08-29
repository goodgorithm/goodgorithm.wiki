# Configuration

Every environment-variable-driven tunable across the services: what it controls, and why the default is what it is. Variable *names* are also listed in `.env.example` at the repo root — these pages are where the reasoning behind each one lives, so code comments can stay short and point here instead of re-explaining it inline every time.

Real values are never committed anywhere — they're set per-service, per-environment in Railway (or a local `.env` for development). See the [Infrastructure](Infrastructure) page for the hosting setup these plug into.

One page per service:

- **[Configuration: ingestion](Configuration-Ingestion)** — the Jetstream sample rate, reconnect backoff, Mastodon instance list and poll cadence, label-stream kill switch, heartbeat.
- **[Configuration: processing](Configuration-Processing)** — the largest set, grouped by concern: DB pool and batch sizes, Redis capacity guard, trained-model pinning, cycle cadences, the moderation/author-resolution/network-detection throttles, and the per-stage tuning summaries (ranking, dedup, bot filter, topicality, …).
- **[Configuration: api](Configuration-Api)** — DB pool, health-check timeout, feed `?limit=` bounds, rate limiting, the commit-SHA vars.
