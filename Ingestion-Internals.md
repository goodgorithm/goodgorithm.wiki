# Ingestion internals

A deeper, implementation-level companion for `ingestion/` — the actual function-by-function structure of the service and the reasoning behind it, for anyone about to modify it. See the [Bluesky Protocol](Bluesky-Protocol) and [Mastodon](Mastodon) pages for the protocol-level concepts `bluesky.ts`/`blueskyLabels.ts`/`mastodon.ts` touch; this page covers service structure and resilience instead — crash handling, connection-state tracking, and the status endpoint.

## `index.ts`

The process entrypoint: guards on `DATABASE_URL` being set, starts all three ingestion subsystems (`bluesky.ts`, `blueskyLabels.ts`, `mastodon.ts`) plus the heartbeat pinger and the status server, and registers a `SIGTERM` handler that closes the Postgres pool before exiting.

### Global crash backstop

`process.on("unhandledRejection", ...)`/`process.on("uncaughtException", ...)` — both log with full context, then exit. The global crash backstop is defense-in-depth: every async call site in `bluesky.ts`/`blueskyLabels.ts`/`mastodon.ts` already has a local try/catch (`blueskyLabels.ts`'s `safeConnect()` wrapper exists specifically to avoid an unhandled rejection on its async `connect()`), so it only matters for a future gap. It exists to crash loudly and log clearly, not to run past an unplanned error — matching `processing/`'s own "an uncaught failure should crash loudly" stance for its Postgres calls (see CLAUDE.md's Service resilience section).

## `createdAt.ts` — capping future timestamps

`capCreatedAt(declared, observed)` returns the earlier of the source's declared timestamp and our own observed time, and is what both paths write to `raw_posts.created_at`: `bluesky.ts` passes `record.createdAt` and the Jetstream event's `time_us` (when the event passed through the firehose, the closest equivalent to the AppView's `indexedAt`); `mastodon.ts` passes `status.created_at` and the poll's response time. This mirrors Bluesky's own `sortAt = min(createdAt, indexedAt)`. Bluesky's `createdAt` is client-declared and never overridden by the PDS, and a federated Mastodon status carries its origin server's clock, so both can be in the future. `created_at` drives `processing/`'s recency decay and 24h retention, so an uncapped future value would keep full recency until its claimed time and never be cleaned up. No grace window: a declared time even seconds ahead is replaced by the observed time. A backdated value is kept as-is, and a missing or unparseable one falls back to the observed time. The original declared value stays in `raw_json`.

## Connection/poll state tracking

This state exists purely to feed the status endpoint below — each module's actual ingestion logic is unchanged, only what it additionally records.

- **`bluesky.ts`** / **`blueskyLabels.ts`** — each exports `getConnectionState()`, returning `{connected, connectedAt, lastMessageAt, reconnectDelayMs}` (`blueskyLabels.ts`'s also includes `disabled`, for when `DISABLE_LABEL_FILTER` is set — a deliberately-off subsystem is a different state than a struggling one). These are module-level variables, not closure-local to `startBlueskyIngestion()`/`startBlueskyLabelIngestion()`, specifically so a getter function outside that closure can read them — both functions are only ever called once, from `index.ts`, so this costs nothing in practice.
- **`mastodon.ts`** — `getInstanceStatus()` returns a per-instance `{lastSuccessAt, lastErrorAt, lastError}` map, populated inside `pollInstance` on every poll outcome (`sinceId`, a pure pagination cursor, is the only other thing that persists across cycles). Both Bluesky connections and all 8 Mastodon instances funnel into the same heartbeat counter (see below), so without this, a single instance going fully silent would be invisible short of reading logs.

## `statusServer.ts`

`ingestion/` is otherwise a pure WebSocket/polling process, with no other inbound HTTP surface. Uses Node's built-in `http` module rather than adding Express/Fastify as a dependency, for the same reasoning `processing/`'s equivalent status server uses Python's built-in `http.server`: one static route doesn't warrant a framework.

Serves `GET /health` with the connection/poll state above, `pendingExclusions.ts`'s `pendingExclusionCount()` (a runaway count would indicate the moderation-label pipeline isn't keeping up), and a `config` block of public/safe values (`BLUESKY_SAMPLE_RATE`, reconnect bounds, poll/timeout intervals, `DISABLE_LABEL_FILTER`). Never exposes `DATABASE_URL` or `HEARTBEAT_URL_INGESTION` — the latter isn't a credential in the traditional sense, but it's an unguessable bearer-token-style URL; exposing it would let anyone spoof this service's own dead-man's-switch ping. See CLAUDE.md's Service resilience section — this is a fast first-look, not a log replacement.

### `computeStatus`: one top-level verdict, not just raw state

The raw per-connection/per-instance state above is precise but not skimmable, so `buildStatus`'s response leads with a single `status: "ok" | "degraded"` field, the same shape `processing/`'s and `api/`'s own `/health` endpoints use. `computeStatus(bluesky, blueskyLabels, mastodon)` is a pure function of the three connection-state shapes (no I/O, directly unit-testable with fake state): degraded if the Bluesky firehose is disconnected, if the labels stream is disconnected and not intentionally `disabled` (an off-by-choice subsystem isn't degraded), or if the fraction of *currently-polled* Mastodon instances whose most recent poll attempt errored (its `lastErrorAt` is more recent than its `lastSuccessAt`, or it has never once succeeded) reaches `MASTODON_DEGRADED_ERROR_RATIO` (default `1.0` — every polled instance). An instance that failed once and has since recovered doesn't count; one that simply hasn't polled yet isn't counted either way. The all-or-nothing default is deliberate: a single public instance 5xx'ing or going down for maintenance is routine churn, visible in the per-instance `mastodon` map for anyone who looks, but not a page-worthy "degraded" — only a systemic failure (the poll loop wedged, a host network problem, a bad `MASTODON_INSTANCES`) takes them all out at once. Set the ratio to `0.5` for "majority".

### `GET /health/strict` — the same body, a `503` verdict

`GET /health` always returns HTTP `200` (it's Railway's deploy-time `healthcheckPath` for this service). The sibling `GET /health/strict` serves the identical body but with HTTP `503` when `status` is `"degraded"` (`strictStatusCode(status.status)`) — this is what the production Better Stack monitor watches, so a degraded-but-running ingestion process pages without the monitor parsing the body. **Monitoring-only — never set `/health/strict` as a `healthcheckPath`.** Mirrors `processing/`'s `status_server.strict_status_code`; there is no cycle-staleness component here because `ingestion/` is event-driven, not cyclic — its silent-stall case ("connected but zero inserts") stays covered by the heartbeat below.

### The heartbeat's paging condition

`heartbeat.ts`'s `checkAndPing` fires if *either* Bluesky or Mastodon has inserted since the last check — a fully-dead single source stays invisible to the actual page/alert. Making that condition stricter (e.g. requiring both sources active) is a separate, bigger decision than making status visible, and risks new false pages under a legitimately quiet traffic window. The per-source state on `/health` and the `/health/strict` verdict close the *visibility* gap — a degraded connection state reaches an external monitor (production), not just a human who happens to look — without touching what the heartbeat itself pages on. The Mastodon side of `computeStatus` only flips to `"degraded"` on a systemic failure (see `MASTODON_DEGRADED_ERROR_RATIO` above), not routine single-instance churn, so the strict monitor pages on something real; the monitor's own ~6-minute debounce (2 consecutive failed checks) is a second layer on top of that.

## How this evolves

This page describes `ingestion/`'s resilience/status-endpoint structure as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
