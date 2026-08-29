# Pipeline internals

A deeper, implementation-level companion to the [Algorithm](Algorithm) page. That page is the *what and why* for a general reader; this page is the *how, precisely* — the actual function-by-function structure of `processing/`'s pipeline stages and supporting `infra/` code, and the ordering/architectural reasoning behind it, for anyone about to modify it. One `##` section per source file — a few have already grown enough to earn their own page: see [Deduplication](Deduplication), [Bot Filter](Bot-Filter), [Topicality](Topicality), [Categorization](Categorization), [Thumbnail Resolution](Thumbnail-Resolution), and [Ranking](Ranking).

Feature-level policy reasoning — why a hashtag gets excluded, why a language gets filtered, why a category exists — stays on the [Content Policy](Content-Policy) page and in the repo's `CLAUDE.md`. This page only covers how the code itself is put together, not the policy behind any individual check.

## `main.py`

The process entrypoint: parses CLI args (each backed by an env var default, documented on [Configuration](Configuration)), calls `config.validate()`, registers a `SIGTERM` handler, then either runs one cycle and exits (`--once`, used by local testing and the `--once`-driven CI/dev flow) or loops until shutdown.

### Three independently-throttled cadences, one shared pattern

`run_cycle` itself runs every loop iteration, but `enforce_redis_capacity()`, `recheck_moderation()`, `refresh_rankings()`, and `network_detector`'s cluster detection each run far less often, on their own interval (`--redis-guard-interval`, `--moderation-recheck-interval`, `--refresh-interval`, `--network-detection-interval`). All four use the same shape: a `last_X_time` timestamp compared against `time.monotonic()` (monotonic specifically — immune to system clock adjustments, which a wall-clock comparison over a long-lived process wouldn't be), updated only when that stage actually runs. This is deliberately four independent timers, not one shared "heavy work" interval — each stage has a different real cost/staleness trade-off (see [Configuration](Configuration)'s Redis capacity, Cycle cadence, Moderation recheck, and Coordinated network detection entries for each one's own reasoning), and coupling them would force a single compromise value across unrelated concerns. `recheck_moderation()` runs ahead of `refresh_rankings()` in the loop body specifically so it has a real chance to purge a bad post before `rank_score` is ever set on it (see `recheck_moderation()` below).

### Shutdown is cooperative, not immediate

`_handle_sigterm` just sets a module-level flag; the loop checks it between cycles (after `heartbeat.ping`, before sleeping) rather than interrupting mid-cycle. A `SIGTERM` arriving mid-`run_cycle` lets that cycle finish and upsert its batch before the process exits, rather than abandoning partially-scored posts.

### Heartbeat placement

`heartbeat.ping(config.HEARTBEAT_URL_PROCESSING)` is the last thing in the loop body, reached only if every stage above it completed without raising — deliberately outside any try/except. See `CLAUDE.md`'s Monitoring & observability section for why: an unhandled exception crashing the process before that line *is* the missed-ping signal the monitor needs to see.

## `config.py`

Every cross-cutting environment variable this service reads, loaded once at import time (`load_dotenv()` then plain `os.environ.get()` calls — no lazy re-reading, no caching layer to think about). This is where a value lives if it's genuinely account/plan-level (credentials, `REDIS_MAX_BYTES`) or threaded across more than one module (`REDIS_MAX_BYTES`/`REDIS_SOFT_LIMIT_RATIO` into `infra/redis_guard.py` via `pipeline.py`) — a tunable used only within one `pipeline_stages/`/`infra/` file stays local to that file instead (its own `{MODULE}_*` env var) — that's why most env vars are defined in the module itself, not here.

### `validate()` is called explicitly, not at import time

Only `main.py` (and any other real entrypoint) calls `config.validate()`, which fails fast (prints to stderr, `sys.exit(1)`) if `DATABASE_URL`/`UPSTASH_REDIS_REST_URL`/`UPSTASH_REDIS_REST_TOKEN` are missing. Importing `config` itself never raises on missing credentials — this is deliberate, not an oversight: modules that only need the credential-free parts of the codebase (e.g. `dedup.py`'s pure MinHash math, exercised directly by unit tests) can be imported and tested without every real credential set, which is exactly how this test suite runs without a live Postgres/Redis/R2 connection.

### `r2_configured()`

A single `bool(...)` check across all four R2 credentials, used by `sentiment.py`/`category_model.py` to decide whether attempting an R2 model load is even worth trying — R2 being unconfigured is a normal, expected state (falls back to VADER/the keyword taxonomy), not an error condition.

## `pipeline.py`

### `run_cycle(batch_size)`

The main per-cycle entrypoint, called once per iteration of `main.py`'s loop.

#### 1. Fetch

Pulls up to `batch_size` unprocessed posts from `raw_posts`, newest-created-first, not FIFO. Under a deep backlog, oldest-first would spend all its time on posts already at the retention edge — ones that would get a `rank_score` and be cascade-deleted moments later, never actually reachable through `/feed`. Newest-first guarantees fresh content is always processed first.

#### 2. Hard-exclude checks, in order

Four checks run per post, chained as `elif` branches so a post stops at its first match. The order is cheapest/most-likely-to-match first:

1. **Moderation blocklist** — an O(1) set lookup against `blocked_authors`, loaded via `db.fetch_moderation_lists()`'s cache (see [Configuration](Configuration)).
2. **Content filter** — hashtag/self-label/spoiler-text matching (see [Content Policy](Content-Policy)).
3. **Language filter** — the expensive part (fastText inference) only runs if a cheap boolean gate already passed: `post.lang is None`, `post.source == "mastodon"`, or (for a tagged Bluesky post) `language_filter.bluesky_tag_needs_recheck(post.lang, post.text)` — a pure string check that's true when the primary `langs` value isn't English or the body is predominantly non-Latin script. See [Content Policy](Content-Policy) for why a Latin-script Bluesky post under an `en` tag is still exempt.
4. **Context-dependency** — the one platform-differentiated check: a reply or a Mastodon quote-inline post either gets excluded outright or kept with a devalue multiplier. Classified once here, not re-derived later, so an "exclude" verdict skips the rest of this loop immediately and a "devalue" verdict's multiplier can flow straight into `RankablePost` further down without re-parsing `raw_json`.

A post excluded by any of these never gets a `processed_posts` row at all — no dedup/bot-filter/topicality compute is spent on content that's about to be deleted anyway.

#### 3. Score the survivors

Dedup, bot filter, and topicality all run over `kept_posts` as a batch. Not because they share a call — each has its own reason to want batch context: dedup needs it so posts within the same batch can match each other, not just posts from prior cycles; topicality's TF-IDF fit is per-batch (within-batch term rarity), not per-post.

#### 4. Quote and thumbnail resolution

Both follow the same shape: build a `{post_id: url_or_uri}` map first, collect the *distinct* non-null values, resolve those in one batched/deduped pass, then look the results back up per post when assembling each row. `extract_quote_uri`/`extract_link_needing_thumbnail` return `None` for the large majority of posts (no quote embed, no missing thumbnail), so in practice this is a handful of AppView calls or page fetches per cycle — not one per post.

#### 5. Per-post scoring loop

For each surviving post: bot score, sentiment score, and `base_score` (`positivity × topicality × recency_decay × context_penalty × link_share_penalty` — see the [Algorithm](Algorithm) page's Base score section) get computed, plus category. Category is deliberately kept outside `RankablePost`/`ranking.py` — a post-hoc filter on the existing score, not a ranking input (see `CLAUDE.md`'s Category taxonomy section). The resolved quote/thumbnail content from step 4 joins the row here too.

#### 6. Upsert and return

Writes are batched into chunks (`db.upsert_processed_posts`), not one round trip per post. The function returns the *pre-filter* post count, not the count actually scored — `main.py`'s backlog-aware sleep needs to know "did this cycle do work at all," and a cycle that excluded every single post it fetched should still count as work, not as an idle cycle.

### `refresh_rankings()`

Re-runs MMR over the full eligible window (see the [Algorithm](Algorithm) page's Ranking section), on its own throttle independent of `run_cycle` (`REFRESH_RANKINGS_INTERVAL_SECONDS`, see [Configuration](Configuration)). It has to run even on a cycle with zero new posts — the eligible window's *membership* shifts on its own as posts age past `RANKING_MMR_WINDOW_HOURS`, which changes every remaining post's diversity trade-offs, not just a newly-arrived post's. See the [Ranking](Ranking) page.

`db.fetch_rankable_posts` pushes `filter_eligible`'s `is_bot`/`is_dedup_canonical`/`sentiment_score` checks and the `RANKING_MMR_CANDIDATE_POOL_SIZE` cap into the query itself (`ORDER BY p.base_score DESC LIMIT pool_size`) rather than fetching every eligible post's full text for the whole time window and filtering/capping in Python — a query that could otherwise return the full text of the entire multi-thousand-post eligible window, every `REFRESH_RANKINGS_INTERVAL_SECONDS`, now returns at most `pool_size` rows. The `ORDER BY` uses each row's *previous* cycle's `base_score` (at most one `REFRESH_RANKINGS_INTERVAL_SECONDS` stale, since this same function rewrites it every cycle) as a proxy for the current cycle's own ranking cutoff — close enough given how little `recency_decay` moves in that window. `rank_posts()` itself still re-filters and re-caps in Python too, so it stays correct when called directly with an arbitrary post list (tests, a REPL) that didn't come through this query.

### `enforce_redis_capacity()`

Thin wrapper around `redis_guard.enforce()` (see [Configuration](Configuration)). Called before `run_cycle` specifically so headroom is already reclaimed, if needed, before that cycle's dedup/bot-filter/topicality writes land — not discovered mid-write.

### `purge_blocked_authors()`

The retroactive half of the moderation blocklist. `run_cycle`'s per-post check only stops *future* posts from a newly-blocklisted author; this deletes anything of theirs already sitting in `raw_posts` (`processed_posts` cascades), so a block takes effect on already-ingested posts within its own throttle window (`PURGE_BLOCKED_AUTHORS_INTERVAL_SECONDS`, default 60s, see [Configuration](Configuration)) rather than waiting for retention to age them out. Throttled despite being a cheap, well-indexed DB join (`raw_posts_source_author_idx`) — blocklist entries are rare, and under a real backlog `run_cycle` itself can loop every few seconds, so running this unconditionally on every iteration was pure waste for an event this infrequent.

### `recheck_moderation()`

A second, independent backstop against Bluesky's own real-time moderation-label listener (`ingestion/`'s `blueskyLabels.ts`) racing Jetstream's own insert for the same post — see the [Content Policy](Content-Policy) page. Fetches a batch of already-scored Bluesky posts whose `processed_posts.moderation_checked_at` is still `NULL` (`db.fetch_unchecked_bluesky_posts`), runs them through `moderation_recheck.check_posts` (below), `delete_raw_post`s anything it flags as `"excluded"`, and `mark_moderation_checked`s everything that got a definitive answer either way — so a genuinely clean post is swept exactly once, never re-checked forever. A post whose `getPosts` batch failed is left with `moderation_checked_at` still `NULL` and is naturally retried on the next sweep, unlike `quote_resolver.py`'s one-shot-only contract (that module's failures are permanent because `raw_posts` rows are only ever picked up once by `fetch_unprocessed_posts`'s anti-join; this one re-queries on every throttled tick instead).

Deliberately *not* called inline inside `run_cycle` against `kept_posts` the way quote resolution is — `run_cycle` can pick up a row within seconds of Jetstream's own insert (as fast as `PROCESSING_BACKLOG_BUFFER_SECONDS` under backlog), the same timing window the original race lives in, so an inline check wouldn't be a genuinely independent second layer. `main.py` instead calls it on its own throttle (`MODERATION_RECHECK_INTERVAL_SECONDS`, default 10s — see [Configuration](Configuration)), decoupled from the moment of ingestion so Bluesky's own label service has more time to have converged. Throttled for a different reason than `purge_blocked_authors()` above: this stage calls an external API in batches, so running it unthrottled under a real backlog would compound into a burst of calls to Bluesky's AppView, not just extra DB load.

### `cleanup_old_data()`

Deletes `raw_posts` past the retention cutoff every single cycle — safe to run unconditionally since the delete is indexed and typically matches nothing once the initial backlog is cleared. See `CLAUDE.md`'s Data retention section for the retention window itself, and why `ranking.py`'s `RANKING_MMR_WINDOW_HOURS` is left looking inconsistent with it on purpose.

### `PIPELINE_VERSION`

Recorded on every upserted row. See `CLAUDE.md`'s Versioning & migration section for what it's for and exactly when to bump it. Deliberately not an env var, unlike most other configurable constants — it has to match what the deployed code actually does, not be independently configurable per environment.

## `content_filter.py`

Six independent hard-exclude checks, combined by `is_content_excluded` — cheapest first, so the more expensive regex-per-term check runs before the domain check (which needs a URL-extraction pass), and only when nothing earlier has already excluded the post. See the [Content Policy](Content-Policy) page for the policy behind what gets excluded and why; this section only covers the mechanism.

### `suppressed_terms` vs `ADULT_LABEL_VALUES`

Two different exclusion vocabularies, deliberately not unified into one:

- **`suppressed_terms`** — a moderator-curated Postgres table, loaded via `db.fetch_moderation_lists()`'s cache (`db.fetch_suppressed_terms()` underneath — see [Configuration](Configuration)), not a module constant. A moderator can add or remove a term without a code change or redeploy. Checked against post-body hashtags (`has_excluded_hashtag`) and Mastodon's `spoiler_text` field (`has_excluded_spoiler_text`).
- **`ADULT_LABEL_VALUES`** — Bluesky's own global label vocabulary (`com.atproto.label.defs`), not something a moderator curates. Sourced from `config.BLUESKY_ADULT_LABEL_VALUES` — the same env var name `ingestion/`'s `blueskyLabels.ts` reads, own copy, not automatically kept in sync (Railway doesn't share env vars across services). See the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section and the [Configuration](Configuration) page's `BLUESKY_ADULT_LABEL_VALUES` entry.

### Hashtag vs. spoiler-text matching

Both are self-tags a poster applies to their own content, but matched differently because of how each is actually formatted:

- **Hashtags** (`has_excluded_hashtag`) — extracted via regex, then checked by exact (case-insensitive) match against `suppressed_terms`.
- **Mastodon spoiler text** (`has_excluded_spoiler_text`) — a free-text content-warning field (e.g. `"NSFW"`, `"cw: nsfw"`), not hashtag-formatted, so this matches `suppressed_terms` as whole words within that free text instead — a bare substring check would wrongly match something like "nsfwoosh." Bluesky's `raw_json` has no `spoiler_text` key at all, so this is always a no-op there; `has_excluded_self_label` is Bluesky's equivalent path.

### Bluesky self-labels

`extract_self_label_values` reads `record.labels.values[].val` defensively — Jetstream relays whatever a client sent with no schema validation of its own, so every level of this structure is checked before trusting it, the same defensiveness `api/`'s embed parsing applies to untrusted `raw_json`. Mastodon rows have no `commit` key at all, so this naturally — not as a special case — returns an empty list for them.

### `ingestion/`'s `blueskyLabels.ts`, and the race it guards against

Distinct from everything above on this page — a standing WebSocket subscription (`com.atproto.label.subscribeLabels`) running in `ingestion/`, not `processing/`, since it needs to retroactively delete an already-ingested `raw_posts` row the moment Bluesky's own moderation service reacts, which can happen well before that post would ever reach `run_cycle`. On an `ADULT_LABEL_VALUES` match it calls `deleteBySourceId`; on Bluesky's `"bot"` account label it calls `blockAuthor` instead (picked up by `purge_blocked_authors()` above).

`bluesky.ts` (the Jetstream firehose connection) and `blueskyLabels.ts` (the labels connection) are two independent WebSocket connections in the same Node process with no shared state — so a label can arrive, and its delete run, before the corresponding Jetstream insert has landed; `deleteBySourceId` is a one-shot attempt with no retry, so a miss there would otherwise be permanent. `ingestion/src/pendingExclusions.ts` closes this gap: a small in-memory map the two files share, where a delete-miss records the `sourceId` with a TTL (`BLUESKY_PENDING_EXCLUSION_TTL_MS`, default 30s — see [Configuration](Configuration)); `bluesky.ts` checks it immediately before every insert and skips if found, consuming the entry either way. No background sweep timer — cleanup is opportunistic, piggybacked onto `markPendingExclusion` calls, so steady-state map size stays bounded by the real adult-label arrival rate times the TTL. `moderation_recheck.py` (below) is the independent second layer against this same failure mode, for cases this in-process fix can't cover (a WS disconnect, an `ingestion` process restart losing the in-memory map).

### Quoted posts

`quote_resolver.py` runs a quoted post's own text through `is_content_excluded` too, with the same `suppressed_terms`/`suppressed_domains` sets — a quoted post carries its own moderation status independent of the post quoting it (see the [Content Policy](Content-Policy) page).

### `suppressed_domains` and `util/url_extract.py`

`has_excluded_domain` is the fourth check — a moderator-curated Postgres table, same cached-via-`db.fetch_moderation_lists()` contract as `suppressed_terms` (`db.fetch_suppressed_domains()` underneath), matching a post's extracted link's netloc exactly or as a subdomain against a short domain list (seeded with `amazon.com`/`amzn.to`/`etsy.com`).

The link-extraction logic (Bluesky `embed.external.uri` → Mastodon `card.url` → text-regex fallback) lives in `util/url_extract.py`'s public `extract_raw_url`, shared between `content_filter.py` and `dedup.py` (see the [Deduplication](Deduplication) page) — the same `util/`-for-cross-stage-sharing precedent `sentiment_model.py`/`text_normalize.py` follow. `dedup.py`'s `extract_dedup_url` wraps it with its own normalization (query/fragment stripped, bare-domain URLs rejected) — `has_excluded_domain` deliberately doesn't reuse `extract_dedup_url` itself, since a bare `https://www.amazon.com` link (no path) is exactly the kind of URL a domain check needs to still match, not reject.

### `has_excluded_sensitive_media`

The fifth check, and the narrowest in scope: `raw_json.get("sensitive") is True` AND at least one entry in `media_attachments` AND an empty (or missing) `spoiler_text`. Unlike every check above, this one isn't keyed to a moderator-curated table or an explicit self-tag — it's a narrowed reading of Mastodon's own `sensitive` boolean, which by itself is too blunt to safely hard-exclude on (see the [Content Policy](Content-Policy) page): it covers spoilers, mental-health content warnings, and gore/violence alike, not just adult content.

The narrowing is grounded in a real production sample (~4,000 sensitive-flagged Mastodon posts over a 24h window) across all four `has-media × has-spoiler-text` combinations. Only the media-present-and-no-spoiler-text combination is high-precision for genuine adult content (~100% across a 20-distinct-account sample, 37% of all sensitive-flagged volume) — every other combination is dominated by ordinary CW-culture use with real false-positive risk (a rescued-baby-elephant story flagged sensitive for its predator scene, among others), so those stay blur-only via `api/src/attachments.ts`/`web/`'s `SensitiveMedia`, not excluded.

Returns `False` for Bluesky rows without any special-casing — Bluesky's `raw_json` has no top-level `sensitive`/`media_attachments` keys at all (that shape only exists in Mastodon's API responses), so the first condition alone is enough; Bluesky's adult content is already covered by `has_excluded_self_label` above.

### `has_excluded_home_instance`

The sixth check, closing a gap `has_excluded_sensitive_media` can't reach on its own: a post that's a plain native image with no `spoiler_text` field populated one way or the other simply won't have anything for the media/spoiler-text check to key off *per post* if its author's home instance is itself the actual signal. Reads Mastodon's `account.acct` field — `"user@host"` for a remote account federated into one of our polled instances' public timelines, bare `"user"` for a local one — and checks the `@host` suffix against `suppressed_domains`, the exact same table `has_excluded_domain` already reads. Deliberately not a separate table: both checks are "does this domain match a moderator's entry," just applied to two different things (a link inside the post vs. the poster's own server), so the matching logic (`_matches_suppressed_domain`, factored out of `has_excluded_domain`'s original inline check) is shared and the moderator only maintains one list.

Seeded with `mastodon-sex.com` and `fedinsfw.app` — two fully dedicated adult-content instances found via the sensitive-media sample above (~15% of all sensitive-flagged volume between them), each confirmed by checking every distinct account posting from it. Domains are only added here after this kind of verification, not on suspicion alone — same discipline as `suppressed_domains`' seeded `amazon.com`/`amzn.to`/`etsy.com` entries. Returns `False` for Bluesky (no per-instance federation concept, no `account` key in that raw shape) and for a Mastodon post from a *local* account on one of our own 8 polled instances (bare `acct`, no `@host` to check).

## `sentiment.py`

Content-derived sentiment score for a post, in `[-1, 1]`. Two paths: a trained CNN (loaded from R2, exported to ONNX) if available, [VADER](https://ojs.aaai.org/index.php/ICWSM/article/view/14550) (a rule-based lexicon) if not — see the [Algorithm](Algorithm) page's Sentiment section for the CNN's architecture and training data, and the `release-sentiment-model` skill for training/publishing a new version.

### Load-once-per-process

`score_sentiment` attempts `load_model()` exactly once, on its first call in a process's lifetime (`_load_attempted` gate) — not retried on every call, and not retried if it fails. This means a single process's output never mixes `cnn_v1`/`vader_v1` labels mid-run, and a transient R2 failure at startup doesn't turn into repeated failed load attempts on every subsequent post. `SENTIMENT_METHOD` records which path actually produced a given score, persisted per-post, so a mixed-history feed (e.g. spanning a deploy that changes model availability) is always auditable after the fact rather than just assumed.

`load_model()` itself never raises — R2 not configured, a network error, or a corrupt/missing object all fall through to the same outcome: log once, leave the VADER path active. `config.SENTIMENT_MODEL_VERSION`, if set, skips the `resolve_version()` network call entirely (pins to an exact version rather than resolving R2's `latest.json` pointer) — see the [Configuration](Configuration) page's Trained models section.

**Output-width smoke test.** After constructing the ONNX session, `load_model()` runs one probe inference call (a zeroed dummy input) and checks the output width equals `EXPECTED_NUM_CLASSES` (`3`, hardcoded — negative/neutral/positive is architecturally fixed by the CNN's final layer, not something that varies by version the way `category_model.py`'s label list can, so this isn't a `config.json` field). A mismatch is raised and caught by the same `except Exception` that handles an R2 outage, falling back to VADER — without this check, a loaded model's actual output shape would go unverified entirely. Mirrors `category_model.py`'s own label-order-mismatch check (see the [Categorization](Categorization) page). Like category's own check, this only verifies *width*, not label *order* — a same-length reordering would pass silently either way; order-safety comes from the training notebook's own export-time parity assertion, a training-time guarantee between versions, not a runtime one.

### The CNN's I/O contract

Text goes through `sentiment_model.tokenize()`/`sentiment_model.encode()` (the shared, commit-pinned tokenizer) to produce `input_ids`, then a single ONNX Runtime inference call. The model's output is a 3-class probability distribution in a fixed order — `0=negative, 1=neutral, 2=positive` — baked in by the training notebook's label mapping, not something this file re-derives.

**Hashtag splitting.** `sentiment_model.tokenize()` runs its own `_split_camel_hashtags()` before anything else — same boundary-splitting logic as `text_normalize.py`'s `split_camel_hashtags()` (see the [Topicality](Topicality) page), but duplicated rather than imported, since this file is deliberately zero-project-imports so the training notebook can fetch it standalone via one pinned commit URL. Without this, a CamelCase hashtag (`#GreatNewsToday`) would be matched by `_TOKEN_RE`'s own dedicated `hashtag` group and kept as one glued, lowercased token (`"greatnewstoday"`) — almost certainly out-of-vocabulary, contributing nothing. Splitting first means the words fall through to the ordinary `word`/`num` token paths instead, so `_TOKEN_RE` doesn't need a `hashtag` group of its own at all. This is a tokenizer change, so it requires retraining the CNN to actually take effect — the vocabulary and embedding matrix are trained artifacts tied to the exact token stream.

The single `[-1, 1]` score is `P(positive) - P(negative)`, deliberately not `P(positive)` alone: a post the model is genuinely unsure about (high `P(neutral)`, low `P(positive)`/`P(negative)`) and a post the model finds genuinely conflicting (roughly equal `P(positive)`/`P(negative)`, low `P(neutral)`) both net a score near zero — collapsing two different kinds of "not clearly positive" into the same low-magnitude signal, which is the right behavior for a ranking input that only needs "how positive," not "how certain."

### Batching

`run_cycle` calls `sentiment.score_sentiment_batch(kept_posts)` once per cycle instead of looping `score_sentiment()` per post — one ONNX inference call for the whole batch, same shape as `topicality.py`'s batched spaCy pass (see the [Topicality](Topicality) page's Batch processing section) and `category_model.py`'s `categorize_batch` (see the [Categorization](Categorization) page's Batching section). This depends on the published model's ONNX graph declaring a dynamic batch dimension (`torch.onnx.export`'s `dynamic_axes` in `training/sentiment_cnn.ipynb`) — a tokenizer or architecture change that broke this would require training and publishing a new model version, not just a code change, to restore it. `score_sentiment()`/`_score_with_cnn` remain as single-post wrappers around the batch primitives (`score_sentiment_batch`/`_score_with_cnn_batch`), matching `categorize_batch`'s relationship to `categorize()`.

## `context_dependency.py`

Platform-differentiated handling for a post whose full meaning depends on unstated context — a reply, or Mastodon's `quote-inline` convention. One registry (`PLATFORM_POLICIES`, keyed by source platform) instead of per-platform conditionals scattered through `pipeline.py`/`ranking.py` — adding a new platform later means adding one entry here, nothing else changes.

### Why Bluesky and Mastodon get different policies

Resolving context the way `quote_resolver.py` resolves a Bluesky quote-post (a live AppView call) doesn't scale to replies — reply volume runs orders of magnitude higher than quote-resolution's footprint, and Mastodon replies would additionally mean trusting arbitrary, unvetted instances' content. So instead of resolving context, each platform gets a cheap policy: exclude outright, or keep the post with a devalue multiplier.

A production sample found the two platforms aren't remotely the same shape of problem. Bluesky replies are roughly half of Bluesky's eligible pool, with an eligibility rate almost identical to non-replies — too large a volume and too small a quality gap to justify a hard exclude, so Bluesky replies are kept but devalued (`CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER`, applied as a `base_score` multiplier). Mastodon's structured replies and quote-inline posts are each a much smaller share of its eligible pool, and structured replies specifically skew notably less positive — cheap to exclude outright without denting Mastodon's contribution to the feed.

### Bluesky: self-reply-thread exception

A reply only counts as context-dependent if it's replying to a *different* author — a self-reply-thread continuation (an author replying to their own prior post) reads more like one coherent post than a reply to someone else. The reply-parent's author is embedded directly in its AT-URI (`at://<did>/<collection>/<rkey>`), so this is a free structural check against the parent URI's DID segment, no resolution call needed.

### Mastodon: three independent exclude signals

Any one of these is sufficient to exclude:

1. **`in_reply_to_id` is set** — a structured reply.
2. **`content` contains a `quote-inline` class** — Bridgy Fed's marker for a bridged Bluesky quote-post.
3. **The post's own text matches `\bre:\s*https://bsky\.app/profile/\S+/post/\S+`** — catches a person manually typing `"RE: <bsky.app post URL>"` themselves, with no Bridgy Fed wrapper at all. Matched directly against the text because the actual signal is "this post's meaning depends on an unstated quoted post," not "Bridgy Fed specifically generated this" — both DID-based and handle-based profile URL forms match.

### Parameters

- **`CONTEXT_DEPENDENCY_BLUESKY_DEVALUE_MULTIPLIER`** (default `0.4`) — the `base_score` multiplier applied to a Bluesky reply to a different author. See [Configuration](Configuration).

## `link_share.py`

A second `base_score` devalue multiplier source alongside `context_dependency.py`, for a different low-value shape: a "bare link-share" — a post whose own text (URLs and hashtags stripped, whitespace collapsed, casefolded) is empty or a verbatim substring of its link card's title, i.e. an auto-crosspost or a link drop with no take of its own. `classify` returns `LINK_SHARE_DEVALUE_MULTIPLIER` (default `0.4`) in that case, `1.0` otherwise.

Unlike `context_dependency.py`, this only ever devalues, never excludes, so it runs in `run_cycle`'s per-post scoring loop rather than the earlier filter loop. It reads the card title from the platform's structured embed (`app.bsky.embed.external.title` for Bluesky, `card.title` for Mastodon) — no card, no devalue. Text-length is capped by `LINK_SHARE_MAX_ORIGINAL_CHARS` (default `200`): a post carrying more of its own words than that is never treated as bare, whatever the substring check says. The check deliberately uses local regex stripping rather than `util/text_normalize.normalize_text`, whose `split_camel_hashtags` would expand `#DallasCowboys` into words and break the substring match for a genuine bare share. See the [Ranking](Ranking#bare-link-share-devaluation) page.

### Parameters

- **`LINK_SHARE_DEVALUE_MULTIPLIER`** (default `0.4`) — the `base_score` multiplier for a bare link-share. Validated `0 < x ≤ 1` at startup. See [Configuration](Configuration).
- **`LINK_SHARE_MAX_ORIGINAL_CHARS`** (default `200`) — the ceiling on a post's own stripped text length for it to still count as bare.

## `quote_resolver.py`

Resolves a Bluesky quote-post's own text/author for display. See CLAUDE.md's Post attachments & embeds section for *why* this exists and lives in `processing/` rather than `api/`, the not_found-vs-null distinction, and the no-engagement-signals rule — this section only covers the mechanism. See also the [Bluesky Protocol](Bluesky-Protocol) page's AT-URI and AppView sections for the underlying protocol concepts.

### Extracting the quote URI

`extract_quote_uri` mirrors `api/src/attachments.ts`'s embed-nesting exactly: a direct quote embed (`app.bsky.embed.record`) carries the quoted URI at `embed.record.uri`, but Bluesky's "quote with attached media" embed (`app.bsky.embed.recordWithMedia`) nests one level deeper, at `embed.record.record.uri`. Only URIs pointing at an actual post (`/app.bsky.feed.post/` in the URI) are returned — a quote of a list, starter pack, or feed generator isn't a quote-post and has nothing for this module to resolve.

### Batching, dedup, and per-batch failure isolation

`resolve_quotes` de-dupes the input URIs first (multiple posts quoting the same URI shouldn't cost multiple `getPosts` calls), then chunks the unique set into groups of `GET_POSTS_MAX_URIS` (25, Bluesky's own documented per-call max — not a tunable, since raising it would just fail against Bluesky's own enforcement). Each batch's failure (network error, non-2xx, malformed JSON) is caught and logged independently — one bad batch doesn't prevent any other batch in the same cycle from resolving, and the URIs in the failed batch are simply absent from the returned dict.

### Re-filtering and shape-mapping

`_map_post_view` re-runs the same `content_filter.is_content_excluded` check a regular post gets, against the quoted post's own text — a quoted post's moderation status is independent of the outer post quoting it. It additionally checks `postView.labels` (externally-applied moderation labels, e.g. from `mod.bsky.app`, as of resolution time) against `content_filter.ADULT_LABEL_VALUES` — this is effectively a free, always-current label check for quoted content, since `getPosts` already returns current label state with no separate labeler-stream subscription needed the way `ingestion/`'s primary posts get via `blueskyLabels.ts`. The mapped output only ever carries `status`, `author` (`displayName`/`handle`/`avatarUrl`), `text`, and `createdAt` — every engagement-count field `getPosts` returns (`likeCount`, `repostCount`, etc.) is read from the response but never carried into the mapped shape.

### Parameters

- **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** (default `10`) — per-batch HTTP request timeout. See [Configuration](Configuration).
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** — deliberately *not* env-configurable. `APPVIEW_BASE` is Bluesky's own canonical public AppView URL, not an operator-tunable setting (same treatment as `ingestion/`'s Jetstream URL); `GET_POSTS_MAX_URIS` is a fact about Bluesky's API, not a value this project chooses.

All three constants above live in `util/bluesky_appview.py`, not this module — promoted there once `moderation_recheck.py` and `author_resolver.py` needed the same facts (same reasoning `util/url_extract.py` was promoted for `dedup.py`/`content_filter.py`), rather than importing from whichever module happened to define them first.

## `moderation_recheck.py`

An independent backstop that re-verifies an already-scored Bluesky post's current moderation status against the public AppView, rather than trusting `ingestion/`'s real-time labeler-stream listener (`blueskyLabels.ts`) alone. Mirrors `quote_resolver.py`'s batching/dedup/per-batch-failure-isolation shape closely enough that it imports `APPVIEW_BASE`/`GET_POSTS_MAX_URIS`/`APPVIEW_REQUEST_TIMEOUT_SECONDS` from `util/bluesky_appview.py` rather than redefining them — real shared facts (the same endpoint, the same external per-call limit, the same timeout knob), not a coincidence worth diverging on. Keeps its own thin `requests.get` call rather than factoring out a shared HTTP client, matching this repo's per-module-owns-its-constants convention for everything *except* these three genuinely-shared facts (`thumbnail_resolver.py` keeps its own thin call too, for its own unrelated fetches).

### `_post_uri` and what gets checked

`_post_uri` converts a stored `source_id` (`ingestion/`'s `{did}/{rkey}` shape, see the [Bluesky Protocol](Bluesky-Protocol) page) into the `at://{did}/app.bsky.feed.post/{rkey}` form `getPosts` takes. `check_posts` then batches those URIs through `getPosts` and marks a post `"excluded"` if *either* `postView.labels` (the post's own current moderation labels — independent of, and redundant with, the real-time listener when that's working) *or* `postView.author.labels` (the author's profile-level self-label, `app.bsky.actor.profile/self`) contains an `ADULT_LABEL_VALUES` match. The second check is a genuinely separate gap this module closes essentially for free — nothing else in the codebase looks at profile-level self-labels, since `getPosts` already returns them alongside everything else in the same response. Same discipline as `quote_resolver.py`: no engagement-count field (`likeCount`/`repostCount`/etc.) is ever read from `postView`.

A URI absent from a successful response maps to `"clean"`, not omitted — there's nothing left to purge (deleted/blocked/never existed), but the caller still needs to mark it checked so `fetch_unchecked_bluesky_posts` stops returning it. This is the one place this module's contract diverges from `quote_resolver.py`'s: a *failed* batch's posts are omitted from the result entirely here too, but because the caller (`pipeline.recheck_moderation()`) re-queries `moderation_checked_at IS NULL` on every throttled tick rather than picking rows up exactly once, an omitted post is naturally retried on the next sweep instead of permanently lost.

## `author_resolver.py`

Resolves a Bluesky post's *own* author display name/avatar — the third module built on this same batched-`getPosts` shape, after `quote_resolver.py` (a quoted post's author) and `moderation_recheck.py` (moderation status). Exists because Jetstream's firehose carries only a post's DID, never profile data, unlike Mastodon's API response which embeds `display_name`/`avatar` for free.

### Why scoped to ranked posts only

Resolving *every* ingested Bluesky post would be too expensive to justify — a 24h production sample found ~56,887 distinct Bluesky authors across ~87,408 ingested posts. Only ~8% of processed Bluesky posts ever get `rank_score IS NOT NULL` (actually clear ranking and become feed-visible) — 3,121 of 38,804 in the sampled window, 2,685 distinct authors — so `infra.db.fetch_bluesky_posts_needing_author_resolution`'s candidate query is scoped to `r.source = 'bluesky' AND p.rank_score IS NOT NULL AND p.author_resolved_at IS NULL`, capturing only that cheaper population: roughly 108 batched `getPosts` calls per 24h window, on par with `quote_resolver.py`'s existing ~120-call baseline, rather than the ~2,276 calls resolving everything would take.

This is also why `resolve_authors()` must run *after* `refresh_rankings()` in `main.py`'s loop, not before — its candidate population depends on `rank_score` already being set by that stage earlier in the same cycle. A post resolved before its first rank_score write would just get re-queried and resolved fine on the next sweep, but running the two in the "wrong" order would silently make every sweep a whole cycle late for no reason.

### Mapping and failure handling

`_map_author` produces the same `{"displayName", "avatarUrl"}` shape `quote_resolver.py`'s `_map_post_view` already produces for a quoted post's author, reused here for a post's own author for internal consistency between the two Bluesky-author-resolution code paths. `None` is a definitive "nothing to report" result (no displayName, no avatar), not a failure — distinct from a post whose batch call itself failed, which is simply absent from `resolve_authors`' returned dict and left for the next sweep to retry (`author_resolved_at` stays `NULL`, so `fetch_bluesky_posts_needing_author_resolution` picks it up again). A URI absent from a *successful* response (deleted/blocked) also maps to `None` — checked, nothing found, not retried forever.

### Storage and the `api/` boundary

`bluesky_author`/`author_resolved_at` (migration `0016`, additive/nullable) hold the result — `bluesky_author` stays `NULL` for Mastodon rows (which read display name/avatar straight from `raw_json` instead, no resolution needed) and for not-yet-swept or genuinely unresolvable Bluesky rows. `infra.db.mark_authors_resolved` can't reuse `mark_moderation_checked`'s shape (one shared `NOW()` written to many ids) since each row here carries its own distinct JSONB value — it's its own chunked multi-row `UPDATE ... FROM (VALUES ...)`, the same pattern `update_rank_scores` already uses.

No `api/src/types.ts` change was needed — the wire shape (`FeedPostAuthor { display_name, avatar_url }`) is already source-agnostic. `api/src/db.ts`'s `fetchFeed` SQL just adds `p.bluesky_author->>'displayName'`/`->>'avatarUrl'` alongside the existing Mastodon columns, and `api/src/author.ts`'s `buildAuthor()` coalesces `mastodon_display_name ?? bluesky_author_display_name` (same for avatar) — exactly one side is ever non-null per row, by source. No `web/` changes needed either: `PostCard.tsx` already renders the name span only when truthy, so it works the moment the API returns non-null values.

### Parameters

- **`AUTHOR_RESOLVE_INTERVAL_SECONDS`** (default `60`) — sweep throttle. Cosmetic, not a safety backstop like `MODERATION_RECHECK_INTERVAL_SECONDS` — no need to chase Bluesky's AppView aggressively for this. See [Configuration](Configuration).
- **`AUTHOR_RESOLVE_BATCH_SIZE`** (default `500`) — max candidates fetched per sweep.
- **`APPVIEW_BASE`** / **`GET_POSTS_MAX_URIS`** / **`APPVIEW_REQUEST_TIMEOUT_SECONDS`** — shared with `quote_resolver.py`/`moderation_recheck.py`, from `util/bluesky_appview.py`. See that module's note above.

## `language_filter.py`

Detects whether a post's own text is confidently non-English, for the posts where a source-reported language tag can't be fully trusted. See CLAUDE.md's Non-English content filtering section and the [Content Policy](Content-Policy) page's Non-English content section for *why* this exists, which posts it runs on, and why a Latin-script Bluesky post under an `en` tag stays exempt — this section only covers the mechanism.

`bluesky_tag_needs_recheck(lang, text)` is the pure-string gate `pipeline.py` uses to decide whether a *tagged* Bluesky post still reaches `is_non_english`: true when `is_english_lang_tag(lang)` is false (primary `langs` value isn't `en`/`en-*`) or `is_predominantly_non_latin(text)` is true. `is_predominantly_non_latin` strips URLs / `@mentions` / `#hashtags`, then counts letters whose Unicode name doesn't start with `LATIN` (so accented Latin — `á`, `ñ`, `ö` — still counts as Latin, and Spanish/German/French text isn't flagged); true when that fraction reaches `LANGUAGE_FILTER_NON_LATIN_RATIO`.

### Load-once-per-process, same shape as sentiment.py

`_get_model` fetches Meta's pretrained `lid.176` model from its stable public CDN on first use, caches it at `tempfile.gettempdir()` so a warm process doesn't re-fetch it, and loads it once — a `_load_failed` gate means a failed load is never retried within the same process. If the model never loads (network failure, etc.), `detect_language` returns `("", 0.0)` for everything and `is_non_english` becomes a permanent no-op for that process's lifetime — the same "best-effort, degrade gracefully rather than crash" shape as `sentiment.py`'s CNN-load-falls-back-to-VADER pattern, except there's no secondary model here to fall back to; the hard-exclude gate itself just stops firing.

### Bypassing FastText.py's own `predict()` wrapper

`detect_language` calls the underlying pybind11 binding's `predict()` directly (`model.f.predict(...)`) instead of going through `fasttext`'s own Python wrapper. That wrapper's final `np.array(probs, copy=False)` conversion raises under numpy>=2.0 (this project's pinned floor) — a known, unfixed issue in the unmaintained `fasttext`/`fasttext-wheel` packages. The underlying binding already returns plain Python `(probability, label)` tuples, so calling it directly avoids numpy for this one call entirely without changing anything about the actual prediction.

### Parameters

- **`LANGUAGE_FILTER_CONFIDENCE_THRESHOLD`** (default `0.3`) — the minimum confidence for `is_non_english` to actually exclude; below this, an inconclusive read is treated as "not enough signal," not "assume non-English." See [Configuration](Configuration).
- **`LANGUAGE_FILTER_NON_LATIN_RATIO`** (default `0.5`) — the fraction of a post's letters that must be non-Latin for `is_predominantly_non_latin` (and so `bluesky_tag_needs_recheck`) to override a self-reported `en` tag.
- **`LANGUAGE_FILTER_FETCH_TIMEOUT_SECONDS`** (default `30`) — timeout for the one-time model download.
- **`MODEL_URL`** — deliberately *not* an env var. It's a version pin baked into code, same treatment `pyproject.toml` gives `en_core_web_sm`'s wheel URL — upgrading the model version is a code change, not a config flip.

## `infra/db.py`

Every Postgres read/write `processing/` does, over a shared connection pool (`DB_POOL_MIN_SIZE`/`DB_POOL_MAX_SIZE`, validated at startup so a misconfigured pair fails fast with a clear message rather than however `psycopg_pool` itself would report it).

**No try/except anywhere in this file, deliberately.** Contrast with `dedup.py`/`bot_filter.py`/`topicality.py`'s Redis calls (each degrades to a documented safe default on failure — see their own wiki pages): a Postgres write here *is* the actual deliverable of most pipeline stages (`upsert_processed_posts`, `update_rank_scores`, `mark_moderation_checked`, `purge_blocked_authors`, etc.), so silently swallowing a write failure would mean a cycle claims success while having done nothing — a more deceptive failure than the crash this file's current behavior produces instead. See CLAUDE.md's Service resilience section.

### `fetch_unprocessed_posts`: two performance-driven decisions

Fetches newest-created-first, not FIFO. Under a deep backlog (ingestion outpacing processing), oldest-first would spend all its time on posts already at the retention edge — they'd get a `rank_score` and be cascade-deleted by `cleanup_old_data()` moments later, before `/feed` could ever serve them. Newest-first guarantees fresh content is always processed first; a post that never gets reached before it ages out was never going to make a useful feed entry anyway (MMR's `recency_decay` would have suppressed it too).

The query uses `WHERE NOT EXISTS (SELECT 1 FROM processed_posts p WHERE p.raw_post_id = r.id)`, not the seemingly-equivalent `LEFT JOIN processed_posts p ON ... WHERE p.id IS NULL`. At real production scale this isn't a stylistic choice: the `LEFT JOIN` form risks `QueryCanceled: statement timeout`, because Postgres's planner can badly misestimate that anti-join's selectivity and pick a full `Parallel Seq Scan + Hash Join + Sort` over both tables instead of walking `raw_posts_created_at_idx` newest-first and stopping at `LIMIT`. `NOT EXISTS` gives the planner a much clearer anti-join signal — confirmed via `EXPLAIN` to correctly pick a `Nested Loop Anti Join` over the same index plus `processed_posts_raw_post_id_key` (index-only), the same result set and `ORDER BY`/`LIMIT`, dramatically cheaper by the planner's own cost estimate. Worth remembering if a future query here ever looks like it should be a `LEFT JOIN ... WHERE NULL` — that shape has a real, specific failure mode at this table's scale.

### Batched writes

`upsert_processed_posts` and `update_rank_scores` both chunk into fixed-size statements (`DB_UPSERT_PROCESSED_POSTS_CHUNK_SIZE`, `DB_RANK_SCORE_UPDATE_CHUNK_SIZE`) rather than either one round trip per row or one unbounded giant statement. One-row-at-a-time would risk a real production crash for `update_rank_scores` specifically — `refresh_rankings` can touch thousands of posts in a single cycle, and even modest per-round-trip latency compounds into minutes at that volume, all inside one process cycle with nothing else able to run. Chunking keeps query size and param count bounded regardless of how large a cycle's batch or the eligible ranking pool grows. `mark_moderation_checked` reuses `DB_RANK_SCORE_UPDATE_CHUNK_SIZE` rather than adding its own constant — same batch class of operation (a chunked `VALUES`-join `UPDATE` touching one column), no reason for a separate tunable.

`upsert_processed_posts` is not a plain multi-row `VALUES` `INSERT`: it's `INSERT INTO processed_posts (…) SELECT … FROM (VALUES …) AS v(…) WHERE EXISTS (SELECT 1 FROM raw_posts r WHERE r.id = v.raw_post_id) ON CONFLICT …`. A `raw_post` can be deleted between `run_cycle` fetching it and this write landing — `ingestion/`'s Bluesky adult-label backstop retroactively deletes a post mid-scoring — and a plain `INSERT` would then FK-violate on `processed_posts_raw_post_id_fkey` and, given this file's no-try/except rule, crash-loop the process (issue #128). The `WHERE EXISTS` drops any such vanished row from the batch atomically: a moderation-deleted post simply gets no `processed_posts` row. `update_rank_scores` is an `UPDATE` keyed by `raw_post_id`, so a since-deleted row just updates nothing — no analogous guard needed.

### `fetch_moderation_lists()`'s cache

`fetch_blocked_authors`, `fetch_suppressed_terms`, and `fetch_suppressed_domains` each load their entire table (all small, moderator-curated) rather than querying per-post — cheaper than a per-post query regardless of cadence. But calling all three fresh on every `run_cycle()` invocation, as this once did, meant three whole-table `SELECT`s on every processing cycle — which under a real backlog can run every few seconds, bounded only by `PROCESSING_BACKLOG_BUFFER_SECONDS` — for tables that only a manual moderator edit ever changes. `fetch_moderation_lists()` combines the three into one cached tuple, refreshed at most every `MODERATION_LISTS_REFRESH_SECONDS` (default 60s, see [Configuration](Configuration)) rather than on every call. A moderator's edit still takes effect with no service restart or code deploy — just within one cache window instead of the very next cycle. See `CLAUDE.md`'s Content moderation section for the moderation policy these tables encode; this is just the fetch shape.

### `fetch_unchecked_bluesky_posts`

Feeds `pipeline.recheck_moderation()`: `WHERE r.source = 'bluesky' AND p.moderation_checked_at IS NULL`, newest-created-first (same reasoning as `fetch_unprocessed_posts` above — a post that ages out before ever being swept was never going to be useful to sweep). No time window needed on top of the `IS NULL` check — `moderation_checked_at` is set exactly once and never re-derived, the same contract `quote_content`/`generated_thumbnail_url` already follow, so a row leaving this result set is permanent, not a matter of falling outside some rolling window.

### `fetch_cluster_candidates`: promoted columns over JSON extraction

Coordinated-bot-network detection: a full-table aggregate over `raw_posts`, structurally different from every other per-post read in this module and deliberately called on a much slower cadence than a normal cycle (`NETWORK_DETECTION_INTERVAL_SECONDS`, see `infra/network_detector.py`). Clusters Mastodon accounts by home domain (the part of `author_id` after `@`) whose *real* account-creation date falls within a tight span, with a volume floor so a handful of low-activity accounts on a big shared instance never gets flagged.

Reads `mastodon_account_created_at` — a real column, populated at ingestion time from Mastodon's own `account.created_at` — rather than extracting `raw_json->'account'->>'created_at'` at query time: that JSON-path extraction across the full Mastodon population would time out in production. Promoting a frequently-queried field out of `raw_json` into a real column is the same pattern `text`/`lang`/`author_id` already follow, not a one-off workaround. Deliberately not "when we first saw a post from them" — that's retention-windowed and would look artificially clustered for every account regardless of true age.

`upsert_flagged_clusters`'s `ON CONFLICT` clause deliberately never touches `dismissed_at` — a moderator's dismissal of a false positive survives a later refresh (the cluster's counts still update) rather than silently re-appearing every run.

### Parameters

- **`DB_POOL_MIN_SIZE`** / **`DB_POOL_MAX_SIZE`** (default `1` / `5`) — connection pool bounds. `DB_POOL_MIN_SIZE` must not exceed `DB_POOL_MAX_SIZE` (validated at startup).
- **`DB_UPSERT_PROCESSED_POSTS_CHUNK_SIZE`** (default `500`) / **`DB_RANK_SCORE_UPDATE_CHUNK_SIZE`** (default `1000`) — batched-write chunk sizes; see [Configuration](Configuration).

## `infra/redis_guard.py`

Proactive Redis-capacity guard, called once per cycle (`pipeline.py`'s `enforce_redis_capacity()`, from `main.py`) before that cycle's dedup/bot-filter/topicality writes land. See `CLAUDE.md`'s Redis capacity section for the incident that motivated this and the full list of what gets cleared and why — this section only covers the mechanism.

### Why the real config values live in `config.py`, not here

`enforce(max_bytes, soft_limit_ratio)` takes both as parameters, with `DEFAULT_MAX_BYTES`/`DEFAULT_SOFT_LIMIT_RATIO` module constants as fallbacks for a bare call (tests, a REPL). In production, `pipeline.py`'s `enforce_redis_capacity()` always calls `redis_guard.enforce(config.REDIS_MAX_BYTES, config.REDIS_SOFT_LIMIT_RATIO)` explicitly — both values are operator-configured facts (the self-hosted instance's own byte cap, and how close to it is safe) that can change independently of a deploy, threaded through from `config.py` rather than each living as a separate, redundant env var local to this module.

### The soft-limit check and what gets cleared

`enforce` estimates current usage via `estimate_used_memory_bytes()` and logs the ratio every cycle for visibility. Once usage crosses `soft_limit_ratio` of `max_bytes`, it clears `EXPENDABLE_KEY_PATTERNS` — a short, deliberately curated list (`burst:entity:*`, `cluster:*:authors`), not a simple tunable, since the wrong pattern here is a correctness risk, not just a tuning miss. Dedup's own state (`lsh:band:*`, `mh:*`, `dedup:cluster:*`) is never touched: silently losing it would let duplicate content back into the feed unnoticed, a worse failure mode than the loud crash this guard exists to prevent in the first place.

`clear_expendable_data` walks each pattern with a paginated `SCAN`/`DELETE` (`_scan_delete`, bounded by `REDIS_GUARD_SCAN_COUNT`'s `COUNT` hint) rather than `KEYS` — `SCAN` doesn't block Redis while it runs, which matters on an instance already near its capacity limit.

### `estimate_used_memory_bytes()` — why it doesn't just read `INFO memory`

`INFO memory`'s `used_memory` field is deliberately not used — untested against the self-hosted instance's own reporting, so trusting it is optional future work rather than assumed. `DBSIZE` and `MEMORY USAGE <key>` are the values this instead relies on, so `estimate_used_memory_bytes()` computes `DBSIZE * (a fresh sampled average of real MEMORY USAGE reads across up to REDIS_GUARD_MEMORY_SAMPLE_SIZE keys from one unfiltered SCAN batch)`. Never a hardcoded bytes-per-key constant — the key-size mix (`mh:*`'s ~700-byte MinHash signatures dominate per `CLAUDE.md`'s Redis capacity section, but `lsh:band:*`/`dedup:cluster:*`/`dedup:url:*`/`botvel:*`/`cluster:*:authors`/`tmpl:*`/`burst:entity:*` all coexist at very different sizes) can drift as traffic composition or dedup config changes, and a stale manual constant risks degrading silently the same way `INFO memory` did. `dbsize == 0` short-circuits to `0` directly (nothing to sample); an empty sample despite `dbsize > 0` returns `None` (unknown, not "zero used") rather than risk a false-negative read. The `MEMORY USAGE` calls for the whole sample are pipelined into one round trip, not one call per key — same discipline as `dedup.py`/`bot_filter.py`/`topicality.py` — which is what keeps a large sample cheap enough to run every cycle.

A small sample size risks badly undercounting the true average on a skewed keyspace: `lsh:band:*` alone can outnumber `mh:*` 5.6:1 (611,301 vs. 109,114 keys, in one measured snapshot), and both are a small minority of the full keyspace once the smaller counter-type keys are counted — a random 100-key sample can easily draw few or no `mh:*` keys (the heaviest payload type). `REDIS_GUARD_MEMORY_SAMPLE_SIZE` defaults to `2000` for this reason; `REDIS_SOFT_LIMIT_RATIO` (`0.70`) carries margin against whatever sampling error remains at that size.

### Parameters

- **`REDIS_MAX_BYTES`** (default `1073741824` = 1GB) — lives in `config.py`. Must be greater than 0 (validated at startup — it's a divisor in the usage-ratio calculation).
- **`REDIS_SOFT_LIMIT_RATIO`** (default `0.70`) — also `config.py`, same cross-module reasoning as `REDIS_MAX_BYTES`.
- **`REDIS_GUARD_SCAN_COUNT`** (default `500`) — local to this module; the `SCAN` `COUNT` hint used by `clear_expendable_data`.
- **`REDIS_GUARD_MEMORY_SAMPLE_SIZE`** (default `2000`) — local to this module; how many keys `estimate_used_memory_bytes()` samples per check.
- **`REDIS_GUARD_INTERVAL_SECONDS`** (default `30`) — read directly in `main.py`, not this module; how often the main loop calls `enforce_redis_capacity()` at all.

## `infra/heartbeat.py`

A single `ping(url)` function — fire-and-forget `GET` to a dead-man's-switch monitor (e.g. Healthchecks.io), swallowing any failure. See `CLAUDE.md`'s Monitoring & observability section for *why* it's called where it's called (specifically: after every stage of a cycle completes without raising, deliberately outside any try/except, since an unhandled exception crashing the process before that line *is* the missed-ping signal the monitor needs to see) — that reasoning doesn't belong here, the function itself has nothing more to it. `main.py` calls `degradation.record_cycle_success()` at this exact same point, immediately before `ping()` — `ping()` itself is a pure binary alive/dead signal; degradation visibility is a separate concern, covered below.

### Parameters

- **`HEARTBEAT_PING_TIMEOUT_SECONDS`** (default `5`) — HTTP timeout for the ping request.

## `infra/degradation.py`

In-memory, process-local "what's degraded right now" state — not a durable log, cleared on restart by design, since it answers "is anything degraded currently," not "what degraded historically" (that's what logs are for). `record(subsystem, message)` is called from a Redis call site's except block instead of a bare `logger.warning` — it still logs (nothing lost), but also makes the failure readable by `infra/status_server.py` without waiting for someone to go looking through logs first. `clear(subsystem)` is called on a subsequent successful call to the same subsystem, so a resolved outage doesn't stay reported as degraded forever. `record_cycle_success()` is called from `main.py` at the exact same point as `heartbeat.ping()` (see below) — the status endpoint's "not degraded" case means "not degraded since this cycle," not just "never degraded since process start."

`cycle_staleness_message(threshold_seconds, started_at, now=None)` is the pure helper `status_server.py` uses to turn a *stale* last-successful-cycle into a degradation signal — a loop that wedged (a stage hanging with no timeout) never reaches `record_cycle_success()` yet never raises either, so it's invisible to both the heartbeat and `snapshot()`. It returns a human string (`"no successful cycle in 22m"`) once the last success — or `started_at`, before any cycle has completed, which gives a fresh deploy a grace window — is older than the threshold.

## `infra/status_server.py`

A `ThreadingHTTPServer` started in a background daemon thread from `main.py` (right after `config.validate()`, before entering the loop) so it never blocks the loop itself and never prevents process shutdown on its own. Not started in `--once` mode — a one-shot CLI run has nothing worth serving status for. Python's built-in `http.server`, not a new framework dependency, for one static route.

Serves `GET /health` with `degradation.snapshot()`, `degradation.last_cycle_success_at()`, `sentiment.SENTIMENT_METHOD`/`SENTIMENT_MODEL_LOADED_VERSION` and `category_model.CATEGORY_METHOD`/`CATEGORY_MODEL_LOADED_VERSION` (the resolved R2 version string, held as a module global alongside the method name so it's readable after `load_model()` returns), and a `config` block of public/safe values (`REDIS_MAX_BYTES`, `REDIS_SOFT_LIMIT_RATIO`, `r2_configured()`, the cadence intervals from `main.py`'s argparse defaults). Never exposes anything from `config.py`'s secrets list, including `HEARTBEAT_URL_PROCESSING` — not a credential in the traditional sense, but an unguessable bearer-token-style URL that would let anyone spoof this service's own dead-man's-switch ping if leaked. See CLAUDE.md's Service resilience section — this is explicitly a fast first-look, not a log replacement.

The top-level `status` field is `"degraded"` when `snapshot()` is non-empty **or** `cycle_staleness_message` fires (against `STATUS_STALE_CYCLE_SECONDS`, default 900) — the stale-cycle case adds a synthetic `degraded.cycle` entry so a reader scans one place. `GET /health` always returns HTTP `200` (it's Railway's deploy-time `healthcheckPath` for this service; a degraded process is still deliberately running and must not fail its own deploy). A sibling `GET /health/strict` serves the identical body but with HTTP `503` when `status` is `"degraded"` — this is what the production Better Stack monitor watches, so degradation pages without the monitor having to parse the body. **`/health/strict` is monitoring-only — never set it as a `healthcheckPath`.** The body is emitted as compact JSON (`separators=(",", ":")`) so it's byte-compatible with `ingestion/`'s `JSON.stringify` output on the `"status":"..."` marker — one monitor keyword assertion (`"status":"ok"`) covers both services.

## `infra/model_store.py`

See `CLAUDE.md`'s R2 sentiment-model registry paragraph for the versioning scheme itself (immutable `<prefix>/<version>/` artifacts, one atomically-flippable `<prefix>/latest.json` pointer) and why it's the reference pattern to extend rather than fork. The one mechanism worth calling out here: `ModelStore` is a `Protocol`, not a base class `R2ModelStore` inherits from — `sentiment.py`/`category_model.py`'s `load_model(store: ModelStore | None = None)` functions take one as an optional parameter, so tests substitute a fake store (see `test_model_store.py`'s `FakeS3Client`) without touching R2 or boto3 at all, while production code just omits the argument and gets a real `R2ModelStore`.

No tunable constants live in this module — R2 credentials (`R2_ACCOUNT_ID` etc.) are already in `config.py`, and there's no local timeout/retry knob to expose (boto3's own client defaults apply).

## `infra/network_detector.py`

Coordinated-bot-network detection: surfaces candidate clusters for a moderator to review, never auto-blocks anything — same human-decided precedent as the `blocked_authors` moderation blocklist. Called on a much slower cadence than a normal cycle (`NETWORK_DETECTION_INTERVAL_SECONDS`, see [Configuration](Configuration)), since `db.fetch_cluster_candidates` is a full-table aggregate, structurally heavier than any per-post check.

### Why account-creation-date clustering, not just "many accounts, one domain"

The obvious-looking signal — many accounts sharing a Mastodon home domain — doesn't work on its own: large legitimate instances and bridge domains (a single popular instance, or Bridgy Fed's bridge domain used by thousands of individually-bridged real Bluesky users) can each have several thousand distinct posting accounts on one domain, which would trip any bare "N+ accounts, one domain" rule on completely ordinary traffic. The actual distinguishing signal this module uses instead: many same-domain accounts whose *real* Mastodon account-creation dates cluster tightly — a sudden batch of new accounts, not "when we first saw a post from them" (which is retention-windowed and would look artificially clustered for every account regardless of true age; see [infra/db.py](Pipeline-Internals#infradbpy)'s `mastodon_account_created_at` promoted-column note).

`detect_clusters`/`record_clusters` surface this kind of pattern automatically rather than relying on a moderator noticing one suspicious post and manually investigating to find the rest. The detection thresholds below aren't calibrated against a confirmed real case — treat them as starting points (see Parameters below).

### Parameters

**Starting points, not empirically tuned** — treat any value, default or otherwise, as unvalidated until this has run against real data for a while.

- **`NETWORK_DETECTOR_MIN_CLUSTER_ACCOUNTS`** (default `5`) — minimum distinct accounts on one home domain to be a candidate cluster.
- **`NETWORK_DETECTOR_MAX_ACCOUNT_CREATION_SPAN_DAYS`** (default `14`) — how tightly those accounts' creation dates must cluster.
- **`NETWORK_DETECTOR_MIN_CLUSTER_POST_COUNT`** (default `50`) — volume floor, so a handful of low-activity accounts on a big shared instance never gets flagged.

## `infra/redis_client.py`

A lazy singleton wrapper around `upstash_redis.Redis` (`get_client()`), constructed once per process from `config.UPSTASH_REDIS_REST_URL`/`UPSTASH_REDIS_REST_TOKEN`. Nothing else to it — no tunables, no retry/backoff logic of its own.

## How this evolves

This page describes the code as it actually reads today, not a permanent contract — thresholds, stage order, and even which stages exist will keep shifting as the pipeline matures. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
