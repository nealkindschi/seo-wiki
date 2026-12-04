# Complete Crawler List For AI User-Agents (Nov 2026)

**Source:** https://www.searchenginejournal.com/complete-crawler-list-for-ai-user-agents-nov-2026/588766/
**Type:** Trade-press article (Search Engine Journal) with first-party server-log data
**Author:** Vahan Petrosyan, Director of Technology, SEJ
**Published:** 2026-12-01 (page also says "Last updated: November 28, 2026"; table note says Nov. 29)
**Accessed:** 2026-12-03
**Capture:** Crawler table converted from the page HTML with all rows, user-agent strings and links. Article prose is condensed into notes in our own words. Line breaks inside table cells are shown as " / " or collapsed.

## Context (notes)

- Agents need access to relevant sites; blocking legitimate crawlers can drop a business from what they use, while unmanaged crawlers can strain servers and raise hosting costs.
- Crawlers were matched against SEJ server logs or provider documentation. User-agent-only estimates are labeled separately from IP-verified activity.
- Cites Cloudflare CEO Matthew Prince (June 2026, https://x.com/eastdakota/status/2062212701414187452): bot traffic had passed human traffic.

## AI Crawler List (November 2026)

Crawls/day = average daily successful HTML downloads at SEJ, 2026-10-01 to 2026-11-29. Larger averages are rounded to tens or hundreds; "< 1" includes zero.

| Name | Purpose | Crawls/day | IP Verification | Robots.txt: Block A Folder | Full User Agent / Reference |
|---|---|---|---|---|---|
| [GPTBot](https://developers.openai.com/api/docs/bots) | Collects potential OpenAI training data | 790 | [Official IP list](https://openai.com/gptbot.json) | `User-agent: GPTBot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) |
| [ChatGPT-User](https://developers.openai.com/api/docs/bots) | Fetches pages for ChatGPT users | 11,100 | [Official IP list](https://openai.com/chatgpt-user.json) | User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control. | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot |
| [OAI-SearchBot](https://developers.openai.com/api/docs/bots) | Indexes pages for ChatGPT search | 4,400 | [Official IP list](https://openai.com/searchbot.json) | `User-agent: OAI-SearchBot Disallow: /private-folder/` | Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36; compatible; OAI-SearchBot/1.4; +https://openai.com/searchbot |
| [OAI-AdsBot](https://developers.openai.com/api/docs/bots) | Checks ChatGPT ad landing pages | < 1 | [Official IP list](https://openai.com/adsbot.json) | `User-agent: OAI-AdsBot Disallow: /private-folder/` | Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36 (compatible; OAI-AdsBot/1.0; +https://openai.com/adsbot) |
| [ClaudeBot](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Collects Claude model training data | 2,000 | [Official IP list](https://claude.com/crawling/bots.json) | `User-agent: ClaudeBot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +claudebot@anthropic.com) |
| [Claude-User](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Fetches pages for Claude users | 5,100 | [Official crawler IP list](https://claude.com/crawling/bots.json) / [Official outbound ranges](https://platform.claude.com/docs/en/api/ip-addresses) / Claude Code requests from users’ own devices remain unverified. | `User-agent: Claude-User Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-User/1.0; +claude-user@anthropic.com) |
| [Claude-SearchBot](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Indexes pages for Claude search | < 1 | [Official IP list](https://claude.com/crawling/bots.json) / No matching verified requests in this window. | `User-agent: Claude-SearchBot Disallow: /private-folder/` | Claude-SearchBot / Published token; full-user-agent observation not refreshed. |
| [Claude-Agent](https://support.claude.com/en/articles/18234133-how-do-anthropic-hosted-browsers-identify-themselves-when-they-browse-the-web-on-a-user-s-behalf) | Browses for users on Anthropic’s servers | Not measured | [Official IP list (SAIL)](https://claude.com/.well-known/sail) / Match the Claude-Agent service; this is separate from Anthropic’s crawler feed. | Manage hosted-browser access separately from the three crawler tokens. The cited page does not specify a robots.txt policy. | Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-Agent/1.0) Chrome/154.0.0.0 Safari/537.36 / Official example, not an IP-verified SEJ observation. Other browser-version details may change. |
| [Google-CloudVertexBot](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) | Owner-requested crawls for Vertex AI | < 1 | [Official IP list](https://developers.google.com/static/crawling/ipranges/common-crawlers.json) / No matching verified requests in this window. | `User-agent: Google-CloudVertexBot Disallow: /private-folder/` | Google-CloudVertexBot / Published token; full-user-agent observation not refreshed. |
| [Google-Extended](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) | Signals Gemini training and grounding preferences | Not applicable | No independent requests or IP list. | `User-agent: Google-Extended Disallow: /private-folder/` | Not applicable: robots.txt usage-control token; no separate HTTP user agent. |
| Gemini-Deep-Research | Seen with Gemini Deep Research | 26 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | Current robots.txt behavior not independently confirmed here. | Gemini-Deep-Research / Identifier retained for reference; no current IP-verified full user agent established. |
| Google | Specific Google product unknown | 20 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | Current robots.txt behavior not independently confirmed here. | Google / Identifier retained for reference; no current IP-verified full user agent established. |
| [Google-Agent](https://developers.google.com/crawling/docs/crawlers-fetchers/allow-google-agent) | Browses sites at users’ request | 3 | [Official IP list](https://developers.google.com/static/crawling/ipranges/user-triggered-agents.json) | User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control. | Google-Agent / Published token; full-user-agent observation not refreshed. |
| [Google-GeminiNotebook](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers) | Fetches user-supplied Gemini Notebook sources | 610 | [Official IP list](https://developers.google.com/static/crawling/ipranges/user-triggered-fetchers-google.json) | User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control. | Former identifier: Google-NotebookLM |
| [Bingbot](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0) | Powers Bing search and AI answers | 16,800 | [Official IP list](https://www.bing.com/toolbox/bingbot.json) | `User-agent: bingbot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) Chrome/116.0.1938.76 Safari/537.36 |
| [Applebot](https://support.apple.com/en-us/119829) | Search indexing; possible model training | 7,700 | [Official IP list](https://search.developer.apple.com/applebot.json) | `User-agent: Applebot Disallow: /private-folder/` | Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 (Applebot/0.1; +http://www.apple.com/go/applebot) |
| [Applebot-Extended](https://support.apple.com/en-us/119829) | Controls training on Applebot data | Not applicable | No independent requests or IP list. | `User-agent: Applebot-Extended Disallow: /private-folder/` | Not applicable: robots.txt usage-control token; no separate HTTP user agent. |
| [PerplexityBot](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) | Indexes pages for Perplexity search | 6,900 | [Official IP list](https://www.perplexity.ai/perplexitybot.json) | `User-agent: PerplexityBot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot) |
| [Perplexity-User](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) | Fetches pages for Perplexity users | < 1 | [Official IP list](https://www.perplexity.ai/perplexity-user.json) | User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control. | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user) |
| [Meta-ExternalAgent](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) | Collects pages for training or indexing | 5,200 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | `User-agent: meta-externalagent Disallow: /private-folder/` | meta-externalagent/1.1 / Official example, not an IP-verified SEJ observation. |
| [Meta-WebIndexer](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) | Indexes for Meta AI search | 22,300 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | `User-agent: meta-webindexer Disallow: /private-folder/` | meta-webindexer/1.1 / Official example, not an IP-verified SEJ observation. |
| [Meta-ExternalFetcher](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) | Fetches links for users and agents | 150 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control. | meta-externalfetcher/1.1 / Official example, not an IP-verified SEJ observation. |
| [Meta-ExternalAds](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) | Supports advertising and business tools | 190 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | `User-agent: meta-externalads Disallow: /private-folder/` | meta-externalads/1.1 / Official example, not an IP-verified SEJ observation. |
| [facebookexternalhit](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) | Creates previews for shared links | No separate daily count. | The string alone doesn’t confirm a request came from Meta. | `User-agent: facebookexternalhit Disallow: /private-folder/` Meta may still fetch blocked URLs for security or integrity checks. | In my Meta AI chat test: / Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_1) AppleWebKit/601.2.4 (KHTML, like Gecko) Version/9.0.1 Safari/601.2.4 facebookexternalhit/1.1 Facebot Twitterbot/1.0 / Meta’s examples for link previews: / facebookexternalhit/1.1 (+http://www.facebook.com/externalhit_uatext.php) / facebookexternalhit/1.1 |
| [Bytespider](https://zhanzhang.toutiao.com/) | ByteDance-linked crawler | 970 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | Current robots.txt behavior not independently confirmed here. | Bytespider / Identifier retained for reference; no current IP-verified full user agent established. |
| [Amazonbot](https://developer.amazon.com/docs/amazonbot/amazonbot.html) | Improves services; possible model training | 43,400 | [Official IP list](https://developer.amazon.com/amazonbot/ip-addresses/) | `User-agent: Amazonbot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Amazonbot/0.1; +https://developer.amazon.com/support/amazonbot) Chrome/119.0.6045.214 Safari/537.36 |
| [Amzn-SearchBot](https://developer.amazon.com/docs/amazonbot/amazonbot.html) | Indexes pages for Amazon search | 10 | [Official IP list](https://developer.amazon.com/amazonbot/searchbot-ip-addresses/) | `User-agent: Amzn-SearchBot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Amzn-SearchBot/0.1) Chrome/119.0.6045.214 Safari/537.36 |
| [Amzn-User](https://developer.amazon.com/docs/amazonbot/amazonbot.html) | Fetches pages for Amazon users | 8 | [Official IP list](https://developer.amazon.com/amazonbot/live-ip-addresses/) | User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control. | Amzn-User |
| [DuckAssistBot](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot) | Finds sources for DuckDuckGo answers | 780 | [Official IP list](https://duckduckgo.com/duckassistbot.json) | `User-agent: DuckAssistBot Disallow: /private-folder/` | DuckAssistBot/1.2; (+http://duckduckgo.com/duckassistbot.html) |
| [MistralAI-User](https://docs.mistral.ai/robots) | Fetches pages for Mistral users | 29 | [Official IP list](https://mistral.ai/mistralai-user-ips.json) | `User-agent: MistralAI-User Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-User/1.0; +https://docs.mistral.ai/robots) |
| [MistralAI-Index](https://docs.mistral.ai/robots) | Indexes pages for Mistral search | < 1 | [Official IP list](https://mistral.ai/mistralai-index-ips.json) / No matching verified requests in this window. | `User-agent: MistralAI-Index Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-Index/1.0; +https://docs.mistral.ai/robots) / Official example, not an IP-verified SEJ observation. |
| [MistralAI-Training](https://docs.mistral.ai/robots) | Collects Mistral model training data | < 1 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | `User-agent: MistralAI-Training Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-Training/1.0; +https://docs.mistral.ai/robots) / Official example, not an IP-verified SEJ observation. |
| [ExaSearchBot](https://crawler.exa.ai/) | Indexes pages for Exa search | 12,500 / User-agent estimate, not IP-verified. | [Official signed-request verification](https://crawler.exa.ai/); unavailable in these logs. | `User-agent: ExaSearchBot Disallow: /private-folder/` | Mozilla/5.0 (compatible; ExaSearchBot/1.0; +https://crawler.exa.ai/) / Official example, not an IP-verified SEJ observation. / Related: [ExaUser](https://exauser.crawler.exa.ai/) (user requests), [ExaSearchBot-Images](https://images.crawler.exa.ai/) (images). |
| [Webz.io](https://webz.io/blog/company/from-omgilibot-to-the-webzbot-duo-a-powerful-leap-for-ethical-and-comprehensive-data-collection/) | Collects and structures web data AI systems may use | < 1 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | Current robots.txt behavior not independently confirmed here. | webzio / Identifier retained for reference; no current IP-verified full user agent established. |
| [Diffbot](https://www.diffbot.com/docs/crawl/faq/robots-txt) | Feeds Diffbot search and Knowledge Graph | < 1 / User-agent estimate, not IP-verified. | No official crawler IP list verified. | User-agent: Diffbot / Disallow: /private-folder/ / Diffbot says its crawls honor robots.txt by default; configured or agreed exceptions can apply. | Diffbot / Published token; no current IP-verified full user agent established. |
| [ICC-Crawler](https://ucri.nict.go.jp/en/icccrawler.html) | Supports AI and multilingual research | < 1 | [Official IP list](https://ucri.nict.go.jp/en/icccrawler.html) | `User-agent: ICC-Crawler Disallow: /private-folder/` | ICC-Crawler/3.0 (Mozilla-compatible; ; https://ucri.nict.go.jp/en/icccrawler.html) |
| [CCBot](https://commoncrawl.org/ccbot) | Builds open datasets reused in AI | 300 | [Official IP list](https://index.commoncrawl.org/ccbot.json) | `User-agent: CCBot Disallow: /private-folder/` | CCBot/2.0 (https://commoncrawl.org/faq/) |
| [Reflectionbot](https://reflection.ai/legal/reflectionbot) | Collects pages for model development | Not measured | [Official IP ranges](https://reflection.ai/bot/ips.json) | `User-agent: Reflectionbot Disallow: /private-folder/` | Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Reflectionbot/1.0; +https://reflection.ai/bot) Chrome/151.0.0.0 Safari/537.36 / Observed in SEJ logs by user-agent name, not IP-verified. At least 34,958 requests used this name from October 1 to November 29, 2026. |
| [ElevenlabsCrawler](https://elevenlabs.io/docs/bots) | Collects potential ElevenLabs training data | Not measured | ElevenLabs does not list crawler IP ranges in its bot documentation. | `User-agent: ElevenlabsCrawler Disallow: /private-folder/` | Mozilla/5.0 (compatible; ElevenlabsCrawler/1.0; +https://elevenlabs.io/docs/bots) / Observed in SEJ logs by user-agent name, not IP-verified. At least 104,810 requests used this name from October 1 to November 29, 2026. |
| GrokBot-LinkPreview | Fetches links for Grok users | Not measured | Not IP-verified. | Not confirmed for this fetcher. | GrokBot-LinkPreview/1.0 / We saw this string in a later Grok test. |

## Notes under the table

- ChatGPT-User was identified by matching that user agent against OpenAI's published IP ranges (https://openai.com/chatgpt-user.json), because anyone can copy the name.
- Meta-ExternalAgent and ExaSearchBot appeared in logs but their IPs could not be verified, so totals are user-agent estimates.
- Reflectionbot and ElevenlabsCrawler "at least" figures count all requests under those names (including other files and failed requests); they are period minimums, not daily rates.
- Tip: don't firewall-block everything named ChatGPT-User. To cut load, review URLs verified crawlers keep requesting and retire obsolete product pages; this can also reduce wasted Googlebot crawling. Count all crawler requests to those URLs, not only successful downloads.
- Illustration (hypothetical): 50-100 AI crawler requests per URL per month = 600-1,200 per year; across 100,000 obsolete product pages, 5-10 million per month or 60-120 million per year.

## Which bots crawl SEJ, and which platforms send readers

GA4 visitors attributed to each platform, divided by IP-verified requests (all requests, not only successful HTML downloads), 2026-10-01 to 2026-11-29. Not click-through rates, since GA4 can't tie a visitor to a request. Recent GA4 counts are preliminary.

| Comparison | Platform | Requests counted | Visitor-to-request ratio |
|---|---|---|---|
| Search + user fetches | ChatGPT | ChatGPT-User + OAI-SearchBot | 0.58% |
| Search + user fetches | Claude | Claude-User + Claude-SearchBot (only the user fetcher made verifiable requests) | 0.04% |
| Search + user fetches | Perplexity | PerplexityBot only | 0.09% |
| Automatic crawls only | Google | Googlebot | 23.16% |
| Automatic crawls only | Bing | Bingbot | 1.36% |
| Automatic crawls only | ChatGPT | search + training crawls | 1.31% |
| Automatic crawls only | Perplexity | search crawls | 0.09% |
| Automatic crawls only | Claude | search + training crawls | 0.08% |

- Google's ratio is about 18x ChatGPT's automatic-crawler ratio.
- Cites Ahrefs benchmarks (https://ahrefs.com/benchmarks/ai-vs-search): Google sent tracked sites fewer visitors in October than September, still more than all other search engines and AI assistants in the study combined.

## How to check what's crawling your server

- Find access logs via the host dashboard, SFTP or support; on Linux/Apache commonly /var/log/apache2/access.log.
- SEJ analyzes logs with Claude Code or Codex and reports to advertisers which AI agents fetched sponsored articles.
- Chart (alt text): verified AI agents averaged 195 HTML fetches per sponsored article in week one and 77.3 on day one; ChatGPT-User averaged 83 fetches per article across six posts.

## How to verify legitimate vs. fake bots

- User agents are trivially spoofed, e.g.:

```
curl -A 'Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +claudebot@anthropic.com)' https://example.com
```

- Most reliable check: compare the request IP with officially declared IP lists; allow matches, block the rest.
- Firewalls can allowlist verified IPs and block impersonators (example given: WordPress Wordfence plugin allowlist plus custom user-agent blocking rules).
- Article states IP addresses can also be spoofed, in which case a fake request can't be blocked this way.

## Conclusion

- Blocking a whole provider to relieve server load can have business costs: a firewall rule aimed at GPTBot can also catch ChatGPT-User, so ChatGPT can't open a product page for a shopper.
- Cites Shopify (https://www.shopify.com/enterprise/blog/ai-search-insights): AI-referred orders grew nearly 13x year over year in Q1 2026; among visits starting on a product page, AI referrals converted nearly 50% higher than organic search referrals; AI search orders had 14% higher average value than organic search orders.
- SEO/GEO staff should surface the trade-off to the business and get executive approval before a block ships.
- To stop training crawls but keep shoppers: disallow GPTBot on product pages in robots.txt, leave OAI-SearchBot and ChatGPT-User alone. Some user-triggered fetchers may ignore robots.txt; enforce real denial at server or firewall.
- After rule changes, confirm OAI-SearchBot still reaches pages meant to stay open: if requests stop, recheck robots.txt; if requests are denied, check server or firewall.
