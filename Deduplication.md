# Deduplication

Runs after the political and quality hard-excludes have cleared the batch (see [Pipeline Internals](Pipeline-Internals)), catching near-duplicate posts (crossposts, syndicated stories, templated bot content) before they'd otherwise dilute the feed or get scored twice. Implementation lives in `processing/src/pipeline_stages/dedup.py`. This page explains the algorithm itself in some depth — MinHash and LSH aren't as universally familiar as, say, a hash table, so this isn't just an API reference.

## The problem

Comparing every incoming post against every other recently-seen post, pair by pair, is O(n²) — thousands of posts a cycle means millions of comparisons, each itself real work. This project needs something that scales roughly linearly instead.

## Similarity, defined as shingle overlap

Two crossposts of the same story are rarely byte-identical — an added hashtag, an appended link, a different signoff, an emoji. Treating a post's text as a *set* of overlapping word chunks ("shingles" — `DEDUP_SHINGLE_SIZE` consecutive words, 4 by default) rather than as an exact string catches this: two texts sharing most of their shingles are very likely saying the same thing, even with minor edge differences. Similarity between two shingle sets is measured as **Jaccard similarity** — the size of their intersection divided by the size of their union. 1.0 means identical shingle sets; 0.0 means no overlap.

## MinHash: approximating Jaccard with a small, fixed-size signature

Computing exact Jaccard similarity for one pair of shingle sets is cheap. Computing it for every pair among thousands of posts is not — and the shingle sets themselves can each have dozens of members, making even one comparison non-trivial. **MinHash** sidesteps this by approximating Jaccard similarity with a small, fixed-size "signature" per document that's cheap to compare, regardless of how large the underlying set was:

1. Take `DEDUP_NUM_PERM` different hash functions (128 by default).
2. For each hash function, hash every shingle in the document and keep only the *minimum* resulting value.
3. The result — one minimum value per hash function — is a signature of exactly `DEDUP_NUM_PERM` numbers, no matter how many shingles the document actually had.

The property that makes this work: **the probability that two documents' MinHash signatures agree at any given position is exactly equal to the Jaccard similarity of their underlying shingle sets.** So counting matching positions between two fixed-size signatures gives an unbiased estimate of set similarity, without ever comparing the original sets directly.

## LSH: turning "compare against everyone" into "look up a bucket"

A 128-number signature is much cheaper to compare than a full shingle set, but comparing every new post's signature against every *other* post's signature is still one comparison per pair — still O(n²), just with a smaller constant. **Locality-Sensitive Hashing (LSH)** fixes this the same way a hash table turns "search every element" into "look up the right bucket":

- Split each signature into `DEDUP_NUM_BANDS` bands (16 by default) of `ROWS_PER_BAND` consecutive signature values each. `ROWS_PER_BAND` is *derived* — `DEDUP_NUM_PERM / DEDUP_NUM_BANDS` (8, with the current defaults) — not an independent setting; see below for why it's the number that actually matters.
- Hash each band's values together, and store the post's ID in a Redis set keyed by `{band index}:{band hash}`.
- Two posts only become *candidates* for a real comparison if they land in the same band-hash bucket for at least one band.

This is what makes candidate lookup a handful of Redis `SMEMBERS` calls instead of a scan over every recently-seen post — and why LSH banding is a *candidate filter*, not the final decision.

### Why `ROWS_PER_BAND` matters more than `DEDUP_NUM_BANDS` alone

For two signatures with true similarity `s`, the probability that a specific band's *entire* row range matches is `s ^ ROWS_PER_BAND` (each row matches independently with probability `s`). The probability they become candidates via *at least one* of `DEDUP_NUM_BANDS` bands is:

```
1 - (1 - s^ROWS_PER_BAND) ^ DEDUP_NUM_BANDS
```

This is an S-shaped curve in `s` — and `ROWS_PER_BAND` controls how *sharp* that curve is, exponentially, since `s^ROWS_PER_BAND` decays exponentially in `ROWS_PER_BAND` for any `s < 1`. A smaller `ROWS_PER_BAND` makes candidacy easier to trigger (looser — catches more true near-duplicates, but produces more false candidates that the exact Jaccard check below has to filter back out); a larger `ROWS_PER_BAND` makes it stricter (fewer false candidates, but a real near-duplicate pair can more easily match on zero bands and never get compared at all). Because `DEDUP_NUM_PERM` and `DEDUP_NUM_BANDS` together fully determine `ROWS_PER_BAND`, and `ROWS_PER_BAND` is what actually governs this sensitivity, changing `DEDUP_NUM_BANDS` alone (with `DEDUP_NUM_PERM` fixed) has a much larger effect on real-world recall than the band count by itself would suggest.

## From candidate to confirmed duplicate

LSH banding only narrows down *candidates*. The actual decision uses the full MinHash-estimated Jaccard similarity against `DEDUP_JACCARD_THRESHOLD` (0.7 by default) — this is the precision gate; LSH is purely the scaling mechanism that gets a manageable candidate set cheaply. The first post seen for a given piece of content is canonical; later confirmed matches join its cluster as non-canonical. Only canonical posts are eligible for ranking (see the [Algorithm](Algorithm) page).

## Short texts: bigram shingling

A `DEDUP_SHINGLE_SIZE`-word window is too coarse for very short posts. A word at position `i` in an `n`-word text sits inside up to `min(k, n-k+1)` of the `k`-word windows; once `n ≤ 2k-1`, that is *every* window, so a single differing token — one emoji, a stray `*`, a swapped hashtag — appears in all of one post's shingles and none of the other's, forcing Jaccard to exactly 0. `"The Good Life 🫧🌤️☁ #FrankSinatra"` and `"The Good Life ✨ #FrankSinatra <link>"` (7 normalized words each, differing at one token) score 0.000 under 4-word shingles and are collapsed by nothing, even though `extract_dedup_url` resolves both to the same URL.

`compute_minhash` handles this by shingling into **bigrams** instead of `DEDUP_SHINGLE_SIZE`-grams whenever the normalized text has `DEDUP_SHORT_TEXT_MAX_WORDS` words or fewer (`2 * DEDUP_SHINGLE_SIZE` = 8 by default — at `n = 2k` a two-edit difference still blankets every window, so the bound is `≤ 2k`). The pair above then scores ≈ 0.5, which clears the shared-URL bar. `shingles()` itself is unchanged and always produces `k`-grams; only the MinHash feed (`_minhash_shingles`) switches window size. `DEDUP_SHORT_TEXT_MAX_WORDS` is derived from `DEDUP_SHINGLE_SIZE` rather than being its own knob — the fragility is entirely a function of `k`.

Bigrams push short-text similarity up across the board, so this deliberately leans on the shared-URL candidate path below: a recovered ≈ 0.5 clears the 0.2 URL bar but not the 0.7 text bar, so a bare short near-duplicate with no corroborating URL still stays in its own cluster. Unaffected: any text over 8 words (the 0.773-Jaccard validation pair among them), and 0-to-1-word or empty-after-normalization posts, which shingle to a single whole-text token (or nothing) exactly as before — two such posts already collapse into one cluster.

## A second candidate path: shared URL, lower threshold

LSH banding finds candidates from shingle overlap alone — it has no way to catch two posts about the *same underlying article* whose surrounding text differs enough (a different hashtag set, a different attribution tail) to fall short of `DEDUP_JACCARD_THRESHOLD` on Jaccard similarity, even though they're clearly the same content — e.g. one recipe article syndicated by several Flipboard-bridge "persona" accounts, each appending Flipboard's own free-text `"Posted into <board name>"` attribution. Cross-persona Jaccard for such reposts runs ~0.25–0.56, under the 0.7 text bar, so without the shared URL path each persona lands in its own cluster and can surface independently in `/feed`.

`extract_dedup_url` pulls a normalized source URL out of each post — preferring the platform's own structured embed (Bluesky's `embed.external.uri`, Mastodon's `card.url`) over a raw-text regex match, but falling back to text since Mastodon's `card` is generated asynchronously and is frequently still empty at ingestion time. Query string and fragment are stripped before comparison (tracking params like `utm_source` must not affect matching), and bare-domain URLs (no path) are rejected — a generic homepage link shared by many unrelated posts shouldn't become a dedup signal.

Two posts sharing a normalized URL become *candidates* the same way an LSH band match does (a `dedup:url:{sha1(url)}` Redis set, same shape as `lsh:band:*`) — but the confirmation bar is `DEDUP_URL_JACCARD_THRESHOLD` (0.2 by default), well below `DEDUP_JACCARD_THRESHOLD`, since the matching URL is itself strong corroborating evidence that a lower text-similarity bar is safe to apply. A candidate reachable through *both* an LSH band and a URL match gets the lower threshold. The URL lookup is pipelined together with the band lookups — see "Redis round trips per cycle" below.

**Why 0.2, and not something else — the empirical basis:** genuinely independent human commentary sharing the same article link (checked against a real news story shared with an opinion take, a different summary, a one-line reaction, and a long human-curated quote-block) topped out at **0.062** Jaccard — essentially zero. Real cross-persona/cross-bot duplicates (checked against two independent live syndication networks, the Flipboard recipe case above and a separate HackerNews-bot network reposting the same GitHub link) ranged from **0.29 to 0.66**. `0.2` sits in the middle of that gap with margin on both sides. One of the HackerNews-bot personas (`ngate`) adds heavy sarcastic editorializing to the same headline+link — its Jaccard against the more templated personas was **0.078**, correctly staying below the gate and in its own cluster, a useful real-world confirmation that the two-tier design doesn't just work on the cases it was tuned against.

Treat this threshold with the same caution as the LSH parameters below — empirically-validated against real cases at time of writing, unvalidated if changed without re-checking the same way.

## Parameters

All six below are environment-configurable; the defaults are an empirically-validated configuration (they correctly catch a real near-duplicate pair at 0.773 Jaccard that a coarser `ROWS_PER_BAND` misses). **Treat any change as unvalidated until re-checked against real near-duplicate pairs** — the same caution the [Configuration](Configuration) page gives `BLUESKY_SAMPLE_RATE`.

- **`DEDUP_NUM_PERM`** (default `128`) — MinHash signature length. More permutations means a more accurate Jaccard estimate, at the cost of a bigger signature (more Redis bytes, more CPU per post), and it constrains which `DEDUP_NUM_BANDS` values are valid (see below).
- **`DEDUP_NUM_BANDS`** (default `16`) — how many LSH bands the signature splits into. Must evenly divide `DEDUP_NUM_PERM` — validated at startup, raising immediately rather than silently dropping the signature's leftover rows from banding if it doesn't. `ROWS_PER_BAND` (derived, currently 8) is the number that actually governs match sensitivity — see above.
- **`DEDUP_SHINGLE_SIZE`** (default `4`) — the word-window size shingles are built from. Smaller catches shorter near-duplicate overlaps but produces noisier, less-distinctive shingles; larger is more distinctive but can miss near-duplicates whose only differences fall within a single shingle's width. Texts of `2 * DEDUP_SHINGLE_SIZE` words or fewer are shingled into bigrams regardless — see "Short texts: bigram shingling" above.
- **`DEDUP_JACCARD_THRESHOLD`** (default `0.7`) — the confirmation threshold applied to the full MinHash-estimated Jaccard, once LSH has already produced a candidate.
- **`DEDUP_URL_JACCARD_THRESHOLD`** (default `0.2`) — the lower confirmation threshold applied only to candidates reached via a shared normalized source URL, not an LSH band match. See "A second candidate path" above for the empirical basis.
- **`DEDUP_BAND_TTL_SECONDS`** (default `86400` = 24h) — how long LSH band membership, URL-index membership, MinHash signatures, and cluster mappings live in Redis. Should match `processing/`'s data-retention window (`RETENTION_HOURS`, see [Configuration](Configuration)) — no point deduplicating against a post whose row is already gone from Postgres, and if this value ever ends up *shorter* than actual retention, a still-live post could silently lose its dedup eligibility before it's actually deleted, letting a real near-duplicate back into the feed uncaught. `pipeline.py` checks `DEDUP_BAND_TTL_SECONDS >= RETENTION_HOURS * 3600` at startup and refuses to start otherwise — this isn't just a "keep them in sync" convention to remember, it's enforced.

## Redis state

Four key patterns, all TTL'd:
- `lsh:band:{band}:{hash}` — a Redis SET of post IDs sharing that band's hash, the candidate-lookup structure.
- `dedup:url:{sha1(url)}` — a Redis SET of post IDs sharing that normalized source URL, the second candidate-lookup structure (see "A second candidate path" above). Only written when a post has an extractable URL.
- `mh:{post_id}` — the post's serialized MinHash signature, base64 of the raw `uint32` bytes rather than a comma-separated decimal string (roughly half the size — this is the largest single per-key payload written on every processed post; see the [Configuration](Configuration) page's Redis capacity section).
- `dedup:cluster:{post_id}` — which cluster this post belongs to.

Every write in `record_batch()` uses `EXPIRE ... NX` (only sets a TTL on a key's first write), not a rolling TTL — the same fixed-window reasoning as [Bot Filter](Bot-Filter)'s self-duplication set: a "hot" band that keeps gaining new members (a widely-copied post or meme) shouldn't have its TTL pushed forward indefinitely.

`deserialize_minhash` treats any signature that isn't decodable, or isn't exactly `DEDUP_NUM_PERM * 4` bytes, as "no usable signature" rather than raising — the template this project uses for a Redis-stored binary format changing across a deploy (an old-format or wrong-length signature naturally ages out within `DEDUP_BAND_TTL_SECONDS` of the change), so one stale candidate can't crash the whole cycle.

### Redis round trips per cycle

`RedisDedupIndex` is a batch interface: `dedup_posts` touches Redis a small fixed number of times per cycle, not once per post.

1. `find_candidates_batch` — every post's band `SMEMBERS` and URL `SMEMBERS`, pipelined into one round trip.
2. `get_signatures` — one `GET` pipeline for the whole prior-cycle candidate union.
3. `get_clusters` — one `GET` pipeline for every prior-cycle post that a Jaccard check confirmed.
4. `record_batch` — one pipeline writing the whole cycle's band/URL membership, `mh:*` signatures and `dedup:cluster:*` mappings.

Ordering still matters — a post can be a near-duplicate of an *earlier post in the same cycle's batch*, not just of a prior cycle. Between the prefetch (steps 1–2) and the write-back (step 4), `dedup_posts` runs two in-order passes over the batch carrying an in-memory overlay of the band membership, signatures and cluster assignments earlier posts in the batch contributed, checked alongside the prefetched prior-cycle state. A post's cluster is assigned from that combined view.

### Degrading on a Redis outage

`RedisDedupIndex`'s four methods each catch and degrade rather than propagate: `find_candidates_batch`/`get_signatures`/`get_clusters` return empty on failure (every post looks canonical/unique against prior cycles for the outage's duration — real cross-cycle duplicates flood through unfiltered, a real, visible cost, not a free degrade; posts can still dedup against each other within the same batch via the in-memory overlay), and `record_batch`'s failure means every post in that batch is also invisible to future lookups, compounding forward. The alternative — crashing the whole process instead — would mean nothing gets scored at all, including genuinely unique content that would be fine, so this is still the better failure mode, and it's self-resolving once Redis recovers. Each failure calls `infra/degradation.py`'s `record("dedup", ...)`, readable from `processing/`'s status endpoint. See CLAUDE.md's Service resilience section.

## How this evolves

This page describes the dedup algorithm and its tuning as it actually reads today. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
