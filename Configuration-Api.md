# Configuration: api

Every environment variable `api/` reads, what it controls, and why the default is what it is. Variable *names* are also listed in `.env.example` at the repo root; real values are never committed — they're set per-service, per-environment in Railway (or a local `.env`). See [Configuration](Configuration) for the other services and the [Infrastructure](Infrastructure) page for the hosting setup these plug into.

Env vars are read directly (`process.env.X`), not through a shared config module the way `processing/` uses `config.py` — this service is small enough that each file reads what it needs inline.

## `DATABASE_URL` (required)

Postgres connection string. Checked in `server.ts` before the app starts listening.

## `DB_POOL_MAX_SIZE` (optional, default `5`)

`postgres.js` connection pool size. A separate, independent value from `processing/`'s own `DB_POOL_MAX_SIZE` — same name (both modules are called `db`), unrelated pools for unrelated services; they don't need to be kept in sync the way `BLUESKY_ADULT_LABEL_VALUES` does. See the [API Internals](API-Internals#dbts) page.

## `HEALTH_CHECK_TIMEOUT_MS` (optional, default `3000`)

How long `/health`'s database check waits before giving up and reporting the database unreachable, well under `postgres.js`'s own ~30s default connection timeout. See the [API Internals](API-Internals#dbts) page.

## `PORT` (optional, default `3000`)

The port the Fastify server listens on.

## `FEED_LIMIT_MAX` / `FEED_LIMIT_DEFAULT` (optional, default `100` / `20`)

The `maximum` and `default` for `/feed`'s `?limit=` query parameter, enforced by Fastify's schema validation (an out-of-range value 400s before the handler runs). See the [API Internals](API-Internals#routesfeedts) page.

## `GIT_COMMIT_SHA` / `RAILWAY_GIT_COMMIT_SHA` (optional)

The running deployment's commit SHA, reported by `/health`. `GIT_COMMIT_SHA` is set explicitly by `railway-deploy.sh`; `RAILWAY_GIT_COMMIT_SHA` is Railway's own auto-populated variable, currently unused in practice since this repo doesn't deploy via Railway's native GitHub trigger. See the [API Internals](API-Internals#routeshealthts) page.

## `RATE_LIMIT_MAX` / `RATE_LIMIT_TIME_WINDOW` (optional, default `100` / `1 minute`)

Requests per window per client IP (keyed on `X-Forwarded-For` via `trustProxy`, since there are no accounts to key on instead). **Treat as unvalidated** against real traffic patterns. See the [API Internals](API-Internals#appts) page.
