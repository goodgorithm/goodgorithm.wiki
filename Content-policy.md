# Content policy

Mostly what gets excluded from the feed, and why — plus one positive shaping goal (source diversity) that isn't an exclusion at all. Distinct from the [Mission](Mission) page (the values behind the project) and from the filter code itself (`processing/src/pipeline_stages/content_filter.py`, `processing/src/pipeline_stages/bot_filter.py`, `ingestion/src/blueskyLabels.ts`) — this is the policy a reader should be able to check the code against, not a restatement of the code.

## What we exclude, and why

Goodgorithm surfaces public posts algorithmically, with no human reviewing every post before it's shown. That only works if we're honest about where the algorithm draws hard lines, and where it's making a best effort rather than a guarantee.

**We'd rather exclude too much than too little.** Where a stricter filter risks catching some legitimate content alongside whatever it's meant to stop, we accept that cost rather than loosen the filter to let more through. Zero inappropriate content in the feed matters more to us than reaching every possible good post. Sentiment is not a measure of appropriateness, and it never will be — genuinely positive-sounding language can still describe explicit content (an ad for an explicit novel, for instance, can score as strongly positive). That's the gap the exclusions below exist to close.

### Explicit and adult content

Excluded, hard, before a post is ever scored or shown in the feed:

- Posts self-tagged with an unambiguous adult-content hashtag (currently just `#nsfw`).
- Posts Bluesky's own moderation service has labeled as adult content (pornography, sexual content, graphic media, or nudity).
- Mastodon posts the author has marked "sensitive," when they also carry an image or video and no additional content-warning text of their own.
- Posts from a Mastodon account whose home server is one of a short, manually-curated list of fully adult-content instances.

That "sensitive" rule is narrower than it might sound, deliberately. Mastodon's "sensitive" flag on its own covers a lot of ground that has nothing to do with adult content — spoiler warnings for a show or a game, a mental-health disclosure, even a rescued-animal story flagged just for a tense moment in it. Excluding on that flag alone would throw out plenty of good content along with the bad. Combined with an attached image or video *and* no separate warning text, though, it's in practice essentially always genuine adult content — so that's the narrower combination we act on. Everything else marked sensitive is still just blurred behind a tap-to-reveal, not removed, until we're confident there's a way to do more without losing good content in the process.

The home-server rule exists because that flag-based check only ever looks at one post at a time — it can't catch a post that's a plain, native image with no content-warning text of its own, from a server that exists specifically to host adult content. Some servers in the wider fediverse are exactly that: adult-content-only by design, not a general-purpose instance a few adult accounts happen to use. We only add a server to this list after checking a real sample of what's actually posted there — the same standard we hold the domain blocklist below to.

We're deliberately narrow about which hashtags trigger this. We exclude tags that function as an unambiguous self-tagging convention for adult content — not identity or topic terms that merely correlate with it in some posts. An identity term like "lesbian" is not on this list and never will be by this logic: hard-excluding it would flag ordinary LGBTQ+ content as adult, which is a discrimination risk we're not willing to take in exchange for a small precision gain. If we get this balance wrong in either direction, that's a bug to report, not a tradeoff to relitigate quietly.

Bluesky's moderation labels can also arrive *after* a post has already been shown — their moderation service works asynchronously, independent of when a post was first posted. When that happens, we remove the post going forward, but we can't retroactively un-show it to anyone who already saw it. That's a real, accepted gap, not a hidden one: it reduces the exposure window, it doesn't guarantee zero exposure. Once a post is excluded this way, it stays excluded even if the label is later retracted — there's nothing to "undo" once it's gone.

Two independent mechanisms watch for this, on purpose — a single one isn't enough on its own, since either could miss a post the other would catch. A real-time listener reacts to the moderation service's label the moment it arrives; a second, slower sweep independently re-checks recently-processed posts a bit later, as a backstop in case the real-time path misses one for any reason. Neither depends on the other to work.

Quoted posts get the same scrutiny as original posts, independently. A post you see quoting another post has had the quoted content run through the same checks — a quote doesn't inherit a pass just because the post quoting it passed.

### Spam, bots, and promotional content

We run a defensive-only filter that looks at posting velocity (is this account posting far more often than a person would), self-duplication (is the same account reposting near-identical content into the same cluster), lexical spam patterns (heavy link-stuffing, hashtag-stuffing, or shouting), and template repetition (the same fixed phrasing wrapped around swapped-in content, post after post). These combine into one score, and crossing a threshold excludes the post outright — never just a score penalty, no partial credit for "somewhat spammy." Posting velocity alone, even at its most extreme, is deliberately not enough to cross that threshold by itself — a genuinely active person posting a lot during breaking news shouldn't get caught by that signal alone. Within the lexical check specifically, one loud pattern is enough on its own — a post that's clean except for heavy link-stuffing still reads as spam, we don't let a couple of clean signals average it away.

This is honestly the least complete part of what we exclude today. The current filter still lets through some spam and bot accounts — flight-tracker bots, "now playing" radio bots, counterfeit-goods / affiliate-link spam, and goodwill-keyword-matching campaign-donation posts. We're not going to claim this is solved. It's an area we expect to keep improving, and we'd rather say that plainly than imply a false sense of completeness.

Two things now sit on top of the automated filter above, closing some of that gap:

- **A manual blocklist.** Once a bad-actor account is identified — by a moderator reviewing the feed by hand, or via a community report (below) — it's added to a blocklist keyed on the account, not any single post. Every future post from that account is excluded before it's ever scored, and any of its posts already in the system are removed too, not just left to age out. This is deliberately simple and human-driven for now, not an automated sweep — we're not comfortable claiming an automated classifier can make this call reliably yet, and manual review is a real, honest starting point rather than a placeholder we're quietly hoping to skip.
- **Bluesky's own "bot" account label.** Bluesky's moderation service can mark an account as automated; when it does, we treat that exactly like a manual blocklist entry — same effect, same "excludes only, never a signal for anything else" rule as everything on this page. We don't subscribe to any other third-party labeler or blocklist for this — the ones we looked at are either unvetted or, for the fediverse's community blocklists, block entire instances rather than individual accounts, which doesn't fit our curated set of Mastodon instances (individually vetted for having genuinely open public timelines, not pulled wholesale from a "popular instances" list).
- **A domain blocklist for repeat marketing sources.** Etsy shop listings and Amazon affiliate posts score well on genuine-sounding positive language the same way real positivity does, so sentiment alone can't tell them apart — a real gap the account-level filter above was never meant to catch. Rather than try to detect "this reads like marketing" in general, we maintain a short, manually-curated list of domains (starting with `amazon.com`, `amzn.to`, and `etsy.com` — the two sources sampling found dominating this problem) and exclude any post linking directly to one, before it's ever scored. Same "excludes only, added by hand as real cases turn up" approach as the manual account blocklist, just keyed on a link's domain instead of an author.

If you spot spam, a bot, or off-topic promotional content that made it into the feed, [tell us](https://github.com/goodgorithm/goodgorithm/issues/new?template=moderation_report.md) — that's exactly the gap this section is honest about, and reports are what feed the manual blocklist above.

### Non-English content

Goodgorithm is English-only, and other languages are out of scope for now — not a value judgment on non-English content, a sustainability constraint on this project specifically. Every downstream model (topicality, sentiment, category taxonomy) is trained and tuned on English text; supporting another language properly means retraining and re-validating that whole pipeline for it, not flipping a switch, and that's real, ongoing work this project doesn't have the capacity for today. We'd genuinely like to support more languages eventually, but we'd rather be honest that it's not sustainable right now than fake partial support by running non-English text through English-tuned models and calling it good enough.

We first ask each source whether it already knows the post's language (Bluesky's self-reported tag, Mastodon's own server-side detection); if a post is tagged as anything other than English, it's excluded before ingestion even completes.

That tag isn't always present. When it's missing entirely, we check the text itself with a small, local language-identification model rather than assuming "no tag" means English — that assumption is wrong often enough in practice to matter, not just a rare edge case. Same rule as everything else on this page: this only ever excludes, and only when the model is genuinely confident; an inconclusive read on short or ambiguous text is treated as "not enough signal to exclude," not "assume non-English."

We also run that same check on every Mastodon post regardless of what its tag says, since Mastodon's server-reported language can be wrong at a real rate — some automated posting tools default to "English" regardless of the actual content. Bluesky's self-reported tag is set by a real person's own app rather than a server guess, so we mostly take it at its word — but we still re-check two cases where it's demonstrably unreliable: a post whose own tag lists a non-English language first (some clients let these through by also listing "en" alongside it), and a post written mostly in a non-Latin script — Thai, Chinese, Arabic, Cyrillic and the like — but tagged English. That last mismatch is common, and re-checking it costs us nothing, since English isn't written in those scripts. A Latin-alphabet post tagged English we still trust as-is: short, casual English is misread as another language often enough that second-guessing it would remove more good posts than bad ones.

### What we never use to make these calls

Consistent with the values on the [Mission](Mission) page: none of the above ever reads likes, reposts, replies, or follower counts, and none of it runs through an LLM. The bot/spam filter is purely behavioral — how often an account posts, whether it's reposting near-duplicate content, and patterns in the text itself — not account metadata like follower or following counts. Every check here can only exclude a post, never boost it. If any of this ever looked like it was being used as a backdoor engagement signal, that would be a bug, not a feature.

## Source diversity

We want the feed to reflect as many different real sources as possible, not just whoever happens to post the most. A single account publishing frequently and legitimately — no spam signal, no bot signal, genuinely positive content — can still crowd out other equally good, slower sources purely through volume, if nothing accounts for how many of the current ranking window's slots it already holds.

This is deliberately **not** an anti-spam measure. It doesn't exclude anything, and a prolific account posting real, wholesome content is never treated as a violation. The goal is the opposite of punitive: reducing how many posts from one source clear a given ranking window makes room for other quality sources to surface, the same way MMR's existing topic-diversity mechanism already makes room for a story about something other than the day's biggest headline. See the [Ranking](Ranking) page for the mechanism — a same-author similarity signal, weighted alongside topic and entity similarity in the same MMR pass.

### Content aggregators

Some fediverse accounts are automated aggregators — services that syndicate a stream of curated headline-and-link reposts (Flipboard's federating "magazine" accounts are the clearest example) rather than posting original content. The headline wording tends to score as positive, so without anything accounting for it a single such service can take a large share of the ranked feed — genuine posts from real people getting crowded out by syndicated headlines.

We don't exclude these — an aggregator isn't off-mission, and the occasional reshare is worth seeing — but we do down-weight them in ranking. A short, hand-curated list of aggregator home instances lives in the database; a post whose account is hosted on one has its ranking score cut, so it can still appear but well down the feed. An instance goes on the list only after a measurement pass shows it contributing a large share of ranked volume as automated syndication — not for being merely prolific. This is a separate list from the exclusion blocklists above, on purpose: it demotes, it never deletes. Same rule as the rest of this page — it reads no engagement signals and runs no LLM; the only input is which instance the account is hosted on.

## The text corpus

Separately from the live feed, the text of posts that pass every filter on this page is kept in a long-lived internal corpus, meant for eventually training the project's own classical-ML models — a domain-matched word embedding for the sentiment model is the motivating case. **Right now it is only being accumulated — nothing is trained on it.** Everything on this page still applies to it: a post excluded from the feed is never added to the corpus, and a post whose author is later blocked, or that picks up a moderation label after the fact, is held back until those retroactive checks have had their chance. It stores post text plus a little derived metadata (source, category, timestamp) — never account identities, never engagement counts.

If and when the corpus is used for training, both the corpus data and the resulting model will be published, consistent with the [Mission](Mission) page's commitment that the code, the model weights, and the training data behind the algorithm are all open.

## How this evolves

This isn't a fixed list. The hashtag and label sets above are meant to be extended as new unambiguous patterns show up, and the spam/bot filter is expected to get more capable over time, not to stay exactly as described here forever. If this document and the actual code ever disagree, trust the code — and tell us, because that means this page is stale.
