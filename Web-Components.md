# Web components

The `components/` tree under `web/src/` — the actual structure and reasoning behind `web/`'s feed rendering, media handling, and app chrome, for anyone about to modify it. The app shell, `lib/`, `api/` layers and the root live on [Web Internals](Web-Internals); feature-level policy reasoning stays in `CLAUDE.md` and on the [Content Policy](Content-Policy) page.

- [Feed core](#components--feed-core)
- [Attachments & media](#components--attachments--media)
- [Chrome, navigation, branding](#components--chrome-navigation-branding)

## `components/` — feed core

### `Feed.tsx`

Infinite scroll via `IntersectionObserver` on a sentinel `div`, firing `fetchNextPage` when it enters view.

Posts are deduped by `id` client-side, keeping the first (earlier-page) occurrence — `api/`'s `rank_score`-keyset pagination isn't fully airtight against the live background re-ranking that runs concurrently with pagination: a post can shift to a lower `rank_score` between page fetches and satisfy the cursor comparison again. This doesn't fix the server occasionally serving the same post twice, just stops it from ever rendering twice in one continuous scroll — the fuller fix (pinning a consistent ranking snapshot for the duration of a scroll session) is tracked separately, not attempted here.

`relativeFractions` (see [`scoreScale.ts`](Web-Internals#lib)) is computed per-page and merged into one map, not recomputed over the whole growing post list — the same "already-rendered bars must never shift" reasoning as `scoreScale.ts` itself.

### `FeedStatus.tsx`

Loading/empty/error presentational states. `FeedError` deliberately never shows stale/cached posts — a live-ranked feed silently serving old data offline would misrepresent itself, which is why `vite.config.ts` has no `runtimeCaching` rule for the `api/` origin (see [Web Internals](Web-Internals#root)); this component is what a user actually sees offline instead of a stale feed.

`FeedLoading` (the plain `role="status"` "Loading feed…" line) is used only for the bottom-of-list next-page fetch. The feed's *initial* load renders `FeedSkeleton` instead.

### `FeedSkeleton.tsx`

Placeholder cards shown while the feed's first page is pending, in place of `FeedLoading`, so a large contentful element is on screen early (Core Web Vitals LCP). `aria-hidden`; kept dimensionally close to `PostCard.module.css`'s `.card` so swapping in real posts costs little layout shift. It has a pre-hydration twin — the static shell in `index.html` (see [Web Internals](Web-Internals#root)) — authored by hand because there's no SSR; the `.gg-skel-*` rules in that file's inline `<style>` and `FeedSkeleton.module.css` are kept visually in sync by hand.

### `PostCard.tsx`

Composition root for a single post — header (source badge, author, relative time), text, entities, attachments, footer (permalink, report link, score details). `reportUrl` deep-links to the moderation-report GitHub issue template, pre-filled with the post's permalink under the template's own "Post or account" heading — GitHub's standard query-param pre-fill for `.md`-style issue templates, no backend involved. The reporter fills in "What's wrong" themselves; a moderator reviews and acts by hand (see the [Content Policy](Content-Policy) page).

### `ScoreDetails.tsx`

Shows raw numbers, not a natural-language explainer — the project's transparency stance is "publish the code/model and hand back the real numbers," not "generate a plausible-sounding reason" (see the [Algorithm](Algorithm) wiki page, linked directly from this component). Every number gets its own bar, anchored to a visual scale — a lone number never communicated magnitude on its own. Sentiment uses the fixed `scoreScale.ts` threshold-based fraction; topicality/base/rank use the per-page percentile fractions — see [`scoreScale.ts`](Web-Internals#lib) for why they're scaled differently.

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

`vite.config.ts`'s `registerType: "autoUpdate"` means a new service worker self-activates and claims already-open tabs on its own (`skipWaiting` + `clientsClaim`) — `useRegisterSW`'s `onNeedRefresh` callback never fires in this mode, only `onNeedReload` does, and only once the new service worker has already taken over. Left alone, that path defaults to an immediate, unprompted `window.location.reload()`; this component intercepts that default with a dismissable banner instead. `updateServiceWorker()` itself is a no-op here (the new worker already took control before this callback fires) — a plain `window.location.reload()` is what actually picks up the new JS bundle. See [Native app (Capacitor)](Web-Internals#native-app-capacitor) for why this isn't rendered on native at all.

### `ErrorBoundary.tsx`

React has no hook-based equivalent to a class-component error boundary — it's the only way to catch a render/lifecycle error in the tree below it. Without this, any uncaught exception (a malformed post shape, a null-ref in a rarely-hit branch) would unmount the *entire* React tree with no recovery path and no diagnostic trail. Wraps just the feed/content-page area, not the whole `<main>`, so the header/nav survive a crash below it and stay usable. `App.tsx` remounts it on every navigation (`key={path}`) so a crash on one page doesn't stay stuck forever — navigating away and back is a lighter recovery path than a full reload.

### `Logo.tsx` / `Wordmark.tsx` / `GitHubIcon.tsx`

Hand-rolled inline SVGs, no icon library — see CLAUDE.md's Visual identity section for the mark's exact path data and the design rationale behind it. `GitHubIcon` is the standard Primer Octicons GitHub mark (MIT-licensed).

## How this evolves

This page describes `web/`'s `components/` tree as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
