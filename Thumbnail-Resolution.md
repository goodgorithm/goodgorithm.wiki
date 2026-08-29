# Thumbnail resolution

Fills in a link-card thumbnail when the source platform didn't capture one — a poster's Bluesky client with no OG-fetch of its own, or a Mastodon server whose own card-fetch failed or hasn't completed yet. Same `og:image`/`twitter:image` mechanism Mastodon's own server already uses for the cards that do work. Implementation lives in `processing/src/pipeline_stages/thumbnail_resolver.py`.

## Why this is a real SSRF surface, and how it's defended

`resolve_thumbnail` fetches whatever URL a post links to — unlike [`quote_resolver.py`](Bluesky-AppView-Resolvers#quote_resolverpy)'s calls to Bluesky's own fixed, trusted AppView host, this is an arbitrary URL a random poster put in their post. Without a defense, a malicious post could link to something like a cloud metadata endpoint (`169.254.169.254`, which on most cloud providers serves credentials to anything running on that machine) or an internal service, and this code would dutifully fetch it on the server's behalf — a textbook [SSRF (Server-Side Request Forgery)](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) vulnerability.

`_is_safe_public_url` is the required gate, not an optional extra, and it does two things a naive check wouldn't:

- **Resolves the hostname, not just validates the string.** A URL string can look fine (`https://example.com/`) while `example.com` itself resolves to a private or internal address — checking the string alone proves nothing about where the request will actually go. `_is_safe_public_url` calls `socket.getaddrinfo` and checks *every* address a hostname resolves to (a hostname can resolve to more than one) against Python's `ipaddress` module's `is_private`/`is_loopback`/`is_link_local`/`is_reserved`/`is_multicast` checks, plus restricting the scheme to `http`/`https` only (no `file://`, no `ftp://`).
- **Re-validates on every redirect hop, not just the starting URL.** A URL can pass the initial check and still redirect somewhere unsafe — the poster doesn't control DNS, but a compromised or malicious *target* server does control its own redirect responses. `_fetch_html` manually follows redirects one hop at a time (not `requests`' own `allow_redirects=True`) specifically so `_is_safe_public_url` runs again before each hop is followed, bounded by `THUMBNAIL_RESOLVER_MAX_REDIRECTS`.

## Response handling

`_fetch_html` streams the response (`stream=True`) and reads at most `THUMBNAIL_RESOLVER_MAX_RESPONSE_BYTES` — `og:image`/`twitter:image` tags are always in `<head>`, so no legitimate page needs more than a couple megabytes read to find them, and capping the read bounds both memory use and how long a slow/adversarial server can hold the connection open.

## Extracting the image URL

`og:image` and `twitter:image` are matched by two *separate* regex pairs, not one combined pattern — a combined pattern would just find whichever tag happens to appear first in the document, which isn't the same as preferring `og:image` (the more universally-supported tag) whenever both are present. `resolve_thumbnail` tries `og:image` first, `twitter:image` only as a fallback. Each pair also handles both attribute orderings different site generators use (`property="og:image" content="..."` vs. `content="..." property="og:image"`).

The matched `content` attribute value is HTML-entity-unescaped (`html.unescape`) before being returned — a real production page's `og:image` came back with a literal `&amp;` between query parameters, which would otherwise corrupt the URL's query string when actually fetched. The unescaped URL is also re-checked through `_is_safe_public_url` before being returned, since it's about to be handed to `api/`'s attachment-parsing as a URL the frontend will load images from.

## Finding the link that needs a thumbnail

`extract_link_needing_thumbnail` hand-mirrors `api/src/attachments.ts`'s thumbnail-presence checks (`parseBlueskyExternal`/`parseMastodonCard`) — the same Python↔TypeScript hand-sync CLAUDE.md documents for `Attachment`/`QuoteContent`, no shared package across that boundary in this repo. A post only needs a generated thumbnail if it has a link embed *and* that embed has no thumbnail already:

- **Bluesky**: an `app.bsky.embed.external` embed with no `external.thumb`.
- **Mastodon**: a `card` with no `card.image`. If there's no usable `card.url` at all — common, not an edge case, since Mastodon's own card generation is async per-instance and isn't always done by the time a post is polled (the *identical* post relayed through a different instance can have a full card while this one has `card: null` entirely) — this falls back to the first URL found in the post's own text instead of giving up.

## Parameters

- **`THUMBNAIL_RESOLVER_REQUEST_TIMEOUT_SECONDS`** (default `10`) — per-request HTTP timeout.
- **`THUMBNAIL_RESOLVER_MAX_REDIRECTS`** (default `3`) — how many redirect hops `_fetch_html` will follow before giving up.
- **`THUMBNAIL_RESOLVER_MAX_RESPONSE_BYTES`** (default `2097152` = 2MB) — how much of a page's body is read looking for `og:image`/`twitter:image`.
- **`USER_AGENT`** — deliberately *not* an env var. It's a project identity string sent to third-party servers, not an operator-tunable setting, same reasoning as [`quote_resolver.py`](Bluesky-AppView-Resolvers#quote_resolverpy)'s `APPVIEW_BASE` (`util/bluesky_appview.py`).

## How this evolves

This page describes `thumbnail_resolver.py` as it actually reads today, not a permanent contract. If this page and the code ever disagree, trust the code, and tell us — that means this page is stale.
