---
type: playbook
tags: [seo, aeo]
updated: 2026-12-05
---

# Getting New and Changed Pages into AI Indexes

**Why / when to use this:** when you publish a page that should appear
in ChatGPT search, Perplexity or other AI answers, or you change a
price, stock level or fact that AI answers repeat. AI crawlers fetch
only part of each site and come back slowly
(see [[ai-crawl-reach-and-refetch]]), so these pages need deliberate
help. Based on the publisher guidelines in
[[prerender-ai-crawlers-new-page-reach-2026]] and
[[prerender-ai-crawler-refetch-times-2026]]. M = measured there;
D = derived from vendor documentation, not tested.

## New pages

1. **Make the page important.** Link it from prominent, frequently
   crawled pages (homepage, category hubs, navigation) on launch day.
   AI crawlers fetched far more of the pages Googlebot fetched often
   (OAI-SearchBot 49% vs 15%). (M, D)
2. **Get it right before the first fetch.** Most AI-crawler fetches
   happen on day one, and training crawlers may not come back for
   1.5–2 months. Don't publish placeholder content. (M, D)
3. **Keep the XML sitemap current** and include the URL at once.
   Crawlers that read the sitemap reached a few points more pages
   (association only). (M, D) See
   [[xml-sitemap-optimization-checklist]].
4. **Submit to Bing via IndexNow or Bing Webmaster Tools.** Bing
   documents accepting submissions. OpenAI and Perplexity don't
   document reading sitemaps or IndexNow. (D)
5. **Check server logs in the first 1–3 days** for IP-verified fetches
   by OAI-SearchBot, PerplexityBot, Applebot and Bingbot. If one hasn't
   fetched the page within a month, assume it won't soon; strengthen
   the internal links. (M)

## Changed pages (prices, stock, corrections)

1. **Announce the change rather than waiting for a refetch:** update
   the sitemap `lastmod` accurately, ping IndexNow, and for ChatGPT keep
   business and product details current in ChatGPT's Business Hub.
   (M, D)
2. **Expect lag.** The median time for OAI-SearchBot to fetch a page
   again is about 28 days (about 4× Googlebot on e-commerce sites).
   PerplexityBot often takes more than 90. Plan communications for
   recalls and price changes around that.
3. **Confirm the change was seen:** look for an IP-verified refetch
   after the change date. A crawler that hasn't refetched can't have
   the new version. (D)

## Access

- Keep OAI-SearchBot, PerplexityBot and ChatGPT-User allowed if you
  want AI search visibility. Blocking OAI-SearchBot removes the site
  from ChatGPT search answers. GPTBot can be blocked on its own. See
  [[ai-crawlers-and-user-agents]] and [[robots-txt-strategy]].
- Check that CDN and WAF rules don't refuse wanted crawlers (429/403).
  Refusals were rare in the study, but they're an easy fault to rule
  out. See [[technical-seo-audit-checklist]].
- Server-render or prerender JavaScript content so that whatever a
  crawler fetches is complete. (D; the authors sell this service.)

## Don't over-invest in

- **Cutting parameter URLs to free AI crawl budget.** No measurable
  gain for AI crawlers except PerplexityBot. Do it for Googlebot
  reasons instead.
- **Hoping user fetchers fill the gap.** ChatGPT-User only fetches
  what users ask about.

## Related

[[ai-crawl-reach-and-refetch]] · [[ai-crawlers-and-user-agents]] ·
[[technical-seo-audit-checklist]] · [[geo-content-optimization-tactics]]
