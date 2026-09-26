# Local Development

Everything needed to run the full stack — Postgres, Redis, `ingestion`/`processing`/`api`/`web` — on your own machine instead of `staging`, from a clean checkout to a real post flowing end to end. Validated against Supabase CLI `2.113.0`.

For per-service install/run/test commands once everything's wired up, see `CLAUDE.md`'s Development section — this page covers the gap that section doesn't: where `DATABASE_URL`/`REDIS_URL` actually come from locally, and the order to bring things up in.

- [Prerequisites](#prerequisites)
- [What you'll end up running](#what-youll-end-up-running)
- [1. Local Postgres (Supabase CLI)](#1-local-postgres-supabase-cli)
- [2. Local Redis (Valkey)](#2-local-redis-valkey)
- [3. Models — no R2, optionally the real models locally](#3-models--no-r2-optionally-the-real-models-locally)
- [4. Wiring `.env` per service](#4-wiring-env-per-service)
- [5. Order of operations, with checkpoints](#5-order-of-operations-with-checkpoints)
- [Lightweight-by-default settings](#lightweight-by-default-settings)
- [What can't be made local](#what-cant-be-made-local)
- [Troubleshooting](#troubleshooting)
- [Also see](#also-see)

## Prerequisites

- **Docker Desktop**, installed *and running* (`docker info` must succeed, not just `docker --version`) — the Supabase CLI's local stack runs as Docker containers, and so does local Redis.
- **Supabase CLI** (`brew install supabase/tap/supabase`, or see [their install docs](https://supabase.com/docs/guides/cli)).
- **Node.js** (a current LTS — 20 or 22 — is the safe choice; `CLAUDE.md`'s Development section covers the per-service commands) and **`uv`**. On Node 24+/npm 12+, `npm install` prints `install scripts blocked … esbuild … fsevents … workerd` warnings — harmless here (the dev servers all still run), but if a build step ever fails oddly, an LTS Node is the first thing to rule out.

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
| `web/` (Vite) | 5173 | Open in a browser. |

(Supabase's local stack also starts a Kong gateway on 54321 and Mailpit on 54324 — neither is something this app uses directly; ignore them.)

## 1. Local Postgres (Supabase CLI)

`supabase/config.toml` is already committed to this repo, so there's no `supabase init` step — just run, from the repo root:

```bash
supabase start
```

First run pulls several Docker images (a couple of minutes); after that it's seconds. It applies all of `supabase/migrations/`'s migrations automatically, in filename order. When it finishes it prints a block including `DB_URL` and `STUDIO_URL` — the one you need is:

```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
```

**Checkpoint**: open Studio at `http://127.0.0.1:54323`, Table Editor — you should see `raw_posts`, `processed_posts`, `blocked_authors`, `flagged_author_clusters` (all empty), plus `suppressed_terms`, `suppressed_domains`, `aggregator_instances`, `post_shapes` (each with a handful of rows). Those last four carry their default moderation/penalty entries inside the migrations themselves — that's expected, not stray seed data (the `[db] seed` block in `config.toml` is disabled; this is different). If a table is missing entirely or a migration failed partway, the fix is `supabase db reset` (re-applies everything from scratch), not manual SQL surgery.

`supabase/config.toml` deliberately disables Auth/Storage/Realtime/Edge Functions/Analytics and DB seeding — this app talks to plain Postgres directly (no Supabase client libraries anywhere), so those would just be extra idle containers. If `docker ps` ever shows more `supabase_*` containers than the six in the table above, something re-enabled one of those sections.

## 2. Local Redis (Valkey)

```bash
docker run -d --name goodgorithm-valkey -p 6379:6379 valkey/valkey:8-alpine
```

`processing/`'s Redis client is stock `redis-py` speaking plain `redis://`, so local Valkey is a drop-in — no proxy or hosted instance needed.

**Checkpoint**: `docker exec goodgorithm-valkey valkey-cli ping` → `PONG`.

## 3. Models — no R2, optionally the real models locally

Leave every `R2_MODELS_*` var unset in `processing/.env` — local dev doesn't need the private bucket. That leaves two options:

- **No models (the default).** With no model source configured, the political and quality classifiers never load and fail open, the same path a production model outage takes (see the [Political Content Detection](Political-Content-Detection) and [Quality Classifier](Quality-Classifier) pages): nothing is excluded on political or quality grounds, and every post's `quality_score` is `NULL`, so `base_score` is `0.0` and feed order comes from MMR's diversity term alone. The feed still fills, so every checkpoint below still works — but local ranking says nothing about production's.
- **The real models, from a local directory.** Every live model version is published as a public GitHub Release, so no credentials are needed. From `processing/`:
  ```bash
  uv run python scripts/fetch_local_models.py
  ```
  This fills the gitignored repo-root `models/` directory with the newest release of each model (`--version quality-classifier=v1` pins one), laid out like the R2 bucket, and is safe to re-run. Then add to `processing/.env` (step 4):
  ```
  LOCAL_MODELS_DIR=../models
  GENSIM_DATA_DIR=../models/gensim-data
  ```
  `GENSIM_DATA_DIR` keeps the political centroid's word embeddings (~390MB, downloaded by gensim on the first run) inside the repo instead of `~/gensim-data`. Setting `LOCAL_MODELS_DIR` together with any `R2_MODELS_*` var makes `processing/` refuse to start.

  **Checkpoint**: the first `processing/` run logs `loaded quality classifier v1 (LocalDirModelStore)` (and the same for the political classifier and centroid), and new `processed_posts` rows carry `quality_method = tfidf_lr_v1` and a non-zero `base_score`. The long-lived loop's `/health` shows `"models_source": "local"`.

## 4. Wiring `.env` per service

Each service loads its **own** `.env` from its **own** working directory — this is not a shared root `.env`, despite the root `.env.example` listing every service's vars together for reference. You need three separate files:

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
`PORT=8081` moves `processing/`'s status server off its `8080` default so it doesn't collide with `ingestion/`'s (also `8080`). Only matters when you run `processing/` as the long-lived loop — `--once` (step 5c) never binds the port — but setting it now costs nothing.

**`api/.env`**:
```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
```

**`web/.env`**: just `cp web/.env.example web/.env` if you don't already have one — its default `VITE_API_BASE_URL=http://localhost:3000` already matches `api/`'s default port, no edit needed.

See "Lightweight-by-default settings" below for why `BLUESKY_SAMPLE_RATE`/`PROCESSING_BATCH_SIZE`/`PROCESSING_INTERVAL_SECONDS` are set to those specific values rather than left at their (staging-shaped) defaults.

## 5. Order of operations, with checkpoints

Bring services up in this order — each step's checkpoint confirms the previous ones actually worked before you move on.

**5a. Migrations** — already done in step 1 (`supabase start` applies them automatically). Checkpoint already covered there.

**5b. Ingestion → a `raw_posts` row**
```bash
cd ingestion && npm install && npm run dev
```
Watch the logs for `inserted N posts` lines from Mastodon (these show up within seconds) and `connected to Jetstream` from Bluesky. Checkpoint: `curl -s localhost:8080/health | python3 -m json.tool` shows connection state for both sources, and in Studio's SQL editor, `select count(*) from raw_posts;` should be rising above 0 within a minute or so.

**5c. Processing → a scored row**
```bash
cd processing && uv sync && uv run python src/main.py --once
```
This runs one full pass of everything `processing/`'s loop does — `run_cycle` itself (content/language/context filtering → political screening → quality screening, the hard-exclude gate whose surviving score becomes `base_score` → dedup → entity extraction → thumbnail resolution → a final per-post pass that computes bot score and `base_score`) followed by moderation recheck, reply/quote context resolution, and finally the ranking pass that actually sets `rank_score` — and exits, rather than looping. The right tool for "run once, inspect, repeat" local testing, rather than tuning the long-lived loop's interval. Checkpoint: the console log shows `processed N posts` and (once there's enough of a backlog) `refreshed rankings for N posts` with no errors; in Studio, `processed_posts` gains rows with `rank_score` set, `quality_method` `NULL` without local models, `tfidf_lr_v1` with them (see step 3). Run `--once` a few more times (ingestion keeps accumulating backlog in the background) if the first pass has nothing eligible yet — a single small batch often won't have enough volume for `refresh_rankings` to do anything interesting.

`--once` deliberately does not start `processing/`'s status server, so it never touches port 8081. If you instead run the long-lived loop (`uv run python src/main.py`, no flag), it binds `PORT` — step 4's `processing/.env` sets that to `8081`; without it the loop dies on `OSError: [Errno 48] Address already in use` because `ingestion/` already holds the `8080` default.

**5d. API → served over HTTP**
```bash
cd api && npm install && npm run dev
```
Checkpoint (two parts):

1. `curl -s localhost:3000/health` reports `"reachable": true`.
2. `curl -s "localhost:3000/v1/feed" | python3 -c "import json,sys; print(len(json.load(sys.stdin)['posts']))"` returns a number greater than 0. This is the real "the whole chain works" check: it goes green within a minute or two of `processing/` first finding enough backlog to rank.

**5e. Web → rendered**
```bash
cd web && npm install && npm run dev
```
Open `http://localhost:5173`. `web/` shows a single unfiltered feed (no category tabs) — real post text (not a spinner, not the empty state) means the whole chain — ingestion → processing → api → web — is live.

## Lightweight-by-default settings

| Var | Staging | Local | Why |
|---|---|---|---|
| `BLUESKY_SAMPLE_RATE` | `0.01` | `0.05` | fast enough to see posts land within a short session; nowhere near the full firehose |
| `PROCESSING_BATCH_SIZE` | `100` | `20` | a local session accumulates only a small backlog; keeps `--once`'s output readable |
| `PROCESSING_INTERVAL_SECONDS` | `600` | `60` | only relevant if you drop `--once` for the long-lived loop; a dev session wants faster iteration, not staging's cost-driven cadence |

Leave everything else — dedup/bot-filter/ranking tuning, Redis capacity limits, heartbeat URLs — at its default. Those are validated production behavior; changing them locally means testing a different algorithm than what's actually live, which defeats the point.

## What can't be made local

Bluesky Jetstream and Mastodon's public timelines are always-live, unauthenticated public endpoints — there's no local mock or offline mode for either (unlike `web/`'s `run-web` skill, which mocks a whole `api/` instance for frontend-only testing; that mock isn't reusable here since it bypasses `api/` entirely). This is intentional, not a gap: both are already free and reproducible without special access, so there's nothing worth building a fake version of. The practical corollary is that local content shows up on the real internet's timing, not on command — see step 5b's "watch the logs" framing rather than expecting instant data.

## Troubleshooting

- **`Cannot connect to the Docker daemon at unix:///.../docker.sock`** — Docker Desktop isn't running; start it and wait for the whale icon before retrying.
- **`supabase start` fails with a port already allocated** (54321-54324) — another `supabase start` or a stray Postgres is already bound to it; `supabase stop` first, or `lsof -iTCP -sTCP:LISTEN` to find what's holding it.
- **`command not found: supabase`** — `brew install supabase/tap/supabase`.
- **`EADDRINUSE` on 6379** — a stray Redis/Valkey (a Homebrew service, or an old container) is already listening; `docker ps` / `lsof -ti:6379 -sTCP:LISTEN`.
- **`EADDRINUSE` on 3000 / 8080 / 5173** — a previous run's `api`/`ingestion`/`web` dev server is still up: `lsof -ti:<port> -sTCP:LISTEN | xargs -r kill`.
- **`OSError: [Errno 48] Address already in use` from `processing/`'s long-lived loop** — its status server defaults to port `8080`, which `ingestion/` already holds. Set `PORT=8081` in `processing/.env` (step 4). `--once` doesn't hit this.
- **`DATABASE_URL is required`** (from `ingestion`/`api`) — the service's *own* `.env` (`ingestion/.env`/`api/.env`, not a root `.env`) wasn't created; see step 4.
- **`missing required env vars: DATABASE_URL, REDIS_URL`** (from `processing`) — same, for `processing/.env`.
- **No rows appearing in `raw_posts` after a couple of minutes** — expected occasionally; `BLUESKY_SAMPLE_RATE` is probabilistic and Mastodon only polls every 30s. Give it longer, or temporarily bump the sample rate.
- **Studio's `public` schema is empty right after `supabase start`** — a migration failed partway; check the CLI's own console output, or `supabase db reset` to re-apply everything from scratch.

## Also see

The [`local-dev-setup` Claude Code skill](https://github.com/goodgorithm/goodgorithm/blob/main/.claude/skills/local-dev-setup/SKILL.md) automates this same walkthrough interactively — it follows this page step by step rather than duplicating it, so if the two ever disagree, this page is the source of truth.
