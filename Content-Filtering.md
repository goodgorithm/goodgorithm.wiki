# Content filtering

The hard-exclude checks a post runs before it ever gets a `processed_posts` row — `content_filter.py`'s seven self-tag/domain/media/network-shape checks, and `language_filter.py`'s confidently-non-English detection. This page covers the *mechanism*; the policy behind what gets excluded and why lives on the [Content Policy](Content-Policy) page and in `CLAUDE.md`. Implementation lives in `processing/src/pipeline_stages/content_filter.py` and `language_filter.py`.

- [`content_filter.py`](#content_filterpy) — `suppressed_terms`/`ADULT_LABEL_VALUES`, hashtag vs. spoiler-text, self-labels, the `blueskyLabels.ts` race, `suppressed_domains`, sensitive-media, home-instance, the Bluesky funnel-network shape.
- [`language_filter.py`](#language_filterpy) — fastText `lid.176`, the load-once shape, the `bluesky_tag_needs_recheck` gate.

## `content_filter.py`

Seven independent hard-exclude checks, combined by `is_content_excluded` — cheapest first, so the more expensive regex-per-term check runs before the domain check (which needs a URL-extraction pass), and only when nothing earlier has already excluded the post. See the [Content Policy](Content-Policy) page for the policy behind what gets excluded and why; this section only covers the mechanism.

### `suppressed_terms` vs `ADULT_LABEL_VALUES`

Two different exclusion vocabularies, deliberately not unified into one:

- **`suppressed_terms`** — a moderator-curated Postgres table, loaded via `db.fetch_moderation_lists()`'s cache (`db.fetch_suppressed_terms()` underneath — see [Configuration: processing](Configuration-Processing)), not a module constant. A moderator can add or remove a term without a code change or redeploy. Checked against post-body hashtags (`has_excluded_hashtag`) and Mastodon's `spoiler_text` field (`has_excluded_spoiler_text`).
- **`ADULT_LABEL_VALUES`** — Bluesky's own global label vocabulary (`com.atproto.label.defs`), not something a moderator curates. Sourced from `config.BLUESKY_ADULT_LABEL_VALUES` — the same env var name `ingestion/`'s `blueskyLabels.ts` reads, own copy, not automatically kept in sync (Railway doesn't share env vars across services). See the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section and the [Configuration: processing](Configuration-Processing) page's `BLUESKY_ADULT_LABEL_VALUES` entry.
- **`util/bluesky_funnel.ADULT_FUNNEL_HASHTAGS`** — a third, code-level vocabulary used only by `has_bluesky_funnel_shape` (below). Deliberately broader than anything `suppressed_terms` may carry — it includes ambiguous subculture tags legit accounts also use — because it is only ever counted in conjunction with a funnel call-to-action phrase, which neutralises the per-tag ambiguity. Tuning it is a reviewed-against-data code change, not a moderator edit.

### Hashtag vs. spoiler-text matching

Both are self-tags a poster applies to their own content, but matched differently because of how each is actually formatted:

- **Hashtags** (`has_excluded_hashtag`) — extracted via regex, then checked by exact (case-insensitive) match against `suppressed_terms`.
- **Mastodon spoiler text** (`has_excluded_spoiler_text`) — a free-text content-warning field (e.g. `"NSFW"`, `"cw: nsfw"`), not hashtag-formatted, so this matches `suppressed_terms` as whole words within that free text instead — a bare substring check would wrongly match something like "nsfwoosh." Bluesky's `raw_json` has no `spoiler_text` key at all, so this is always a no-op there; `has_excluded_self_label` is Bluesky's equivalent path.

### Bluesky self-labels

`extract_self_label_values` reads `record.labels.values[].val` defensively — Jetstream relays whatever a client sent with no schema validation of its own, so every level of this structure is checked before trusting it, the same defensiveness `api/`'s embed parsing applies to untrusted `raw_json`. Mastodon rows have no `commit` key at all, so this naturally — not as a special case — returns an empty list for them.

### `ingestion/`'s `blueskyLabels.ts`, and the race it guards against

Distinct from everything above on this page — a standing WebSocket subscription (`com.atproto.label.subscribeLabels`) running in `ingestion/`, not `processing/`, since it needs to retroactively delete an already-ingested `raw_posts` row the moment Bluesky's own moderation service reacts, which can happen well before that post would ever reach `run_cycle`. On an `ADULT_LABEL_VALUES` match it calls `deleteBySourceId`; on Bluesky's `"bot"` account label it calls `blockAuthor` instead — that author's already-ingested posts are then removed by `purge_blocked_authors()` (see the [Pipeline Internals](Pipeline-Internals#purge_blocked_authors) page), and its subsequent posts are skipped pre-insert by `ingestion/`'s own `blocked_authors` check once the row is visible in that service's cache window.

`bluesky.ts` (the Jetstream firehose connection) and `blueskyLabels.ts` (the labels connection) are two independent WebSocket connections in the same Node process with no shared state — so a label can arrive, and its delete run, before the corresponding Jetstream insert has landed; `deleteBySourceId` is a one-shot attempt with no retry, so a miss there would otherwise be permanent. `ingestion/src/pendingExclusions.ts` closes this gap: a small in-memory map the two files share, where a delete-miss records the `sourceId` with a TTL (`BLUESKY_PENDING_EXCLUSION_TTL_MS`, default 30s — see [Configuration: ingestion](Configuration-Ingestion)); `bluesky.ts` checks it immediately before every insert and skips if found, consuming the entry either way. No background sweep timer — cleanup is opportunistic, piggybacked onto `markPendingExclusion` calls, so steady-state map size stays bounded by the real adult-label arrival rate times the TTL. `moderation_recheck.py` (see the [Bluesky AppView Resolvers](Bluesky-AppView-Resolvers#moderation_recheckpy) page) is the independent second layer against this same failure mode, for cases this in-process fix can't cover (a WS disconnect, an `ingestion` process restart losing the in-memory map).

### Quoted posts

`quote_resolver.py` runs a quoted post's own text through `is_content_excluded` too, with the same `suppressed_terms`/`suppressed_domains` sets — a quoted post carries its own moderation status independent of the post quoting it (see the [Content Policy](Content-Policy) page).

### `suppressed_domains` and `util/url_extract.py`

`has_excluded_domain` is the fourth check — a moderator-curated Postgres table, same cached-via-`db.fetch_moderation_lists()` contract as `suppressed_terms` (`db.fetch_suppressed_domains()` underneath), matching any of a post's linked domains' netlocs exactly or as a subdomain against a short domain list (seeded with `amazon.com`/`amzn.to`/`etsy.com`). A post can link to more than one place — its platform-structured embed/card and its own caption text can point to two different domains (a link-preview embed pointing to an unrelated article while the caption itself carries the actual affiliate/tracking link) — so this checks every URL the post carries, not only the platform-preferred one; any single match excludes the post.

`util/url_extract.py` holds two link-extraction functions, both starting from the same platform-preferred order (Bluesky `embed.external.uri` → Mastodon `card.url` → text-regex fallback): `extract_raw_url` returns just the one platform-preferred URL, and is what `dedup.py`'s `extract_dedup_url` wraps with its own normalization (query/fragment stripped, bare-domain URLs rejected) for near-duplicate comparison (see the [Deduplication](Deduplication) page) — one canonical URL is the right contract there. `extract_all_urls` instead returns every URL the post carries — the structured embed/card first, then every URL found in the text, deduplicated — which is what `has_excluded_domain` (and `penalties.py`'s `syndication` check, see the [Penalties](Penalties) page) use, since a domain-list check needs to know if *any* linked domain matches, not just the first. Both live in `util/` for the same cross-stage-sharing reason `sentiment_model.py`/`text_normalize.py` do. `has_excluded_domain` deliberately doesn't reuse `extract_dedup_url` itself, since a bare `https://www.amazon.com` link (no path) is exactly the kind of URL a domain check needs to still match, not reject.

### `has_excluded_sensitive_media`

The fifth check, and the narrowest in scope: `raw_json.get("sensitive") is True` AND at least one entry in `media_attachments` AND an empty (or missing) `spoiler_text`. Unlike every check above, this one isn't keyed to a moderator-curated table or an explicit self-tag — it's a narrowed reading of Mastodon's own `sensitive` boolean, which by itself is too blunt to safely hard-exclude on (see the [Content Policy](Content-Policy) page): it covers spoilers, mental-health content warnings, and gore/violence alike, not just adult content.

The narrowing is grounded in a real production sample (~4,000 sensitive-flagged Mastodon posts over a 24h window) across all four `has-media × has-spoiler-text` combinations. Only the media-present-and-no-spoiler-text combination is high-precision for genuine adult content (~100% across a 20-distinct-account sample, 37% of all sensitive-flagged volume) — every other combination is dominated by ordinary CW-culture use with real false-positive risk (a rescued-baby-elephant story flagged sensitive for its predator scene, among others), so those stay blur-only via `api/src/attachments.ts`/`web/`'s `SensitiveMedia`, not excluded.

Returns `False` for Bluesky rows without any special-casing — Bluesky's `raw_json` has no top-level `sensitive`/`media_attachments` keys at all (that shape only exists in Mastodon's API responses), so the first condition alone is enough; Bluesky's adult content is already covered by `has_excluded_self_label` above.

### `has_excluded_home_instance`

The sixth check, closing a gap `has_excluded_sensitive_media` can't reach on its own: a post that's a plain native image with no `spoiler_text` field populated one way or the other simply won't have anything for the media/spoiler-text check to key off *per post* if its author's home instance is itself the actual signal. Reads Mastodon's `account.acct` field — `"user@host"` for a remote account federated into one of our polled instances' public timelines, bare `"user"` for a local one — and checks the `@host` suffix against `suppressed_domains`, the exact same table `has_excluded_domain` already reads. Deliberately not a separate table: both checks are "does this domain match a moderator's entry," just applied to two different things (a link inside the post vs. the poster's own server), so the matching logic (`_matches_suppressed_domain`) is shared and the moderator only maintains one list.

Seeded with `mastodon-sex.com` and `fedinsfw.app` — two fully dedicated adult-content instances found via the sensitive-media sample above (~15% of all sensitive-flagged volume between them), each confirmed by checking every distinct account posting from it. Domains are only added here after this kind of verification, not on suspicion alone — same discipline as `suppressed_domains`' seeded `amazon.com`/`amzn.to`/`etsy.com` entries. Returns `False` for Bluesky (no per-instance federation concept, no `account` key in that raw shape) and for a Mastodon post from a *local* account on one of our own 8 polled instances (bare `acct`, no `@host` to check).

### `has_bluesky_funnel_shape`

The seventh check, and Bluesky-only (`source` guard, so it costs the Mastodon majority nothing). Targets a coordinated OnlyFans/"funnel" network — dozens of accounts posting an image, a short coy caption with an "…in my bio" / "one tap away" call to action, and a bag of rotating hashtags. Its per-post shape (hashtag count, caption length) is indistinguishable from a legitimate art or photography tag-dump, so scoring can't catch it, and its per-account volume is too low for the bot filter.

The signal is the **conjunction**: a funnel call-to-action phrase in the caption (hashtags stripped first, so a glued `#linkinbio` tag never counts) **and** at least `CONTENT_FILTER_FUNNEL_MIN_ADULT_HASHTAGS` (default 5) distinct hashtags drawn from an adult/funnel vocabulary. Neither half is safe alone — the CTA phrase is heavily used by musicians, comic creators, artists and support services, and the individual hashtags (`curvy`, `bikini`, `gothgirl`, `cosplaygirl`, `gymgirl`, …) are ordinary goth / cosplay / fitness vocabulary — but the conjunction has zero false positives across a 24h production sample, the same "confirm high-precision, then hard-exclude" bar as `has_excluded_sensitive_media`.

The phrase pattern and base vocabulary live in `util/bluesky_funnel.py`, one copy shared with `infra/network_detector.py`'s account-level cluster flag (see the [Processing Infrastructure](Processing-Infrastructure) page) so the two can't drift; the live `suppressed_terms` set is unioned onto the base vocabulary at check time, so a moderator topping it up per `doc/MODERATION.md` strengthens this check too, and `is_content_excluded` needs no new argument.

## `language_filter.py`

Detects whether a post's own text is confidently non-English, for the posts where a source-reported language tag can't be fully trusted. See CLAUDE.md's Non-English content filtering section and the [Content Policy](Content-Policy) page's Non-English content section for *why* this exists, which posts it runs on, and why a Latin-script Bluesky post under an `en` tag stays exempt — this section only covers the mechanism.

`bluesky_tag_needs_recheck(lang, text)` is the pure-string gate `pipeline.py` uses to decide whether a *tagged* Bluesky post still reaches `is_non_english`: true when `is_english_lang_tag(lang)` is false (primary `langs` value isn't `en`/`en-*`) or `is_predominantly_non_latin(text)` is true. `is_predominantly_non_latin` strips URLs / `@mentions` / `#hashtags`, then counts letters whose Unicode name doesn't start with `LATIN` (so accented Latin — `á`, `ñ`, `ö` — still counts as Latin, and Spanish/German/French text isn't flagged); true when that fraction reaches `LANGUAGE_FILTER_NON_LATIN_RATIO`.

### Load-once-per-process, same shape as `sentiment.py`

`_get_model` fetches Meta's pretrained `lid.176` model from its stable public CDN on first use, caches it at `tempfile.gettempdir()` so a warm process doesn't re-fetch it, and loads it once — a `_load_failed` gate means a failed load is never retried within the same process. If the model never loads (network failure, etc.), `detect_language` returns `("", 0.0)` for everything and `is_non_english` becomes a permanent no-op for that process's lifetime — the same "best-effort, degrade gracefully rather than crash" shape as [Sentiment](Sentiment)'s CNN-load-falls-back-to-VADER pattern, except there's no secondary model here to fall back to; the hard-exclude gate itself just stops firing.

### Bypassing FastText.py's own `predict()` wrapper

`detect_language` calls the underlying pybind11 binding's `predict()` directly (`model.f.predict(...)`) instead of going through `fasttext`'s own Python wrapper. That wrapper's final `np.array(probs, copy=False)` conversion raises under numpy>=2.0 (this project's pinned floor) — a known, unfixed issue in the unmaintained `fasttext`/`fasttext-wheel` packages. The underlying binding already returns plain Python `(probability, label)` tuples, so calling it directly avoids numpy for this one call entirely without changing anything about the actual prediction.

### Parameters

- **`LANGUAGE_FILTER_CONFIDENCE_THRESHOLD`** (default `0.3`) — the minimum confidence for `is_non_english` to actually exclude; below this, an inconclusive read is treated as "not enough signal," not "assume non-English." See [Configuration: processing](Configuration-Processing).
- **`LANGUAGE_FILTER_NON_LATIN_RATIO`** (default `0.5`) — the fraction of a post's letters that must be non-Latin for `is_predominantly_non_latin` (and so `bluesky_tag_needs_recheck`) to override a self-reported `en` tag.
- **`LANGUAGE_FILTER_FETCH_TIMEOUT_SECONDS`** (default `30`) — timeout for the one-time model download.
- **`MODEL_URL`** — deliberately *not* an env var. It's a version pin baked into code, same treatment `pyproject.toml` gives `en_core_web_sm`'s wheel URL — upgrading the model version is a code change, not a config flip.

## How this evolves

This page describes `content_filter.py`/`language_filter.py` as they actually read today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
