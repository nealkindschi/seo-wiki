---
type: concept
tags: [seo, aeo]
updated: 2026-12-05
---

# AI Crawlers and User Agents

The bots, fetchers and robots.txt tokens through which AI products
reach (or are told not to use) a site: what each is for, how much it
crawls, how to verify it, and whether robots.txt governs it. Table data
is from [[sej-ai-user-agents-crawler-list-2026]] (late November 2026).
Bot names change often, so re-check vendor documentation before acting.

## Categories

The training / search-index / user-fetch split from
[[how-google-search-works]] (via [[peec-ai-server-logs-ai-search-2026]])
covers the main cases:

- **Training**: collects data for future models.
- **Search index**: builds the retrieval pool; blocking it removes you
  from that product's search citations.
- **User fetch**: retrieves a page because a person asked. Several may
  ignore robots.txt.

The late-2026 list adds others worth separating:

- **Control tokens** (`Google-Extended`, `Applebot-Extended`): robots.txt
  names that govern data use. They send no requests, so they never
  appear in logs.
- **Hosted browsers / agents** (`Claude-Agent`, `Google-Agent`): browse
  on a user's behalf from the vendor's servers.
- **Ads, previews and data feeds** (`OAI-AdsBot`, `Meta-ExternalAds`,
  `facebookexternalhit`, `CCBot`, `Webz.io`).

## Google-Extended

Google's own documentation (checked 2026-12-03,
https://developers.google.com/crawling/docs/google-extended) says the
token controls whether Google-crawled content is used to train future
Gemini models and to ground answers in Google's generative products
outside Search. It has no separate HTTP user agent, and it does not
affect inclusion or ranking in Google Search. To limit AI Overviews or
AI Mode, use [[controlling-ai-feature-inclusion]] instead.

## Reference table

"UA only" means the SEJ total rests on the user-agent name without IP
verification. "Token listed" means the article gives a robots.txt rule
for the name; it is not a test of compliance. Full user-agent strings
are in `raw/articles/sej-ai-user-agents-crawler-list-nov-2026.md`.

### OpenAI

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `GPTBot` | Training | 790 | [list](https://openai.com/gptbot.json) | token listed |
| `OAI-SearchBot` | Search index | 4,400 | [list](https://openai.com/searchbot.json) | token listed |
| `ChatGPT-User` | User fetch | 11,100 | [list](https://openai.com/chatgpt-user.json) | user-triggered; may bypass |
| `OAI-AdsBot` | Ad landing-page checks | < 1 | [list](https://openai.com/adsbot.json) | token listed |

### Anthropic

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `ClaudeBot` | Training | 2,000 | [list](https://claude.com/crawling/bots.json) | token listed |
| `Claude-SearchBot` | Search index | < 1 | [list](https://claude.com/crawling/bots.json) | token listed |
| `Claude-User` | User fetch | 5,100 | [crawler list](https://claude.com/crawling/bots.json), [outbound ranges](https://platform.claude.com/docs/en/api/ip-addresses); Claude Code on users' devices unverified | token listed |
| `Claude-Agent` | Hosted browser | not measured | [list](https://claude.com/.well-known/sail) | no robots.txt policy stated; manage separately |

### Google

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `Google-Extended` | Control token | n/a | n/a (no requests of its own) | usage control only |
| `Google-Agent` | User-requested browsing | 3 | [list](https://developers.google.com/static/crawling/ipranges/user-triggered-agents.json) | user-triggered; may bypass |
| `Google-GeminiNotebook` | User fetch | 610 | [list](https://developers.google.com/static/crawling/ipranges/user-triggered-fetchers-google.json) | user-triggered; may bypass |
| `Google-CloudVertexBot` | Owner-requested crawl | < 1 | [list](https://developers.google.com/static/crawling/ipranges/common-crawlers.json) | token listed |
| `Gemini-Deep-Research` | Seen with Deep Research | 26 (UA only) | none verified | not confirmed |
| `Google` | Product unknown | 20 (UA only) | none verified | not confirmed |

### Microsoft and Apple

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `bingbot` | Search index and AI answers | 16,800 | [list](https://www.bing.com/toolbox/bingbot.json) | token listed |
| `Applebot` | Search index, possible training | 7,700 | [list](https://search.developer.apple.com/applebot.json) | token listed |
| `Applebot-Extended` | Control token | n/a | n/a (no requests of its own) | usage control only |

### Perplexity

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `PerplexityBot` | Search index | 6,900 | [list](https://www.perplexity.ai/perplexitybot.json) | token listed |
| `Perplexity-User` | User fetch | < 1 | [list](https://www.perplexity.ai/perplexity-user.json) | user-triggered; may bypass |

### Meta

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `meta-externalagent` | Training or indexing | 5,200 (UA only) | none verified | token listed |
| `meta-webindexer` | Search index | 22,300 (UA only) | none verified | token listed |
| `Meta-ExternalFetcher` | User and agent fetch | 150 (UA only) | none verified | user-triggered; may bypass |
| `meta-externalads` | Ads and business tools | 190 (UA only) | none verified | token listed |
| `facebookexternalhit` | Link previews | no separate daily count | none verified | may still fetch for security checks |

### Amazon

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `Amazonbot` | Service improvement, possible training | 43,400 | [list](https://developer.amazon.com/amazonbot/ip-addresses/) | token listed |
| `Amzn-SearchBot` | Search index | 10 | [list](https://developer.amazon.com/amazonbot/searchbot-ip-addresses/) | token listed |
| `Amzn-User` | User fetch | 8 | [list](https://developer.amazon.com/amazonbot/live-ip-addresses/) | user-triggered; may bypass |

### Other

| Token / name | Role | SEJ HTML fetches/day | IP verification | robots.txt note |
|---|---|---|---|---|
| `DuckAssistBot` | Answer sourcing | 780 | [list](https://duckduckgo.com/duckassistbot.json) | token listed |
| `MistralAI-Training` | Training | < 1 (UA only) | none verified | token listed |
| `MistralAI-Index` | Search index | < 1 | [list](https://mistral.ai/mistralai-index-ips.json) | token listed |
| `MistralAI-User` | User fetch | 29 | [list](https://mistral.ai/mistralai-user-ips.json) | token listed |
| `ExaSearchBot` | Search index | 12,500 (UA only) | [signed requests](https://crawler.exa.ai/) | token listed |
| `GrokBot-LinkPreview` | User link fetch | not measured | none verified | not confirmed |
| `Bytespider` | ByteDance-linked | 970 (UA only) | none verified | not confirmed |
| `CCBot` | Open dataset (Common Crawl) | 300 | [list](https://index.commoncrawl.org/ccbot.json) | token listed |
| `Reflectionbot` | Model development | not measured | [list](https://reflection.ai/bot/ips.json) | token listed |
| `ElevenlabsCrawler` | Training | not measured | none verified | token listed |
| `Diffbot` | Search and knowledge graph | < 1 (UA only) | none verified | honored by default; exceptions possible |
| `webzio` (Webz.io) | Web data feed | < 1 (UA only) | none verified | not confirmed |
| `ICC-Crawler` | Research | < 1 | [list](https://ucri.nict.go.jp/en/icccrawler.html) | token listed |

## Verifying a bot

1. Treat the user agent as a claim. It can be copied with one `curl`
   flag.
2. Check the request IP against the vendor's published list.
3. Where a vendor publishes no verified list (for example Meta or
   Bytespider in this snapshot), you can't confirm the name. An
   "allow listed IPs, block the rest" rule would shut those agents out
   completely, so decide that on purpose.
4. Check CDN and WAF rules too; they can block agents that robots.txt
   allows (see [[technical-seo-audit-checklist]]).

## Blocking decisions

- Block by purpose, not by vendor. A firewall rule aimed at GPTBot can
  also catch ChatGPT-User and cut off a shopper's live price check.
- To opt out of OpenAI training only: disallow `GPTBot`; leave
  `OAI-SearchBot` and `ChatGPT-User` alone.
- For fetchers that may bypass robots.txt, enforce at server or
  firewall. [[ai-assistants-robots-txt-compliance-2026]] found
  compliance varies by assistant, and some send generic browser strings
  that no rule can target.
- Blocking agents rarely removes you from answers; it removes your
  pages as the evidence (see [[robots-txt-strategy]]).
- To cut load, retire obsolete URLs that verified crawlers keep
  requesting before blocking a useful bot.
- After a change, confirm search crawlers still reach the pages meant
  to stay open.

## Reach and refetch

Request volume says how much a bot crawls, not how much of *your*
site it holds or how current that copy is. Paired against Googlebot on
the same Prerender customer sites
([[prerender-ai-crawlers-new-page-reach-2026]],
[[prerender-ai-crawler-refetch-times-2026]]):

- OAI-SearchBot fetched 39% of a site's new pages within 30 days
  (Googlebot 94%) and took a median 28 days to refetch a page
  (Googlebot 13).
- PerplexityBot reached 28% and took more than 90 days to refetch.
- GPTBot and ClaudeBot took 66 and 46 days to refetch.

Details are on [[ai-crawl-reach-and-refetch]], and the action steps on
[[getting-pages-into-ai-indexes]]. The same work found 54–83% of
requests naming these AI crawlers were spoofed on prerender.io (44.5%
for smartphone Googlebot), which reinforces the verification steps
above.

## What to expect in logs

A missing bot is not automatically a fault. At SEJ, `Claude-SearchBot`
and `Perplexity-User` averaged under one HTML download a day, while
`Amazonbot` averaged 43,400. Judge against your own baseline. Visitor
returns per crawl also differ widely by platform; see
[[ai-traffic-scale-vs-hype]].

## See also

- [[robots-txt-strategy]] — directive syntax and limits.
- [[robots-txt-audit-checklist]] — operational checks.
- [[how-google-search-works]] — the crawl pipeline.
- [[agentic-web-optimization]] — designing for agents that act on a site.
- [[ai-crawl-reach-and-refetch]] — how much of a site AI crawlers fetch, and how fast they return.
