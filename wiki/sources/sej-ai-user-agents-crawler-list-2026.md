---
type: source
tags: [seo, aeo]
date_published: 2026-12-01
date_ingested: 2026-12-03
origin: raw/articles/sej-ai-user-agents-crawler-list-nov-2026.md
---

# Complete Crawler List For AI User-Agents (Nov 2026) (Search Engine Journal)

**Citation:** Petrosyan, Vahan. "Complete Crawler List For AI
User-Agents (Nov 2026)." Search Engine Journal, 2026-12-01.
https://www.searchenginejournal.com/complete-crawler-list-for-ai-user-agents-nov-2026/588766/

## Key takeaways

- Reference table of 40 agents and robots.txt tokens with purpose,
  user-agent string, IP verification source, and robots.txt note.
  Condensed into [[ai-crawlers-and-user-agents]]; full strings are in
  the raw file.
- **Volume at SEJ** (successful HTML downloads per day, 2026-10-01 to
  2026-11-29): Amazonbot 43,400; Meta-WebIndexer 22,300*; Bingbot
  16,800; ExaSearchBot 12,500*; ChatGPT-User 11,100; Applebot 7,700;
  PerplexityBot 6,900; Meta-ExternalAgent 5,200*; Claude-User 5,100;
  OAI-SearchBot 4,400; ClaudeBot 2,000; GPTBot 790. (* user-agent
  name only, not IP-verified.)
- **GA4 visitors per IP-verified automatic bot request:** Google
  23.16%, Bing 1.36%, ChatGPT 1.31%, Perplexity 0.09%, Claude 0.08%.
  Counting user fetchers plus search crawlers instead: ChatGPT 0.58%,
  Perplexity 0.09% (search crawler only), Claude 0.04%. Not
  click-through rates.
- Sponsored articles: verified AI agents averaged 195 HTML fetches per
  article in week one (77.3 on day one); ChatGPT-User averaged 83 per
  article across six posts (from chart alt text).
- **Verify by IP, not user agent.** Anyone can send a bot's name.
- **Block with precision.** To stop OpenAI training but stay usable in
  ChatGPT: disallow GPTBot, leave OAI-SearchBot and ChatGPT-User
  alone. Some user-triggered fetchers ignore robots.txt; real denial
  belongs at the server or firewall.
- Cites Shopify: AI-referred orders up nearly 13x year over year (Q1
  2026), product-page-entry visits converting nearly 50% higher than
  organic search, 14% higher average order value. Secondhand; the
  Shopify post is not ingested.

## Caveats

- One publisher's logs over two months. Mix and volume will differ by
  site.
- Several large totals are user-agent estimates.
- Recent GA4 visitor counts are labeled preliminary by the author.
- The page gives two update dates (Nov. 28 and Nov. 29).
- The article says spoofed IPs can't be blocked. Wiki assessment (not
  from a source): faking a source IP on a full HTTPS request is far
  harder than faking a user agent, so this likely overstates the risk.
- "Allow listed IPs, block the rest" only works for vendors that
  publish a list; applied to the others it blocks them entirely
  (wiki inference).

## What this updated

- Created [[ai-crawlers-and-user-agents]].
- Updated [[robots-txt-strategy]] (per-LLM user-agent table,
  Google-Extended mapping now confirmed, user-triggered fetchers),
  [[robots-txt-audit-checklist]], [[how-google-search-works]],
  [[technical-seo-audit-checklist]], [[controlling-ai-feature-inclusion]]
  (outdated `Claude-Web` name), [[geo-content-optimization-tactics]]
  (older crawler names), [[ai-traffic-scale-vs-hype]]
  (visitor-to-request ratios).
- No direct conflicts. It qualifies the "all three bot types should
  appear in logs" advice from [[peec-ai-server-logs-ai-search-2026]]:
  Claude-SearchBot and Perplexity-User averaged under one download a
  day even at SEJ.
