# Web internals

A deeper, implementation-level companion for `web/`, mirroring [Pipeline Internals](Pipeline-Internals) (`processing/`) and [API Internals](API-Internals) (`api/`) — the actual structure of the codebase and the reasoning behind it, for anyone about to modify it. Feature-level policy reasoning stays in `CLAUDE.md` and on the [Content Policy](Content-Policy) page; this page only covers how the code itself is put together.

## Native app (Capacitor)

`web/` isn't only a PWA — `package.json` pulls in `@capacitor/core`/`ios`/`android`/`status-bar`, and the same codebase ships as a Capacitor-wrapped native iOS/Android app. Two places branch on `Capacitor.isNativePlatform()`:

- **`App.tsx`** skips rendering `UpdatePrompt` entirely on native. `UpdatePrompt`'s whole reason to exist — a live service-worker swap needing a reload — doesn't apply to a native WebView (app updates go through store review instead), and not rendering it is what keeps `useRegisterSW` (inside `UpdatePrompt`) from ever registering a service worker on native in the first place.
- **`lib/useNativeStatusBar.ts`** keeps the native status bar's icon/text color in sync with `theme.css`'s light/dark tokens (themselves driven purely by `prefers-color-scheme` — no manual toggle exists anywhere in this app). A no-op entirely on web. `overlaysWebView` defaults to `true` (the modern edge-to-edge pattern on both platforms, and the only mode `setBackgroundColor` even claims to support), so it's `App.module.css`'s safe-area-inset padding — not a status bar background color — that actually keeps content from drawing under the status bar. Worth knowing if you're reading the `@capacitor/status-bar` API cold: `Style.Dark` means "light text/icons, for a dark background" and `Style.Light` means the reverse — confusingly named by the plugin itself, not a mistake in this code.

## `lib/`

### `feedCursor.ts` — anti-repeat cursor persistence

`localStorage`-backed, keyed per-category (`goodgorithm:feedCursor:{category}`), with an `EXPIRY_MS` window (3h) — real inflow is a few thousand posts/hour, so a resumed cursor goes stale fast, and past this window fresh top-of-feed content beats tunneling the user back into old content. Every read/write is wrapped in a try/catch that fails soft (private-mode/quota `localStorage` failures just mean resuming is best-effort, never a crash). This is purely a "don't lose your place" convenience with no re-engagement mechanic attached — checked against CLAUDE.md's third constraint (no attention-optimization) when it was built.

### `linkify.tsx` / `markdown.tsx` — hand-rolled text rendering, deliberately not libraries

Both build React nodes directly from regex matches rather than ever touching `dangerouslySetInnerHTML`, so neither adds any XSS surface over plain text. `markdown.tsx`'s `Markdown` component is a hand-rolled subset renderer, not a general CommonMark parser — covers exactly what this project's static content pages use (`#`/`##` headings, paragraphs, `- ` lists, ` ``` ` code fences verbatim, inline `` `code` ``/`**bold**`/`*italic*`/`[text](url)`) — not worth a markdown dependency for a handful of static pages, consistent with `web/`'s general dependency-light bias (no router either, see `useLocation.ts` below). Both share the same tokenizer shape: a single regex with alternation groups, walked with `.exec()` in a loop, backtick/code matched first so `` `[not a link]` `` can never fall through to the link alternative.

`linkify.tsx`'s `hashtagUrl` branches by platform: Bluesky hashtags link to `bsky.app/search`; Mastodon hashtags link to `{instance origin}/tags/{tag}`, with the instance derived from the post's own permalink — no other per-post instance field is exposed to `web/`, and every Mastodon instance serves the same public `/tags/` path. `TRAILING_PUNCTUATION` strips sentence-ending punctuation a URL commonly sits next to but was never part of (`"...https://example.com."` shouldn't swallow the period into the link).

### `scoreScale.ts` — turning raw scores into bar fractions

Two different scaling strategies for two different kinds of number:

- **`sentimentFraction`** — sentiment has a real absolute floor (`POSITIVITY_THRESHOLD = 0.3`, mirroring `processing/`'s `ranking.py` `RANKING_POSITIVITY_THRESHOLD` — only posts scoring at or above it are ever ranking-eligible, so it's the true floor of what reaches `/feed`). Scaling to `[POSITIVITY_THRESHOLD, 1]` instead of the theoretical `[-1, 1]` is what makes the bar actually use its visual range, rather than every post reading as "nearly full" against a range whose bottom half never appears in practice. **This constant is hand-synced, not fetched** — `processing/`'s copy is env-configurable, so this can silently drift if that's ever changed there without updating this too. A known, accepted limitation (same category as `Attachment`/`QuoteContent` being hand-synced across the `api/`↔`web/` boundary), not something with a clean fix short of exposing it through a real API surface.
- **`percentileRank`/`relativeFractions`** — topicality/base/rank have no fixed ceiling (topicality is an unbounded TF-IDF weight; base/rank compound from it), so there's no absolute scale to bar them against. Percentile rank within a fixed comparison set instead — deliberately not min-max, so one outlier can't compress everyone else's bar toward empty. The comparison set is scoped to one fetched page (20 posts, `api/`'s default `limit`), not recalculated as more pages load — an ever-growing comparison set would mean already-rendered cards' bars silently shift length as the user scrolls further, with no action of their own. The cost: "vs. this batch" is a snapshot, not a durable fact about the post the way the sentiment bar is.

### `useCategoryParam.ts` / `useLocation.ts` — hand-rolled routing, by design

`web/` has no routing library (one extra static page doesn't justify pulling one in). `useLocation` covers exactly what's needed: track `window.location.pathname`, push on navigate, stay in sync with browser back/forward via `popstate`. `useCategoryParam` mirrors that same `pushState`/`popstate` shape for the `?category=` query param specifically, kept as a separate hook since the category param only ever applies to the feed route, not the content pages.

`DEFAULT_CATEGORY` (`arts_culture`) is also what an absent or unrecognized/stale `?category=` value falls back to — including the old `"all"`/Full-feed URL value from before every category had enough volume to stand alone (see CLAUDE.md's Category filtering section for that history, and why `arts_culture` specifically replaced the original `kindness_community` default, which doesn't exist in the trained-classifier taxonomy). A dedicated mount-only effect makes that fallback explicit in the address bar (`replaceState`, not `pushState` — mutates the current history entry rather than adding a new one, so there's no bare-or-garbage entry left for back/forward to return to) rather than leaving an absent `?category=` resolving silently underneath a URL that doesn't reflect what's actually showing.

### `useNativeStatusBar.ts`

See Native app (Capacitor) above.

### `relativeTime.ts`

Thin wrapper around `Intl.RelativeTimeFormat`, walking a largest-unit-first table (year → month → day → hour → minute) and picking the first unit the elapsed time clears.

## `api/`

### `client.ts`

A thin `fetch` wrapper. `BASE_URL` comes from `VITE_API_BASE_URL`, baked in at build time (this is a static site — see CLAUDE.md's Architecture section) — throws immediately at import time if unset, rather than failing confusingly on the first request.

### `types.ts`

`api/`'s generated file (`types.generated.ts`) is the actual `api/`↔`web/` contract (see CLAUDE.md's Versioning & migration section for the sync mechanism); this file re-exports it wholesale and layers `CATEGORY_LABELS` (display names) on top — genuinely web-only presentation data, not part of that contract, so it doesn't belong in the generated file.

### `feedBootstrap.ts`

`index.html`'s inline `<script>` starts the default `/v1/feed` request before this bundle downloads and parks the promise on `window.__feedBootstrap`. `consumeFeedBootstrap(category, cursor)` hands that promise back to `useFeed`'s first-page `queryFn` — **once**, and only when it actually matches: the default category (`arts_culture`, hardcoded here and in the inline script, kept equal to `useCategoryParam.ts`'s `DEFAULT_CATEGORY`) with no resume cursor. Every other call — a different category, a persisted cursor, a later page, no inline script at all — gets `null` and the caller does a normal `fetchFeed`. Consuming deletes `window.__feedBootstrap` so a later refetch can't reuse a stale response, and if the pre-started fetch rejected, React Query's retry re-invokes `queryFn`, gets `null` this time, and does a real request.

### `useFeed.ts`

Wraps React Query's `useInfiniteQuery`. The first page's `queryFn` tries `consumeFeedBootstrap` (see above) before `fetchFeed`, so a cold load adopts the request the inline script already started instead of firing its own. Reset state (`resetGenerations`) is keyed per-category, not a single shared counter — resetting "Kindness & Community" back to the top shouldn't also force "Technology" back to the top the next time you switch to it; each category's reset state is independent. `initialCursor` is recomputed (via `useMemo`) whenever the category or that category's reset generation changes, deliberately *not* frozen at mount — so switching category actually resumes *that* category's saved cursor (via `feedCursor.ts`) instead of reusing whatever cursor happened to be loaded when the hook first mounted.

## `components/` — feed core

### `Feed.tsx`

Infinite scroll via `IntersectionObserver` on a sentinel `div`, firing `fetchNextPage` when it enters view.

Posts are deduped by `id` client-side, keeping the first (earlier-page) occurrence — `api/`'s `rank_score`-keyset pagination isn't fully airtight against the live background re-ranking that runs concurrently with pagination: a post can shift to a lower `rank_score` between page fetches and satisfy the cursor comparison again. This doesn't fix the server occasionally serving the same post twice, just stops it from ever rendering twice in one continuous scroll — the fuller fix (pinning a consistent ranking snapshot for the duration of a scroll session) is tracked separately, not attempted here.

`relativeFractions` (see `scoreScale.ts` above) is computed per-page and merged into one map, not recomputed over the whole growing post list — the same "already-rendered bars must never shift" reasoning as `scoreScale.ts` itself.

### `FeedStatus.tsx`

Loading/empty/error presentational states. `FeedError` deliberately never shows stale/cached posts — a live-ranked feed silently serving old data offline would misrepresent itself, which is why `vite.config.ts` has no `runtimeCaching` rule for the `api/` origin (see below); this component is what a user actually sees offline instead of a stale feed.

`FeedLoading` (the plain `role="status"` "Loading feed…" line) is used only for the bottom-of-list next-page fetch. The feed's *initial* load renders `FeedSkeleton` instead.

### `FeedSkeleton.tsx`

Placeholder cards shown while the feed's first page is pending, in place of `FeedLoading`, so a large contentful element is on screen early (Core Web Vitals LCP). `aria-hidden`; kept dimensionally close to `PostCard.module.css`'s `.card` so swapping in real posts costs little layout shift. It has a pre-hydration twin — the static shell in `index.html` (see Root below) — authored by hand because there's no SSR; the `.gg-skel-*` rules in that file's inline `<style>` and `FeedSkeleton.module.css` are kept visually in sync by hand.

### `PostCard.tsx`

Composition root for a single post — header (source badge, author, relative time), text, entities, attachments, footer (permalink, report link, score details). `reportUrl` deep-links to the moderation-report GitHub issue template, pre-filled with the post's permalink under the template's own "Post or account" heading — GitHub's standard query-param pre-fill for `.md`-style issue templates, no backend involved. The reporter fills in "What's wrong" themselves; a moderator reviews and acts by hand (see the [Content Policy](Content-Policy) page).

### `ScoreDetails.tsx`

Shows raw numbers, not a natural-language explainer — the project's transparency stance is "publish the code/model and hand back the real numbers," not "generate a plausible-sounding reason" (see the [Algorithm](Algorithm) wiki page, linked directly from this component). Every number gets its own bar, anchored to a visual scale — a lone number never communicated magnitude on its own. Sentiment uses the fixed `scoreScale.ts` threshold-based fraction; topicality/base/rank use the per-page percentile fractions — see `scoreScale.ts` above for why they're scaled differently.

### `CollapsiblePostText.tsx`

`COLLAPSE_THRESHOLD_CHARS` (400) is a rough heuristic for "likely overflows the collapsed line-clamp," not an exact measurement (depends on line width/wrapping) — keeps the common case (short posts) clean without measuring actual rendered height.

### `EntityTags.tsx` / `SourceBadge.tsx` / `RelativeTime.tsx`

Small, purely presentational — a tag list, a source label lookup, and a `formatRelativeTime` wrapper with a full-timestamp `title` tooltip. Nothing beyond what's on the tin.

## `components/` — attachments & media

### `PostAttachments.tsx`

Dispatches `post.attachments` by `kind` into the matching renderer. `VideoPlayer` (and transitively `hls.js`) is `React.lazy`-loaded — most posts carry no video, and even video-bearing ones on Safari don't need `hls.js` at all (see `VideoPlayer.tsx` below) — this cut the main JS bundle roughly in half (see CLAUDE.md's Performance & staging cost section for the exact before/after numbers).

A `priority` boolean threads through from `Feed.tsx` (`index === 0` — the top card) via `PostCard` to here, and on to `ImageGrid` / `LinkCard`. Its job is a Core Web Vitals LCP one: the top card's image is almost always the LCP element, so it should load eagerly at high priority rather than be lazy-deferred. `PostAttachments` makes sure only **one** `<img>` per card is ever boosted — it forwards `priority` to `ImageGrid`, but to `LinkCard` only when the post has no image grid ahead of it.

### `ImageGrid.tsx`

Caps display at 4 images (`shown = images.slice(0, 4)`), with a count-based CSS class (`count1`–`count4`) driving the grid layout per image count. With `priority` set, `shown[0]` renders `loading="eager" fetchpriority="high"` (the LCP image); every other image is `loading="lazy"`. The `style={{ aspectRatio }}` box reservation is unrelated (CLS, not LCP) — keep it whatever `priority` is.

### `LinkCard.tsx`

Straightforward link-card rendering — all the thumbnail-fallback logic (source thumbnail vs. `processing/`'s generated one) already happened on `api/`'s side (see [API Internals](API-Internals#attachmentsts)); this component just renders whatever `thumbnailUrl` it's given.

### `VideoPlayer.tsx`

Mastodon's `playlistUrl` is already a plain MP4 — native `<video src>` plays it directly everywhere. Bluesky's is an HLS `.m3u8` playlist: Safari plays that natively too (`canPlayType`), but every other engine needs `hls.js` to parse the manifest via Media Source Extensions — `useHlsSource` picks between "just set `video.src`" and "construct an `Hls` instance" based on that check. GIF-style video (`isGif`, Bluesky `presentation: "gif"` / Mastodon `gifv`) autoplays muted/looping with a small dedicated pause toggle instead of the native `controls` attribute — a visible scrubber would read as a real video player, not a gif — satisfying WCAG 2.2.2's requirement that a looping autoplay video have a way to be paused. The toggle's `playing` state is synced to real `play`/`pause` events, not just the click that caused them, in case autoplay itself gets blocked by browser policy.

### `QuoteLink.tsx`

Three-state rendering matching `api/`'s `QuoteContent` shape exactly: `null` (Mastodon posts, or any row scored before quote resolution shipped — falls back to a plain "Quotes a post ↗" link), `unavailable` (deleted/blocked/detached or filtered — deliberately *not* a link either way, consistent with the content filter's precision-over-recall stance), or `available` (a real mini-card with author/text).

### `SensitiveMedia.tsx`

The shared blur-behind-a-real-button wrapper used by `ImageGrid`, `LinkCard`, and `VideoPlayer` — a sensitive-flagged post's link-card thumbnail or video can be exactly as graphic as an attached image, so all three need the same treatment, not just inline images.

## `components/` — chrome, navigation, branding

### `CategorySelector.tsx`

`DISPLAY_ORDER` is a local, alphabetized-by-label copy of `CATEGORIES` for this component's grid only — the canonical array (`api/src/types.ts`) keeps its research-driven declared order untouched everywhere else it's used (AJV validation, `processing/`'s taxonomy lookup).

### `ScrollToTopButton.tsx`

Pure viewport scroll (`window.scrollTo`), nothing else — deliberately distinct from `Feed.tsx`'s own "Back to top" button, which resets the anti-repeat cursor and refetches the top of the ranked feed. `SHOW_AFTER_PX` (600) is roughly "a couple of post cards down," so the button doesn't clutter a barely-scrolled page.

### `ContentPage.tsx`

Generic wrapper for static content pages — takes markdown source directly rather than importing a specific content file, so it stays reusable instead of getting copy-pasted per page. Currently only the in-app FAQ uses it (Mission/Algorithm/Content Policy moved to the GitHub Wiki — see CLAUDE.md's Docs section).

### `UpdatePrompt.tsx`

`vite.config.ts`'s `registerType: "autoUpdate"` means a new service worker self-activates and claims already-open tabs on its own (`skipWaiting` + `clientsClaim`) — `useRegisterSW`'s `onNeedRefresh` callback never fires in this mode, only `onNeedReload` does, and only once the new service worker has already taken over. Left alone, that path defaults to an immediate, unprompted `window.location.reload()`; this component intercepts that default with a dismissable banner instead. `updateServiceWorker()` itself is a no-op here (the new worker already took control before this callback fires) — a plain `window.location.reload()` is what actually picks up the new JS bundle. See Native app (Capacitor) above for why this isn't rendered on native at all.

### `ErrorBoundary.tsx`

React has no hook-based equivalent to a class-component error boundary — it's the only way to catch a render/lifecycle error in the tree below it. Without this, any uncaught exception (a malformed post shape, a null-ref in a rarely-hit branch) would unmount the *entire* React tree with no recovery path and no diagnostic trail. Wraps just the feed/content-page area, not the whole `<main>`, so the header/nav survive a crash below it and stay usable. `App.tsx` remounts it on every navigation (`key={path}`) so a crash on one page doesn't stay stuck forever — navigating away and back is a lighter recovery path than a full reload.

### `Logo.tsx` / `Wordmark.tsx` / `GitHubIcon.tsx`

Hand-rolled inline SVGs, no icon library — see CLAUDE.md's Visual identity section for the mark's exact path data and the design rationale behind it. `GitHubIcon` is the standard Primer Octicons GitHub mark (MIT-licensed).

## Root

### `App.tsx`

Owns the `QueryClient` singleton, table-driven static-page routing (`CONTENT_PAGES` — adding a page means adding a `content/*.md` file and one array entry, nothing else in this file changes), and renders `UpdatePrompt`/`ScrollToTopButton` at the app level since both are page-wide utilities, not feed-specific.

### `main.tsx`

The React root plus global CSS/font imports — nothing beyond that. `createRoot(...).render()` (client render, not `hydrateRoot`) — it replaces `#root`'s children on its first commit, which is what lets `index.html` ship a static shell inside `#root` with no cleanup code.

### `index.html` — static first-paint shell

`index.html` is authored by hand (there's no SSR, same reason the OG/Twitter meta tags live in raw HTML — link-preview scrapers don't run JS). Beyond the head metadata it carries things a plain Vite `index.html` wouldn't:

- an inline critical `<style>` — the "Signal" palette tokens (copied verbatim from `theme.css`) plus the `.gg-shell-*` / `.gg-skel-*` rules for the shell below.
- a static shell inside `#root`: a placeholder wordmark (inline SVG copy of `Logo.tsx`'s path data) + tagline + a skeleton feed (`.gg-skel-*`, the hand-kept twin of `FeedSkeleton.module.css`). `aria-hidden`, with a single visually-hidden `role="status"` "Loading feed…" alongside for screen-reader parity.
- `<link rel="preconnect">` / `<link rel="dns-prefetch">` to the `api/` origin, and an inline `<script>` that starts the default `/v1/feed` fetch immediately (see `feedBootstrap.ts` for the handoff). `__API_BASE__` in both is substituted by `vite.config.ts`'s `prepaintOptimizations` plugin. The script only pre-fetches when the URL has no `?category=` and no fresh resume cursor; its `arts_culture` / `limit=20` / cursor-key literals are hand-synced with `useCategoryParam.ts` / `client.ts` / `feedCursor.ts`. It runs on the Capacitor build too — harmless, and it pre-warms the same request.

The shell paints a card-shaped block at roughly TTFB instead of after the JS bundle downloads; the inline fetch means the feed round-trip overlaps JS download/parse instead of following React's mount. React discards the shell on mount. Kept in sync by hand: the inline `<style>` tokens ↔ `theme.css`, the `.gg-skel-*` rules ↔ `FeedSkeleton.module.css`, the inline mark ↔ `Logo.tsx`, the bootstrap literals ↔ `useCategoryParam.ts`/`client.ts`/`feedCursor.ts`.

### `theme.css` / `index.css`

The "Signal" palette (see CLAUDE.md's Visual identity section) as CSS custom properties, light values on `:root`, dark values under `prefers-color-scheme: dark` — no manual toggle exists anywhere in this app.

### `vite.config.ts`

`prepaintOptimizations()` is a small inline plugin (no dependency) with one `transformIndexHtml` hook (`order: "post"`). Always: substitutes `__API_BASE__` → `VITE_API_BASE_URL` (captured mode-aware in `configResolved`, so it works for `--mode staging`, CI, and Playwright's injected env alike). Build only (`ctx.bundle` present): `<link rel="modulepreload">` the entry chunk, `<link rel="preload" as="font">` the Latin Manrope woff2 (both hashed names, read from the bundle), and rewrite the app stylesheet `<link>` to `media="print" onload="this.media='all'"` plus a `<noscript>` twin so it doesn't render-block first paint — the shell's inline `<style>` already covers what paints before the JS-driven React tree.

`VitePWA`'s `registerType: "autoUpdate"` drives `UpdatePrompt.tsx`'s behavior above. `navigateFallbackDenylist` excludes `/robots.txt`/`/sitemap.xml` from Workbox's `NavigationRoute` — without it, a direct visit to either would silently serve the cached SPA shell instead of the real file, to any visitor who already has the service worker installed. Deliberately **no `runtimeCaching` entry** for the `api/` origin: the default `generateSW` strategy only precaches build output and never intercepts cross-origin fetches unless a rule is added for them, so the correct move is *not adding one* — a live-ranked feed silently serving cached/stale posts while offline would misrepresent itself, cutting against this project's transparency stance. `FeedStatus.tsx`'s `FeedError` is what a user sees offline instead. Don't "helpfully" add caching here without re-litigating that decision first.

## How this evolves

This page describes `web/` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
