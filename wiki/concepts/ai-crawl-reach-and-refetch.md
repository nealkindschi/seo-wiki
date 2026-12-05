---
type: concept
tags: [seo, aeo]
updated: 2026-12-05
---

# AI Crawl Reach and Refetch

How much of a site AI crawlers actually fetch, and how long they take
to come back after a page changes. This decides whether an AI system's
own index or training corpus holds a page at all, and which version it
holds. Primary sources: [[prerender-ai-crawlers-new-page-reach-2026]]
(first fetch of new pages) and [[prerender-ai-crawler-refetch-times-2026]]
(refetch of known pages). Both pair each crawler with smartphone
Googlebot on the same Prerender customer domains, 2024–2026. For crawler
roles and verification, see [[ai-crawlers-and-user-agents]].

## Current best understanding

### Reach: AI crawlers fetch a smaller share of every site

- Within 30 days, AI search crawlers fetch 28–47% of a site's new
  pages (PerplexityBot 28%, OAI-SearchBot 39%, Applebot 47%) and
  training crawlers 31–65% (ClaudeBot highest). Googlebot fetches
  80–97% of the same pages. Bingbot keeps pace with Googlebot.
- It's selective, not slow. Most of what a crawler fetches comes on
  day one. Months 2–6 add only 12–17 points, so **a page an AI crawler
  skips in month one usually stays skipped**.
- The cause is per-site crawl budget, not discovery. Established pages
  are fetched about as often as new ones, and reach hasn't grown on
  the same sites from 2025 to 2026.
- **Within that budget, crawlers pick important pages.** They favor
  pages Googlebot fetches often and skip account and checkout pages.
  Larger sites get a smaller share fetched.

### Refetch: changes reach AI indexes weeks later than Google

| Crawler | Median days to refetch | Googlebot, same sites |
|---|---|---|
| OAI-SearchBot (ChatGPT search) | 28 | 13 |
| PerplexityBot | >90 (31% within a week, then flat) | 12 |
| GPTBot | 66 | 14 |
| ClaudeBot | 46 (fixed ~45-day cycle) | 14 |
| Meta-ExternalAgent | 6 | 13 |
| Amazonbot | 15 | 13 |
| ChatGPT-User | 10 (demand-driven) | 13 |

- AI search crawlers refetch like Bingbot and Applebot (about a
  month). Googlebot is the outlier for speed.
- The gap is largest on e-commerce sites, where prices and stock
  change. There Googlebot refetches in about 7 days and OAI-SearchBot
  takes about 4× as long.
- For training crawlers it depends on the operator: OpenAI and
  Anthropic are slow, Meta and Amazon are fast.

### User fetchers are not a crawl strategy

ChatGPT-User and Perplexity-User fetch pages their search crawler
never got (about 15–21% of their new pages), but only when a user's
prompt leads there. A site can't trigger them, and they reach new pages
less than established ones.

## Implications

- **Getting discovered is not enough.** A new page has to rank inside
  the crawler's budget for the site: link it prominently and make it
  important. See [[getting-pages-into-ai-indexes]].
- **Freshness tactics have a delay.** Updating a page to "look fresh"
  only reaches ChatGPT search after OAI-SearchBot refetches it (median
  about a month), and training corpora much later. This affects how to
  read the freshness debate on [[ai-citation-landscape]].
- **Usual crawl-budget hygiene may not transfer.** Cutting parameter
  URLs didn't measurably raise AI crawlers' reach of main pages (only
  PerplexityBot showed a significant effect). It is still worth doing
  for Googlebot; see [[robots-txt-strategy]].
- **Logs are the ground truth.** Check for IP-verified fetches in the
  first days after publishing or changing a page. User agents are
  often spoofed: 54–83% of requests naming these AI crawlers were
  spoofed on prerender.io.

## Caveats

Both studies come from one vendor (Prerender, which sells rendering),
cover JS-framework customer sites, and identify crawlers by user agent
only. A fetch is not indexing, training use or citation. Newer agents
(Claude-SearchBot, Claude-User, Meta-WebIndexer, Perplexity-User for
refetch) lack enough history to measure yet.

## Conflicting Evidence

None yet. These are the first per-site reach and refetch measurements
in the wiki. Volume counts on [[ai-crawlers-and-user-agents]] (SEJ
daily fetches) measure a different thing and don't conflict.

## See also

- [[ai-crawlers-and-user-agents]] — roles, tokens, verification.
- [[how-google-search-works]] — Googlebot's crawl stage and crawl
  budget.
- [[parametric-memory-vs-grounding]] — why index vs. training
  corpus matters.
- [[xml-sitemap-optimization-checklist]] — sitemap hygiene.
