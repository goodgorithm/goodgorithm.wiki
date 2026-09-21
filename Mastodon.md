# Mastodon

Background for `ingestion/src/mastodon.ts` — how instances are chosen, which API fields we rely on and why, and the content-rendering quirks its HTML-stripping code works around. Code comments point here instead of carrying this inline.

## Instance selection

We poll a fixed, individually-vetted list of instances rather than any "popular instances" list, for two reasons found in practice:

- **Many well-known instances have unauthenticated public-timeline access disabled** — a per-instance admin toggle on `GET /api/v1/timelines/public` ([API docs](https://docs.joinmastodon.org/methods/timelines/)). `mastodon.social` itself, `infosec.exchange`, `scholar.social`, and `mastodon.art` all have it off. A candidate has to actually return real data before it's added — we don't assume from an instance's popularity or size.
- **Popularity doesn't imply it clears our content bar.** `mstdn.party` shows up on general "popular instances" lists, but its public timeline contains sexualized content involving minors — disqualifying regardless of volume or topical fit, per the [Content Policy](Content-Policy) page's "we'd rather exclude too much than too little."

The current default list (`fosstodon.org`, `hachyderm.io`, `sciences.social`, `journa.host`, `universeodon.com`, `mstdn.social`, `mas.to`, `mastodon.world`) is picked for topical diversity, not just tech-community overlap: `fosstodon.org`/`hachyderm.io` skew tech, `sciences.social` adds science/discovery content, `journa.host` adds journalism, and the rest are general-purpose instances rather than more of the same niche. Configurable via `MASTODON_INSTANCES` — see the [Configuration](Configuration) page — but a new candidate should go through the same two checks above before being added.

## Account opt-out signals: `discoverable`, `indexable`, and `noindex`

Mastodon accounts carry three related but distinct public opt-out fields ([Account entity docs](https://docs.joinmastodon.org/entities/Account/)):

- **`discoverable`** — opted into in-instance discovery (profile directory, "who to follow" recommendations). Added in API 2.7.0.
- **`indexable`** — "allows indexing by search engines." Added in API 4.2.0, and the more literal match for "don't reuse my posts externally," which is exactly what a timeline-polling aggregator does.
- **`noindex`** — "whether the local user has opted out of being indexed by search engines," added in API 4.0.0. A separate, overlapping opt-out from `indexable`, not a duplicate of it — Mastodon exposes both.

`public` visibility on a post is not the same as consent for external reuse — this is a documented norm in the fediverse, and other aggregator tools (Awakari, Contentnation.net, Mnemo.social) have hit real friction specifically over consent, not over ranking mechanics. `ingestion/src/mastodon.ts`'s `isDiscoverable` respects all three. `indexable: false` is actually the *more* common signal in practice (roughly 58–60% of posts across our polled instances, in a live sample) and frequently diverges from `discoverable` — checking only one field would miss a real share of explicit opt-outs.

All three fields are nullable — older accounts, or remote accounts an instance hasn't fully cached federated data for, may not have them set. Only an explicit opt-out value excludes a post (`false` for `discoverable`/`indexable`, `true` for `noindex` — note the inverted polarity); `null`/`undefined` is treated as opted-in, so a missing field can never silently start dropping posts.

`noindex` is genuinely `"local"`, per its own docs — confirmed live against our own polled instances' public timelines: it's a real, populated boolean for an account whose home instance is the one being polled (`fosstodon.org`'s own local accounts, say), but `null` for a federated account appearing on that same timeline from elsewhere, since a non-home instance has no way to know that account's own indexing preference. Reachable from our unauthenticated polling either way — no separate authenticated call needed, since `null` already falls back to "opted in" the same as any other unset field.

## Status content rendering quirks

Two cases in how Mastodon's (and bridge tools') HTML gets turned into plain text, both handled in `stripHtml`/`resolveTruncatedLinks`:

**Split-token truncation.** Mastodon's own client-side truncation UI splits a single token (a URL, a hashtag) across multiple adjacent inline `<span>`/`<a>` elements — e.g. a URL arrives as `<span class="invisible">https://www.</span><span class="ellipsis">example.com/a</span><span class="invisible">/b</span>`, which must be concatenated with *no* separator to reconstruct the real URL. Stripping every tag to a space (the naive approach) corrupts exactly this case into `"https://www. example.com/a /b"`. The approach: strip block-level tags (`<p>`, `<br>`, etc.) with a separating space first, since those genuinely separate distinct chunks of text — then strip everything else, now purely inline markup, with no separator at all.

**Bridged truncated links.** Bridgy Fed (and possibly other bridge tools) sometimes wraps a genuinely truncated display string (`"openai.com/index/unders..."`) in a plain anchor whose `href` is the real, full URL — unlike the invisible/ellipsis-span pattern above, there's no second span carrying the untruncated remainder, so the real URL only exists in the `href` attribute. `resolveTruncatedLinks` substitutes it in before generic tag-stripping runs, scoped to anchors with no nested tags in their visible text (hashtag/mention anchors always wrap a nested `<span>`, so this never touches those).
