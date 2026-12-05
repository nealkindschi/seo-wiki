---
type: source
tags: [seo, aeo]
date_published: 2026-12-03
date_ingested: 2026-12-05
origin: raw/studies/prerender-ai-crawlers-new-page-reach-2026.pdf
---

# How Soon AI Crawlers Fetch New Pages (Prerender, arXiv 2026)

**Citation:** d'Hondt, Jens E.; Walsh, Joe (Prerender.io). "How soon AI
crawlers fetch new pages: a paired comparison with Googlebot."
arXiv:2612.05157v1 [cs.DB], 2026-12-03.
https://arxiv.org/pdf/2612.05157 (text extract:
`raw/studies/prerender-ai-crawlers-new-page-reach-2026.txt`)

**Data:** Prerender customer logs (mostly JavaScript-framework sites),
2,677 accounts, new pages first fetched Feb 2025 to Sep 2026, followed
to 31 Oct 2026. Each crawler is paired with smartphone Googlebot on the
same domain, month and pages (both 1,000+ requests on the domain that
month). Time to first fetch is estimated with Kaplan-Meier, median over
accounts, with a bootstrap and sign test over accounts. Companion to
[[prerender-ai-crawler-refetch-times-2026]].

## Key takeaways

- **Share of a site's new pages fetched within 30 days (median
  account), against Googlebot on the same pages:**

  | Crawler | Kind | 30 days | Googlebot | 180 days |
  |---|---|---|---|---|
  | PerplexityBot | AI search | 28% | 97% | 45% |
  | OAI-SearchBot | AI search | 39% | 94% | 56% |
  | Applebot | Search | 47% | 81% | 64% |
  | Bingbot | Search | 69% | 67% | 79% |
  | Bytespider | Training | 31% | 92% | 44% |
  | GPTBot | Training | 56% | 82% | 68% |
  | Meta-ExternalAgent | Training | 57% | 85% | 71% |
  | Amazonbot | Training | 62% | 81% | 75% |
  | ClaudeBot | Training | 65% | 80% | 80% |
  | ChatGPT-User | User fetch | 22% | 97% | 34% |

  Every AI-crawler gap is significant (p < 10⁻⁴); Bingbot's is not.
- **Not late, selective.** 48–81% of what a crawler reaches in 30 days
  it reaches on day 0. From day 30 to 180 the AI crawlers add only
  12–17 points. A page missed in month one is likely still missed in
  month six.
- **Budget, not discovery.** Each AI crawler fetches a site's
  established pages about as often as its new ones (ratio 0.86–1.13),
  so the gap is a smaller per-site crawl budget, not failure to find
  new URLs. ChatGPT-User is the exception (22% new vs 38% established):
  users ask about pages that already exist and are known.
- **Importance ordering.** Every AI crawler fetches more of the pages
  Googlebot fetches often: GPTBot 24% of pages Googlebot hit on one
  day vs 40% of those hit on 4+ days; OAI-SearchBot 15% vs 49%;
  PerplexityBot 8% vs 37%.
- **Page types.** Account, cart, checkout and login pages are fetched
  at 0.08–0.27× the crawler's usual rate. Products, listings and detail
  pages are fetched at the usual rate.
- **Sitemaps:** in months a crawler read the sitemap, it reached more
  new pages (+10 points GPTBot, +6 ClaudeBot, +3 OAI-SearchBot). The
  authors say this is an association, not a proven effect.
- **Parameter-URL "crawl waste" doesn't clearly matter for AI
  crawlers.** Only PerplexityBot reached significantly fewer main pages
  on sites where 30%+ of Googlebot's requests carried query
  parameters. Sites that cut their parameter share didn't gain AI reach
  (difference +3 points, interval −3 to +8). Site size matters more:
  larger sites get a smaller share fetched.
- **Refusals are rare** (median 3.5 × 10⁻⁴ of GPTBot's requests
  answered 403/429/5xx), so blocking doesn't explain the gap.
  robots.txt rules are invisible to Prerender.
- **Not catching up.** On the same accounts from the 2025 to the 2026
  cohorts: OAI-SearchBot +1 point, PerplexityBot +2, ClaudeBot 0,
  GPTBot −8. Only Applebot (+11) and Meta-ExternalAgent (+9) rose by
  more than 5 points.
- **User fetchers vs. their own search crawler:** 21% of the new pages
  ChatGPT-User fetched were never fetched by OAI-SearchBot by the end
  of the data (15% for Perplexity-User vs PerplexityBot). But a site
  can't trigger user fetchers.
- **Publisher guidelines** (M = measured, D = derived): make a new
  page important by linking it prominently (M, D); check logs in the
  first days (M); keep the sitemap current and submit to Bing (M, D);
  don't refuse the crawlers you want (M, D).

## Caveats

- Authors work for Prerender, which sells server-side rendering.
- Sites are Prerender customers, mostly JavaScript frameworks. Crawler
  identity is the user-agent claim only, with no IP verification.
- "New" means new to the logs since Nov 2024, not newly published.
- A fetch is not indexing, training use or citation.
- Claude-SearchBot, Claude-User and Meta-WebIndexer were too new to
  measure.

## What this updated

- Created [[ai-crawl-reach-and-refetch]] and
  [[getting-pages-into-ai-indexes]].
- [[ai-crawlers-and-user-agents]]: added a reach and refetch section.
- [[xml-sitemap-optimization-checklist]] and
  [[robots-txt-strategy]]: added AI-crawler notes on sitemaps and
  parameter URLs.
