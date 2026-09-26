# Local Development

Everything needed to run the full stack — Postgres, Redis, `ingestion`/`processing`/`api`/`web`, plus the internal `labeling` tool — on your own machine instead of `staging`, from a clean checkout to a real post flowing end to end. Validated from an empty directory against Supabase CLI `2.117.0`, Node `26.9`, and `uv` `0.12.17`.

For per-service install/run/test commands once everything's wired up, see `CLAUDE.md`'s Development section — this page covers the gap that section doesn't: where `DATABASE_URL`/`REDIS_URL` actually come from locally, and the order to bring things up in.

- [Prerequisites](#prerequisites)
- [What you'll end up running](#what-youll-end-up-running)
- [1. Local Postgres (Supabase CLI)](#1-local-postgres-supabase-cli)
- [2. Local Redis (Valkey)](#2-local-redis-valkey)
- [3. Models — no R2, optionally the real models locally](#3-models--no-r2-optionally-the-real-models-locally)
- [4. Wiring `.env` per service](#4-wiring-env-per-service)
- [5. Order of operations, with checkpoints](#5-order-of-operations-with-checkpoints)
- [A feed without ingestion: the seed script](#a-feed-without-ingestion-the-seed-script)
- [Lightweight-by-default settings](#lightweight-by-default-settings)
- [Stopping, updating, and resetting](#stopping-updating-and-resetting)
- [What can't be made local](#what-cant-be-made-local)
- [Troubleshooting](#troubleshooting)
- [Also see](#also-see)

## Prerequisites

- **Docker Desktop**, installed *and running* (`docker info` must succeed, not just `docker --version`) — the Supabase CLI's local stack runs as Docker containers, and so does local Redis.
- **Supabase CLI** (`brew install supabase/tap/supabase`, or see [their install docs](https://supabase.com/docs/guides/cli)).
- **Node.js** and **`uv`**. Current Node releases work; on recent npm, `npm install` prints `install-scripts … not yet covered by allowScripts: esbuild … fsevents` warnings — harmless, every dev server still runs.
- **Network access on first run.** Beyond `npm install`/`uv sync`, the first `supabase start` pulls its Docker images (roughly a minute and a half), `processing/` downloads fastText's small (~1MB) language-ID model into the system temp directory on first use, and the optional real-models path (step 3) downloads ~390MB of word embeddings once.

There's no `docker-compose.yml` in this repo — Postgres comes from `supabase start`'s own managed stack; Redis is one standalone container you run yourself.

## What you'll end up running

| Process | Port | Notes |
|---|---|---|
| Local Postgres (`supabase start`) | 54322 | The one DB port the app actually talks to. |
| Local Supabase Studio | 54323 | A web UI for browsing tables — the easiest way to check your data, no `psql` needed. |
| Local Redis (Valkey container) | 6379 | `processing/`'s dedup/bot-filter state. |
| `ingestion/` status server | 8080 | `curl localhost:8080/health` |
| `processing/` status server | 8081 | `curl localhost:8081/health` — only bound when `processing/` runs as the long-lived loop (not `--once`). Defaults to `8080`, which collides with `ingestion/`; step 4 sets `PORT=8081` in `processing/.env` to avoid it. |
| `api/` | 3000 | `curl localhost:3000/v1/feed` |
| `labeling/` | 3001 | Optional. Defaults to `3000`, which collides with `api/`; step 4 sets `PORT=3001`. |
| `web/` (Vite) | 5173 | Open in a browser. |

`supabase start` runs six containers: `supabase_db_goodgorithm` (Postgres), `supabase_studio_goodgorithm`, `supabase_pg_meta_goodgorithm` (Studio's backend), `supabase_kong_goodgorithm` (API gateway, 54321), `supabase_rest_goodgorithm`, and `supabase_inbucket_goodgorithm` (Mailpit, 54324). Only the database and Studio matter to this app.

## 1. Local Postgres (Supabase CLI)

`supabase/config.toml` is already committed to this repo, so there's no `supabase init` step — just run, from the repo root:

```bash
supabase start
```

On a fresh machine it pulls several Docker images first; after that it starts in seconds. On a new database it applies all of `supabase/migrations/`'s migrations, in filename order. When it finishes it prints `DB_URL` and `STUDIO_URL` — the one you need is:

```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
```

**If you've run the stack before**, `supabase start` reuses your existing local database volume (it prints `Starting database from backup...`) and does **not** apply migrations added since. Bring it up to date with `supabase migration up --local` — see [Stopping, updating, and resetting](#stopping-updating-and-resetting).

**Checkpoint**: open Studio at `http://127.0.0.1:54323`, Table Editor. In `public`: `raw_posts`, `processed_posts`, `blocked_authors`, `flagged_author_clusters` (all empty), plus `suppressed_terms`, `suppressed_domains`, `aggregator_instances`, `post_shapes` (each with a handful of rows). In the `labeling` schema: `studies`, `posts`, `labels` (all empty). The rows in those four `public` tables are default moderation/penalty entries that ship inside the migrations themselves — expected, not stray seed data (the `[db] seed` block in `config.toml` is disabled). `supabase migration list --local` should show every migration file with a matching local entry. If a table is missing or a migration failed partway, the fix is `supabase db reset` (re-applies everything from scratch), not manual SQL surgery.

`supabase/config.toml` deliberately disables Auth/Storage/Realtime/Edge Functions/Analytics and DB seeding — this app talks to plain Postgres directly (no Supabase client libraries anywhere), so those would just be extra idle containers. If `docker ps` shows more `supabase_*` containers than the six listed above, something re-enabled one of those sections.

## 2. Local Redis (Valkey)

```bash
docker run -d --name goodgorithm-valkey -p 6379:6379 valkey/valkey:8-alpine
```

`processing/`'s Redis client is stock `redis-py` speaking plain `redis://`, so local Valkey is a drop-in — no proxy or hosted instance needed.

**Checkpoint**: `docker exec goodgorithm-valkey valkey-cli ping` → `PONG`.

## 3. Models — no R2, optionally the real models locally

Leave every `R2_MODELS_*` var unset in `processing/.env` — local dev doesn't need the private bucket. That leaves two options:

- **No models (the default).** With no model source configured, the political and quality classifiers never load and fail open, the same path a production model outage takes (see the [Political Content Detection](Political-Content-Detection) and [Quality Classifier](Quality-Classifier) pages): nothing is excluded on political or quality grounds, and every post's `quality_score` is `NULL`, so `base_score` is `0.0` and feed order comes from MMR's diversity term alone. `processing/` logs `no model source configured — … unavailable` once per model. The feed still fills, so every checkpoint below still works — but local ranking says nothing about production's.
- **The real models, from a local directory.** Every live model version is published as a public GitHub Release, so no credentials are needed. From `processing/` (after `uv sync`, step 5c):
  ```bash
  uv run python scripts/fetch_local_models.py
  ```
  This fills the gitignored repo-root `models/` directory with the newest release of each model (`--version quality-classifier=v1` pins one), laid out like the R2 bucket, and is safe to re-run. Then add to `processing/.env` (step 4):
  ```
  LOCAL_MODELS_DIR=../models
  GENSIM_DATA_DIR=../models/gensim-data
  ```
  `GENSIM_DATA_DIR` keeps the political centroid's word embeddings (~390MB, downloaded by gensim on the first run) inside the repo instead of `~/gensim-data`. Setting `LOCAL_MODELS_DIR` together with any `R2_MODELS_*` var makes `processing/` refuse to start.

  **Checkpoint**: the first `processing/` run logs `loaded political classifier v1 (LocalDirModelStore)`, `loaded political centroid signal v1 (LocalDirModelStore)`, and `loaded quality classifier v1 (LocalDirModelStore)`, and new `processed_posts` rows carry `quality_method = tfidf_lr_v1` and a non-zero `base_score`. In the long-lived loop, `/health`'s `config.models_source` is `"local"`; each model's `version` under `models` fills in once that model has loaded during the first cycle.

## 4. Wiring `.env` per service

Each service loads its **own** `.env` from its **own** working directory — this is not a shared root `.env`, despite the root `.env.example` listing every service's vars together for reference.

**`ingestion/.env`**:
```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
BLUESKY_SAMPLE_RATE=0.05
```

**`processing/.env`**:
```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
REDIS_URL=redis://localhost:6379
PROCESSING_BATCH_SIZE=20
PROCESSING_INTERVAL_SECONDS=60
PORT=8081
```
plus the two lines from step 3 if you want the real models. `PORT=8081` moves `processing/`'s status server off its `8080` default so it doesn't collide with `ingestion/`'s (also `8080`). Only matters when you run `processing/` as the long-lived loop — `--once` (step 5c) never binds the port — but setting it now costs nothing.

**`api/.env`**:
```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
```

**`web/.env`**: just `cp web/.env.example web/.env` if you don't already have one — its default `VITE_API_BASE_URL=http://localhost:3000` already matches `api/`'s default port, no edit needed.

**`labeling/.env`** (only if you'll run the labeling tool, step 5f):
```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
LABELING_ACCESS_TOKEN=local-dev-token
PORT=3001
```
`LABELING_ACCESS_TOKEN` is required — the service refuses to start without it — and is the shared secret you type into the tool's UI; any string works locally. `PORT=3001` keeps it off `api/`'s `3000`.

See "Lightweight-by-default settings" below for why `BLUESKY_SAMPLE_RATE`/`PROCESSING_BATCH_SIZE`/`PROCESSING_INTERVAL_SECONDS` are set to those specific values rather than left at their (staging-shaped) defaults.

## 5. Order of operations, with checkpoints

Bring services up in this order — each step's checkpoint confirms the previous ones actually worked before you move on.

**5a. Migrations** — already done in step 1 (`supabase start` applies them to a new database). Checkpoint already covered there.

**5b. Ingestion → a `raw_posts` row**
```bash
cd ingestion && npm install && npm run dev
```
Watch the logs for `connected to Jetstream` from Bluesky and `inserted N posts` lines from Mastodon (these show up within seconds). A steady stream of `delete commit … marked pending exclusion (no matching row yet)` lines is normal — Bluesky deletions for posts that were never ingested. Checkpoint: `curl -s localhost:8080/health | python3 -m json.tool` shows `"status": "ok"` and connection state for both sources, and in Studio's SQL editor, `select count(*) from raw_posts;` should be rising above 0 within a minute or so.

**5c. Processing → a scored row**
```bash
cd processing && uv sync && uv run python src/main.py --once
```
This runs one full pass of everything `processing/`'s loop does and exits, rather than looping:

1. `run_cycle` itself: content/language/context filtering → political screening → quality screening (the hard-exclude gate whose surviving score becomes `base_score`) → dedup → entity extraction → thumbnail resolution → a final per-post pass that computes bot score and `base_score`.
2. Then the sweeps, in order: moderation recheck, reply/quote context resolution, the ranking pass that actually sets `rank_score`, author resolution, existence recheck, retention cleanup, the blocked-author purge, and coordinated-network detection. (Corpus export also runs if enabled, which it never is locally.)

It's the right tool for "run once, inspect, repeat" local testing, rather than tuning the long-lived loop's interval. A pass takes a minute or two, mostly live calls to Bluesky's public AppView. Checkpoint: the console log shows `processed N posts` and `refreshed rankings for N posts` with no traceback; in Studio, `processed_posts` gains rows with `rank_score` set, and `quality_method` is `NULL` without local models, `tfidf_lr_v1` with them (see step 3). Run `--once` a few more times (ingestion keeps accumulating backlog in the background) if the first pass has nothing eligible yet.

`--once` deliberately does not start `processing/`'s status server, so it never touches port 8081. If you instead run the long-lived loop (`uv run python src/main.py`, no flag), it binds `PORT` — step 4's `processing/.env` sets that to `8081`; without it the loop dies on `OSError: [Errno 48] Address already in use` because `ingestion/` already holds the `8080` default.

**5d. API → served over HTTP**
```bash
cd api && npm install && npm run dev
```
Checkpoint (two parts):

1. `curl -s localhost:3000/health` reports `"reachable": true`.
2. `curl -s "localhost:3000/v1/feed" | python3 -c "import json,sys; print(len(json.load(sys.stdin)['posts']))"` returns a number greater than 0. This is the real "the whole chain works" check: it goes green as soon as a `processing/` pass has ranked something.

**5e. Web → rendered**
```bash
cd web && npm install && npm run dev
```
Open `http://localhost:5173`. `web/` shows a single unfiltered feed — real post text (not a spinner, not the empty state) means the whole chain — ingestion → processing → api → web — is live. Without local models every post's "Scores" bar is empty; that's the missing `quality_score`, not a rendering bug.

**5f. Labeling (optional)**
```bash
cd labeling && npm install && npm run dev
```
A fresh database has no studies, and studies are only created in SQL. To try the tool locally, add one in Studio's SQL editor:
```sql
insert into labeling.studies (slug, name, categories) values (
  'local-test', 'Local test study',
  '[{"id":"good","label":"Good","color":"#4C8C6B"},{"id":"bad","label":"Bad","color":"#B5563C"}]'::jsonb
);
```
Checkpoint: `curl -s localhost:3001/health` reports `"reachable": true`; `http://localhost:3001` asks for the access token (`LABELING_ACCESS_TOKEN` from step 4) and then lists the study, and `/study/local-test` opens it. Any `/api/…` call without the token returns `401`.

## A feed without ingestion: the seed script

For `api/`/`web/`-only work, skip ingestion and processing entirely: with just step 1 done, load 48 fake ranked posts (a mix of Bluesky/Mastodon, some with images and link cards):

```bash
docker exec -i supabase_db_goodgorithm psql -U postgres -d postgres < scripts/seed-local-feed.sql
```

It's idempotent (re-running replaces its own rows, matched by `pipeline_version = 'seed-v1'`), and its header has the one-line `DELETE` to remove them. If `processing/` also runs, its ranking pass re-ranks the seed rows alongside real posts, and they age out with the 24h retention like any other row.

## Lightweight-by-default settings

| Var | Staging | Local | Why |
|---|---|---|---|
| `BLUESKY_SAMPLE_RATE` | `0.01` | `0.05` | fast enough to see posts land within a short session; nowhere near the full firehose |
| `PROCESSING_BATCH_SIZE` | `100` | `20` | a local session accumulates only a small backlog; keeps `--once`'s output readable |
| `PROCESSING_INTERVAL_SECONDS` | `600` | `60` | only relevant if you drop `--once` for the long-lived loop; a dev session wants faster iteration, not staging's cost-driven cadence |

Leave everything else — dedup/bot-filter/ranking tuning, Redis capacity limits, heartbeat URLs — at its default. Those are validated production behavior; changing them locally means testing a different algorithm than what's actually live, which defeats the point.

## Stopping, updating, and resetting

- **Stop for the day**: stop the dev servers (Ctrl-C), then `supabase stop` (keeps the database) and `docker stop goodgorithm-valkey`. Next time: `supabase start` and `docker start goodgorithm-valkey`.
- **After pulling new migrations**: `supabase migration up --local` applies the pending ones to your existing local database. `supabase start` alone won't.
- **Start over with an empty database**: `supabase db reset` (re-applies every migration to a fresh schema, stack still running), or `supabase stop --no-backup` to delete the database volume entirely before the next `supabase start`.
- **Remove Redis state**: `docker rm -f goodgorithm-valkey`; step 2 recreates it empty. `processing/`'s Redis state is disposable by design.

## What can't be made local

Bluesky Jetstream and Mastodon's public timelines are always-live, unauthenticated public endpoints — there's no local mock or offline mode for either (unlike `web/`'s `run-web` skill, which mocks a whole `api/` instance for frontend-only testing; that mock isn't reusable here since it bypasses `api/` entirely). Both are already free and reproducible without special access, so there's nothing worth building a fake version of. The practical corollary is that local content shows up on the real internet's timing, not on command — see step 5b's "watch the logs" framing rather than expecting instant data. The same goes for `processing/`'s calls to Bluesky's public AppView (moderation recheck, context/author resolution, existence recheck).

## Troubleshooting

- **`Cannot connect to the Docker daemon at unix:///.../docker.sock`** — Docker Desktop isn't running; start it and wait for the whale icon before retrying.
- **`supabase start` fails with a port already allocated** (54321-54324) — another `supabase start` or a stray Postgres is already bound to it; `supabase stop` first, or `lsof -iTCP -sTCP:LISTEN` to find what's holding it.
- **`command not found: supabase`** — `brew install supabase/tap/supabase`.
- **A column or table from a recent change is missing locally** (`column … does not exist` from any service) — your local database predates a migration; `supabase migration up --local`.
- **`EADDRINUSE` on 6379** — a stray Redis/Valkey (a Homebrew service, or an old container) is already listening; `docker ps` / `lsof -ti:6379 -sTCP:LISTEN`.
- **`EADDRINUSE` on 3000 / 3001 / 8080 / 5173** — a previous run's dev server is still up, or `labeling/` was started without `PORT=3001` while `api/` holds `3000`: `lsof -ti:<port> -sTCP:LISTEN | xargs -r kill`.
- **`OSError: [Errno 48] Address already in use` from `processing/`'s long-lived loop** — its status server defaults to port `8080`, which `ingestion/` already holds. Set `PORT=8081` in `processing/.env` (step 4). `--once` doesn't hit this.
- **`DATABASE_URL is required`** (from `ingestion`/`api`/`labeling`) — the service's *own* `.env` (e.g. `ingestion/.env`, not a root `.env`) wasn't created; see step 4.
- **`missing required env vars: DATABASE_URL, REDIS_URL`** (from `processing`) — same, for `processing/.env`.
- **`LABELING_ACCESS_TOKEN is required`** (from `labeling`) — add it to `labeling/.env` (step 4).
- **`moderation recheck failed …` / `existence recheck failed … Read timed out`** from `processing/` — a transient Bluesky AppView timeout; those posts are retried on the next pass. Not a local-setup problem.
- **No rows appearing in `raw_posts` after a couple of minutes** — expected occasionally; `BLUESKY_SAMPLE_RATE` is probabilistic and Mastodon only polls every 30s. Give it longer, or temporarily bump the sample rate.
- **Studio's `public` schema is empty right after `supabase start`** — a migration failed partway; check the CLI's own console output, or `supabase db reset` to re-apply everything from scratch.

## Also see

The [`local-dev-setup` Claude Code skill](https://github.com/goodgorithm/goodgorithm/blob/main/.claude/skills/local-dev-setup/SKILL.md) automates this same walkthrough interactively — it follows this page step by step rather than duplicating it, so if the two ever disagree, this page is the source of truth.
