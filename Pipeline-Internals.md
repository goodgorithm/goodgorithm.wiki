# Pipeline internals

A deeper, implementation-level companion to the [Algorithm](Algorithm) page. That page is the *what and why* for a general reader; this page is the *how, precisely* — the actual function-by-function structure of `processing/`'s pipeline, and the ordering/architectural reasoning behind it, for anyone about to modify it. One `##` section per source file, filled in as each goes through the [module-by-module refactor](https://github.com/goodgorithm/goodgorithm/issues/45) currently underway — a couple have already grown enough to earn their own page: see [Deduplication](Deduplication) and [Bot Filter](Bot-Filter).

Feature-level policy reasoning — why a hashtag gets excluded, why a language gets filtered, why a category exists — stays on the [Content Policy](Content-Policy) page and in the repo's `CLAUDE.md`. This page only covers how the code itself is put together, not the policy behind any individual check.

## `pipeline.py`

### `run_cycle(batch_size)`

The main per-cycle entrypoint, called once per iteration of `main.py`'s loop.

#### 1. Fetch

Pulls up to `batch_size` unprocessed posts from `raw_posts`, newest-created-first, not FIFO. Under a deep backlog, oldest-first would spend all its time on posts already at the retention edge — ones that would get a `rank_score` and be cascade-deleted moments later, never actually reachable through `/feed`. Newest-first guarantees fresh content is always processed first.

#### 2. Hard-exclude checks, in order

Four checks run per post, chained as `elif` branches so a post stops at its first match. The order is cheapest/most-likely-to-match first:

1. **Moderation blocklist** — an O(1) set lookup against `blocked_authors`, loaded whole once per cycle.
2. **Content filter** — hashtag/self-label/spoiler-text matching (see [Content Policy](Content-Policy)).
3. **Language filter** — the expensive part (fastText inference) only runs if a cheap boolean gate (`post.lang is None or post.source == "mastodon"`) already passed; see [Content Policy](Content-Policy) for why Bluesky's self-tagged posts are deliberately excluded from this re-check.
4. **Context-dependency** — the one platform-differentiated check: a reply or a Mastodon quote-inline post either gets excluded outright or kept with a devalue multiplier. Classified once here, not re-derived later, so an "exclude" verdict skips the rest of this loop immediately and a "devalue" verdict's multiplier can flow straight into `RankablePost` further down without re-parsing `raw_json`.

A post excluded by any of these never gets a `processed_posts` row at all — no dedup/bot-filter/topicality compute is spent on content that's about to be deleted anyway.

#### 3. Score the survivors

Dedup, bot filter, and topicality all run over `kept_posts` as a batch. Not because they share a call — each has its own reason to want batch context: dedup needs it so posts within the same batch can match each other, not just posts from prior cycles; topicality's TF-IDF fit is per-batch (within-batch term rarity), not per-post.

#### 4. Quote and thumbnail resolution

Both follow the same shape: build a `{post_id: url_or_uri}` map first, collect the *distinct* non-null values, resolve those in one batched/deduped pass, then look the results back up per post when assembling each row. `extract_quote_uri`/`extract_link_needing_thumbnail` return `None` for the large majority of posts (no quote embed, no missing thumbnail), so in practice this is a handful of AppView calls or page fetches per cycle — not one per post.

#### 5. Per-post scoring loop

For each surviving post: bot score, sentiment score, and `base_score` (`positivity × topicality × recency_decay × context_penalty` — see the [Algorithm](Algorithm) page's Base score section) get computed, plus category. Category is deliberately kept outside `RankablePost`/`ranking.py` — a post-hoc filter on the existing score, not a ranking input (see `CLAUDE.md`'s Category taxonomy section). The resolved quote/thumbnail content from step 4 joins the row here too.

#### 6. Upsert and return

Writes are batched into chunks (`db.upsert_processed_posts`), not one round trip per post. The function returns the *pre-filter* post count, not the count actually scored — `main.py`'s backlog-aware sleep needs to know "did this cycle do work at all," and a cycle that excluded every single post it fetched should still count as work, not as an idle cycle.

### `refresh_rankings()`

Re-runs MMR over the full eligible window (see the [Algorithm](Algorithm) page's Ranking section), on its own throttle independent of `run_cycle` (`REFRESH_RANKINGS_INTERVAL_SECONDS`, see [Configuration](Configuration)). It has to run even on a cycle with zero new posts — the eligible window's *membership* shifts on its own as posts age past `MMR_WINDOW_HOURS`, which changes every remaining post's diversity trade-offs, not just a newly-arrived post's.

### `enforce_redis_capacity()`

Thin wrapper around `redis_guard.enforce()` (see [Configuration](Configuration)). Called before `run_cycle` specifically so headroom is already reclaimed, if needed, before that cycle's dedup/bot-filter/topicality writes land — not discovered mid-write.

### `purge_blocked_authors()`

The retroactive half of the moderation blocklist. `run_cycle`'s per-post check only stops *future* posts from a newly-blocklisted author; this deletes anything of theirs already sitting in `raw_posts` (`processed_posts` cascades), so a block takes effect on already-ingested posts within one cycle rather than waiting for retention to age them out.

### `cleanup_old_data()`

Deletes `raw_posts` past the retention cutoff every single cycle — safe to run unconditionally since the delete is indexed and typically matches nothing once the initial backlog is cleared. See `CLAUDE.md`'s Data retention section for the retention window itself, and why `ranking.py`'s `MMR_WINDOW_HOURS` is left looking inconsistent with it on purpose.

### `PIPELINE_VERSION`

Recorded on every upserted row. See `CLAUDE.md`'s Versioning & migration section for what it's for and exactly when to bump it.

## `content_filter.py`

Three independent hard-exclude checks, combined by `is_content_excluded` — cheapest first, so the more expensive regex-per-term check runs last and only when the first two haven't already excluded the post. See the [Content Policy](Content-Policy) page for the policy behind what gets excluded and why; this section only covers the mechanism.

### `suppressed_terms` vs `ADULT_LABEL_VALUES`

Two different exclusion vocabularies, deliberately not unified into one:

- **`suppressed_terms`** — a moderator-curated Postgres table, loaded fresh once per processing cycle (`db.fetch_suppressed_terms()`), not a module constant. A moderator can add or remove a term without a code change or redeploy. Checked against post-body hashtags (`has_excluded_hashtag`) and Mastodon's `spoiler_text` field (`has_excluded_spoiler_text`).
- **`ADULT_LABEL_VALUES`** — Bluesky's own global label vocabulary (`com.atproto.label.defs`), not something a moderator curates. Sourced from `config.BLUESKY_ADULT_LABEL_VALUES` — the same env var name `ingestion/`'s `blueskyLabels.ts` reads, own copy, not automatically kept in sync (Railway doesn't share env vars across services). See the [Bluesky Protocol](Bluesky-Protocol) page's Moderation labels section and the [Configuration](Configuration) page's `BLUESKY_ADULT_LABEL_VALUES` entry.

### Hashtag vs. spoiler-text matching

Both are self-tags a poster applies to their own content, but matched differently because of how each is actually formatted:

- **Hashtags** (`has_excluded_hashtag`) — extracted via regex, then checked by exact (case-insensitive) match against `suppressed_terms`.
- **Mastodon spoiler text** (`has_excluded_spoiler_text`) — a free-text content-warning field (e.g. `"NSFW"`, `"cw: nsfw"`), not hashtag-formatted, so this matches `suppressed_terms` as whole words within that free text instead — a bare substring check would wrongly match something like "nsfwoosh." Bluesky's `raw_json` has no `spoiler_text` key at all, so this is always a no-op there; `has_excluded_self_label` is Bluesky's equivalent path.

### Bluesky self-labels

`extract_self_label_values` reads `record.labels.values[].val` defensively — Jetstream relays whatever a client sent with no schema validation of its own, so every level of this structure is checked before trusting it, the same defensiveness `api/`'s embed parsing applies to untrusted `raw_json`. Mastodon rows have no `commit` key at all, so this naturally — not as a special case — returns an empty list for them.

### Quoted posts

`quote_resolver.py` runs a quoted post's own text through `is_content_excluded` too, with the same `suppressed_terms` set — a quoted post carries its own moderation status independent of the post quoting it (see the [Content Policy](Content-Policy) page).

## How this evolves

This page describes the code as it actually reads today, not a permanent contract — thresholds, stage order, and even which stages exist will keep shifting as the pipeline matures. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
