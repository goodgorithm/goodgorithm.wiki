# Web internals

A deeper, implementation-level companion for `web/`, mirroring [Pipeline Internals](Pipeline-Internals) (`processing/`) and [API Internals](API-Internals) (`api/`) — the actual structure of the codebase and the reasoning behind it, for anyone about to modify it. This page covers the app shell, the `lib/` and `api/` layers, and the root; the `components/` tree has its own page, [Web Components](Web-Components). Feature-level policy reasoning stays in `CLAUDE.md` and on the [Content Policy](Content-Policy) page; these pages only cover how the code itself is put together.

- [Native app (Capacitor)](#native-app-capacitor)
- [`lib/`](#lib)
- [`api/`](#api)
- [Root](#root)
- [Web Components](Web-Components) — the `components/` tree (feed core, attachments & media, chrome/nav/branding)

## Native app (Capacitor)

`web/` isn't only a PWA — `package.json` pulls in `@capacitor/core`/`ios`/`android`/`status-bar`, and the same codebase ships as a Capacitor-wrapped native iOS/Android app. Two places branch on `Capacitor.isNativePlatform()`:

- **`App.tsx`** skips rendering `UpdatePrompt` entirely on native. `UpdatePrompt`'s whole reason to exist — a live service-worker swap needing a reload — doesn't apply to a native WebView (app updates go through store review instead), and not rendering it is what keeps `useRegisterSW` (inside `UpdatePrompt`) from ever registering a service worker on native in the first place.
- **`lib/useNativeStatusBar.ts`** keeps the native status bar's icon/text color in sync with `theme.css`'s light/dark tokens (themselves driven purely by `prefers-color-scheme` — no manual toggle exists anywhere in this app). A no-op entirely on web. `overlaysWebView` defaults to `true` (the modern edge-to-edge pattern on both platforms, and the only mode `setBackgroundColor` even claims to support), so it's `App.module.css`'s safe-area-inset padding — not a status bar background color — that actually keeps content from drawing under the status bar. Worth knowing if you're reading the `@capacitor/status-bar` API cold: `Style.Dark` means "light text/icons, for a dark background" and `Style.Light` means the reverse — confusingly named by the plugin itself, not a mistake in this code.

## `lib/`

### `feedCursor.ts` — anti-repeat cursor persistence

`localStorage`-backed under a single fixed key (`goodgorithm:feedCursor:all` — there's no category-filtering UI to key per-category against, see CLAUDE.md's Category filtering section), with an `EXPIRY_MS` window (3h) — real inflow is a few thousand posts/hour, so a resumed cursor goes stale fast, and past this window fresh top-of-feed content beats tunneling the user back into old content. Every read/write is wrapped in a try/catch that fails soft (private-mode/quota `localStorage` failures just mean resuming is best-effort, never a crash). This is purely a "don't lose your place" convenience with no re-engagement mechanic attached (consistent with CLAUDE.md's third constraint, no attention-optimization).

The same blob also carries a bounded `seenIds` list (the last `MAX_SEEN_IDS`, 250) — the post ids the session has shown so far. `saveCursor` writes it alongside the cursor in one `setItem` (a `null` cursor / end-of-feed removes both, and the two fields can't clobber each other); `loadSeenIds` reads it back under the same expiry and fail-soft rules, returning `[]` for an absent, expired, malformed, or cursor-only blob. `useFeed` seeds it into `Feed.tsx`'s dedup `Set` on resume: `api/`'s `rank_score`-keyset pagination can hand back an already-shown post once the background re-ranking shifts scores between the page fetches of one session, and `Feed.tsx`'s in-memory `Set` is empty on a fresh load, so without the seed a reload/resume within the window re-renders it. A re-served row that still slips past the `Set` is dropped in `Feed.tsx` and never reaches the screen — the feed never dedupes server-side.

### `linkify.tsx` / `markdown.tsx` — hand-rolled text rendering, deliberately not libraries

Both build React nodes directly from regex matches rather than ever touching `dangerouslySetInnerHTML`, so neither adds any XSS surface over plain text. `markdown.tsx`'s `Markdown` component is a hand-rolled subset renderer, not a general CommonMark parser — covers exactly what this project's static content pages use (`#`/`##` headings, paragraphs, `- ` lists, ` ``` ` code fences verbatim, inline `` `code` ``/`**bold**`/`*italic*`/`[text](url)`) — not worth a markdown dependency for a handful of static pages, consistent with `web/`'s general dependency-light bias (no router either, see `useLocation.ts` below). Both share the same tokenizer shape: a single regex with alternation groups, walked with `.exec()` in a loop, backtick/code matched first so `` `[not a link]` `` can never fall through to the link alternative.

`linkify.tsx`'s `hashtagUrl` branches by platform: Bluesky hashtags link to `bsky.app/search`; Mastodon hashtags link to `{instance origin}/tags/{tag}`, with the instance derived from the post's own permalink — no other per-post instance field is exposed to `web/`, and every Mastodon instance serves the same public `/tags/` path. `TRAILING_PUNCTUATION` strips sentence-ending punctuation a URL commonly sits next to but was never part of (`"...https://example.com."` shouldn't swallow the period into the link).

### `scoreScale.ts` — turning raw scores into bar fractions

Three scaling strategies for three different kinds of number (`ScoreDetails.tsx` renders Quality/Recency/Rank, not the sentiment/topicality/base layout this once was — see [Web Components](Web-Components#postcardtsx--scoredetailstsx)):

- **`qualityFraction`** — quality has a real absolute floor (`QUALITY_THRESHOLD = 0.39`, mirroring `processing/`'s `quality_exclude.py` `QUALITY_EXCLUDE_THRESHOLD` — only posts scoring at or above it are ever ranking-eligible, so it's the true floor of what reaches `/feed`). Scaling to `[QUALITY_THRESHOLD, 1]` instead of the theoretical `[0, 1]` is what makes the bar actually use its visual range, rather than every post reading as "nearly full" against a range whose bottom half never appears in practice. Returns `0` for a `null` quality (the quality-model-outage case `FeedPostScores.quality` can carry). **This constant is hand-synced, not fetched** — `processing/`'s copy is env-configurable, so this can silently drift if that's ever changed there without updating this too. A known, accepted limitation (same category as `Attachment`/`QuoteContent` being hand-synced across the `api/`↔`web/` boundary), not something with a clean fix short of exposing it through a real API surface.
- **`deriveRecency`** — `recency_decay` isn't persisted as its own column; `base = quality × recency_decay(created_at, now-at-scoring-time)`, so it's recovered client-side as `base / quality`, clamped to `[0, 1]`. Deliberately *derived* from the persisted `base`/`quality` pair, not recomputed fresh from `created_at` and the current time — that would give a different (more-decayed) number than the one that actually produced this post's `base`/`rank`, since "now" has moved on since the post was scored. Returns `0` when `quality` is `null` or `<= 0` (avoids a divide-by-zero).
- **`percentileRank`/`relativeFractions`** — `rank_score` has no fixed ceiling or floor (MMR's diversity term can push it negative), so there's no absolute scale to bar it against — the one field still scaled this way. Percentile rank within a fixed comparison set instead — deliberately not min-max, so one outlier can't compress everyone else's bar toward empty. The comparison set is scoped to one fetched page (20 posts, `api/`'s default `limit`), not recalculated as more pages load — an ever-growing comparison set would mean already-rendered cards' bars silently shift length as the user scrolls further, with no action of their own. The cost: "vs. this batch" is a snapshot, not a durable fact about the post the way the quality/recency bars are. `RelativeFractions` is just `{ rank: number }` today — quality and recency don't need a batch-relative treatment since they're already naturally bounded.

### `useLocation.ts` — hand-rolled routing, by design

`web/` has no routing library (one extra static page doesn't justify pulling one in). `useLocation` covers exactly what's needed: track `window.location.pathname`, push on navigate, stay in sync with browser back/forward via `popstate`.

### `useNativeStatusBar.ts`

See Native app (Capacitor) above.

### `relativeTime.ts`

Thin wrapper around `Intl.RelativeTimeFormat`, walking a largest-unit-first table (year → month → day → hour → minute) and picking the first unit the elapsed time clears.

## `api/`

### `client.ts`

A thin `fetch` wrapper. `BASE_URL` comes from `VITE_API_BASE_URL`, baked in at build time (this is a static site — see CLAUDE.md's Architecture section) — throws immediately at import time if unset, rather than failing confusingly on the first request.

### `types.ts`

`api/`'s generated file (`types.generated.ts`) is the actual `api/`↔`web/` contract (see CLAUDE.md's Versioning & migration section for the sync mechanism); this file just re-exports it wholesale. `Category`/`CATEGORIES` still flow through from the generated file since `FeedPost.category` is a real response field, even though nothing in `web/` filters on it today.

### `feedBootstrap.ts`

`index.html`'s inline `<script>` starts the default `/v1/feed` request before this bundle downloads and parks the promise on `window.__feedBootstrap`. `consumeFeedBootstrap(cursor)` hands that promise back to `useFeed`'s first-page `queryFn` — **once**, and only when it actually matches: no resume cursor. Every other call — a persisted cursor, a later page, no inline script at all — gets `null` and the caller does a normal `fetchFeed`. Consuming deletes `window.__feedBootstrap` so a later refetch can't reuse a stale response, and if the pre-started fetch rejected, React Query's retry re-invokes `queryFn`, gets `null` this time, and does a real request.

### `useFeed.ts`

Wraps React Query's `useInfiniteQuery`. The first page's `queryFn` tries `consumeFeedBootstrap` (see above) before `fetchFeed`, so a cold load adopts the request the inline script already started instead of firing its own. Reset state is a single `generation` counter — there's no category dimension to key it by. `initialCursor` is recomputed (via `useMemo`) whenever the reset generation changes, deliberately *not* frozen at mount — so a "Back to top" reset actually starts clean instead of reusing the cursor loaded on first mount.

After every page load, `useFeed` persists (via `feedCursor.ts`) both the newest `next_cursor` and the deduped ids of all loaded pages — merged with `carriedSeenIds`, the ids `loadSeenIds` returned at generation 0, so a resumed session's stored set spans its own pages *and* what the prior session had shown. `carriedSeenIds` is `[]` at generation > 0, so a "Back to top" reset starts its stored set from scratch. `useFeed` returns `carriedSeenIds` for `Feed.tsx` to seed its dedup `Set` with.

## Root

### `App.tsx`

Owns the `QueryClient` singleton, table-driven static-page routing (`CONTENT_PAGES` — adding a page means adding a `content/*.md` file and one array entry, nothing else in this file changes), and renders `UpdatePrompt`/`ScrollToTopButton` at the app level since both are page-wide utilities, not feed-specific.

### `main.tsx`

The React root plus global CSS/font imports — nothing beyond that. `createRoot(...).render()` (client render, not `hydrateRoot`) — it replaces `#root`'s children on its first commit, which is what lets `index.html` ship a static shell inside `#root` with no cleanup code.

### `index.html` — static first-paint shell

`index.html` is authored by hand (there's no SSR, same reason the OG/Twitter meta tags live in raw HTML — link-preview scrapers don't run JS). Beyond the head metadata it carries things a plain Vite `index.html` wouldn't:

- an inline critical `<style>` — the "Signal" palette tokens (copied verbatim from `theme.css`) plus the `.gg-shell-*` / `.gg-skel-*` rules for the shell below.
- a static shell inside `#root`: a placeholder wordmark (inline SVG copy of `Logo.tsx`'s path data) + tagline + a skeleton feed (`.gg-skel-*`, the hand-kept twin of `FeedSkeleton.module.css`). `aria-hidden`, with a single visually-hidden `role="status"` "Loading feed…" alongside for screen-reader parity.
- `<link rel="preconnect">` / `<link rel="dns-prefetch">` to the `api/` origin, and an inline `<script>` that starts the default `/v1/feed` fetch immediately (see `feedBootstrap.ts` for the handoff). `__API_BASE__` in both is substituted by `vite.config.ts`'s `prepaintOptimizations` plugin. The script only pre-fetches when there's no fresh resume cursor; its `limit=20` / cursor-key literals are hand-synced with `client.ts` / `feedCursor.ts`. It runs on the Capacitor build too — harmless, and it pre-warms the same request.

The shell paints a card-shaped block at roughly TTFB instead of after the JS bundle downloads; the inline fetch means the feed round-trip overlaps JS download/parse instead of following React's mount. React discards the shell on mount. Kept in sync by hand: the inline `<style>` tokens ↔ `theme.css`, the `.gg-skel-*` rules ↔ `FeedSkeleton.module.css`, the inline mark ↔ `Logo.tsx`, the bootstrap literals ↔ `client.ts`/`feedCursor.ts`.

### `theme.css` / `index.css`

The "Signal" palette (see CLAUDE.md's Visual identity section) as CSS custom properties, light values on `:root`, dark values under `prefers-color-scheme: dark` — no manual toggle exists anywhere in this app.

### `vite.config.ts`

`prepaintOptimizations()` is a small inline plugin (no dependency) with one `transformIndexHtml` hook (`order: "post"`). Always: substitutes `__API_BASE__` → `VITE_API_BASE_URL` (captured mode-aware in `configResolved`, so it works for `--mode staging`, CI, and Playwright's injected env alike). Build only (`ctx.bundle` present): `<link rel="modulepreload">` the entry chunk, `<link rel="preload" as="font">` the Latin Manrope woff2 (both hashed names, read from the bundle), and rewrite the app stylesheet `<link>` to `media="print" onload="this.media='all'"` plus a `<noscript>` twin so it doesn't render-block first paint — the shell's inline `<style>` already covers what paints before the JS-driven React tree.

`VitePWA`'s `registerType: "autoUpdate"` drives [`UpdatePrompt.tsx`](Web-Components#updateprompttsx)'s behavior. `navigateFallbackDenylist` excludes `/robots.txt`/`/sitemap.xml` from Workbox's `NavigationRoute` — without it, a direct visit to either would silently serve the cached SPA shell instead of the real file, to any visitor who already has the service worker installed. Deliberately **no `runtimeCaching` entry** for the `api/` origin: the default `generateSW` strategy only precaches build output and never intercepts cross-origin fetches unless a rule is added for them, so the correct move is *not adding one* — a live-ranked feed silently serving cached/stale posts while offline would misrepresent itself, cutting against this project's transparency stance. [`FeedStatus.tsx`](Web-Components#feedstatustsx)'s `FeedError` is what a user sees offline instead. Don't "helpfully" add caching here without re-litigating that decision first.

## How this evolves

This page describes `web/` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
