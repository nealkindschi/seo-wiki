---
type: source
tags: [seo, aeo]
date_published: 2026-12-03
date_ingested: 2026-12-05
origin: raw/studies/prerender-ai-crawler-refetch-times-2026.pdf
---

# Refetch Times of AI Crawlers (Prerender, arXiv 2026)

**Citation:** d'Hondt, Jens E.; Walsh, Joe (Prerender.io). "Refetch
times of AI crawlers: a paired comparison with Googlebot."
arXiv:2612.02670v2 [cs.DB], 2026-12-03.
https://arxiv.org/pdf/2612.02670 (text extract:
`raw/studies/prerender-ai-crawler-refetch-times-2026.txt`)

**Data:** Prerender customer logs, Nov 2024 to Oct 2026 (24 months),
2,633 accounts, 3.8B crawler pages. Each crawler is paired with
smartphone Googlebot on the same domain-months. Refetch time = days
from a page's first fetch in a month to the crawler's next fetch.
Kaplan-Meier "typical customer" curves over days 1–90, bootstrap and
sign test over accounts. Spoofing is bounded using prerender.io's own
edge logs, which do have IPs. Companion to
[[prerender-ai-crawlers-new-page-reach-2026]].

## Key takeaways

- **Median refetch time** (days until half of a month's pages were
  fetched again):

  | Crawler | Type | Median | Googlebot | Ratio | Refetched ≤30 days |
  |---|---|---|---|---|---|
  | Meta-ExternalAgent | Training | 6 | 13 | 0.5× | 68% |
  | ChatGPT-User | User fetch | 10 | 13 | 0.8× | 68% |
  | Amazonbot | Training | 15 | 13 | 1.2× (n.s.) | 61% |
  | OAI-SearchBot | AI search | 28 | 13 | 2.2× | 53% |
  | Bytespider | Training | 33 | 12 | 2.8× | 48% |
  | Bingbot | Search | 34 | 13 | 2.6× | 47% |
  | Applebot | Search | 35 | 14 | 2.5× | 49% |
  | ClaudeBot | Training | 46 | 14 | 3.3× | 21% |
  | GPTBot | Training | 66 | 14 | 4.7× | 9% |
  | PerplexityBot | AI search | >90 | 12 | ≥4.9× | 44% |

- **AI search crawlers refetch like the smaller search engines.**
  OAI-SearchBot (28 days) is close to Bingbot and Applebot. Googlebot
  is the unusually fast one. PerplexityBot refetches about 31% of
  pages within a week, then almost stops (49.5% by day 90).
- **Training crawlers split by operator, not type.** GPTBot (66) and
  ClaudeBot (46) are slow. Meta and Amazon keep pace with Googlebot,
  possibly because they also serve non-training uses. 41.7% of
  GPTBot's pages were not refetched within three months.
- **ClaudeBot runs a ~45-day cycle**: 25.8% of its still-waiting pages
  are fetched on day 45 alone, whatever the site's size. Amazonbot
  peaks at days 7 and 31, Applebot at day 13.
- **ChatGPT-User's speed reflects demand, not freshness policy.** It
  refetches only when another prompt leads to the same page.
- **Biggest gaps on e-commerce.** Googlebot refetches in 7 days there.
  OAI-SearchBot takes 3.9× as long, ClaudeBot 6.4×, GPTBot 8.1×. On
  media sites OAI-SearchBot keeps up with Googlebot (26 vs 25 days).
- **Larger sites are slower for everyone,** but the AI search crawlers
  and GPTBot fall further behind: OAI-SearchBot 20 days on small sites
  vs 36 on large ones, and GPTBot 53 vs >90.
- **Robust.** Results hold on most accounts (GPTBot slower on 91%,
  OAI-SearchBot on 84%), under ten configuration variants, and in all
  four six-month cohorts. On pages new to the crawler, everyone is
  slower, Googlebot included (21–28 days).
- **Spoofing:** on prerender.io, 54–83% of requests naming these
  crawlers were spoofed, against 44.5% for smartphone Googlebot and
  only 9.4% of desktop-Googlebot strings passing verification.
  Spoofers of OpenAI crawlers refetch more than the real ones, so the
  OpenAI times are lower bounds. One-time spoofers would have to be
  59% of OAI-SearchBot's pages to close its gap.
- **Publisher guidelines:**
  - Keep OAI-SearchBot, PerplexityBot and ChatGPT-User allowed (M, D).
  - Announce urgent changes (sitemap `lastmod`, IndexNow, ChatGPT
    Business Hub) instead of waiting for a refetch (M, D). OpenAI and
    Perplexity don't document reading `lastmod` or IndexNow.
  - Get a page right before its first fetch, since training crawlers
    may hold version one for months (D).
  - Confirm a change was seen with an IP-verified refetch in the logs
    (D).

## Caveats

- Same author/commercial interest and population limits as the
  companion study.
- A refetch doesn't mean the change was taken up.
- CDN cache hits never reach Prerender, so some refetches are unseen.
  This affects Googlebot equally.
- robots.txt requests are not visible to Prerender.

## What this updated

- Created [[ai-crawl-reach-and-refetch]] and
  [[getting-pages-into-ai-indexes]].
- [[ai-crawlers-and-user-agents]]: added a reach and refetch section
  and a spoofing data point.
- [[ai-citation-landscape]]: added refetch-lag context to the
  freshness conflict.
