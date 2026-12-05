---
type: playbook
tags: [seo]
updated: 2026-12-05
---

# Controlling AI Feature Inclusion (Google Search)

**Why/when to use this:** Use this when you want to *limit or exclude*
your content from Google's AI Overviews/AI Mode — the opposite goal of
[[geo-content-optimization-tactics]], which is about maximizing
inclusion. Relevant if you have content you don't want summarized/quoted
directly in an AI-generated answer (e.g. to preserve click-through, or
for licensing/legal reasons).

Per [[google-ai-features-appearance-guide]], these are the available
controls:

## Options, from most to least aggressive

1. **`noindex`** — removes the page from Google Search entirely,
   including AI features. Use only if you don't want the page in Search
   at all, not just excluded from AI summaries.
2. **`robots.txt` disallow** — blocks Googlebot from crawling the page
   entirely. Also removes it from regular Search results, not just AI
   features.
3. **`nosnippet`** — prevents Google from showing any text/video snippet
   for the page anywhere in Search, including AI features, while the page
   can still be indexed and linked to.
4. **`data-nosnippet`** — HTML attribute for excluding specific sections
   of a page from snippets, without affecting the rest of the page.
5. **`max-snippet:[number]`** — caps the snippet length Google can show,
   including within AI features, without fully disabling snippets.

## Gemini training and grounding is a separate control

`Google-Extended` in robots.txt governs use of Google-crawled content
for Gemini training and for grounding in Google's generative products
outside Search. Per Google's documentation (checked 2026-12-03) it does
not affect Search inclusion or ranking, so it won't keep you out of AI
Overviews or AI Mode. See [[ai-crawlers-and-user-agents]].

## Checklist

- [ ] Do you want the page out of Search entirely, or just out of
      AI-generated summaries? (`noindex`/`robots.txt` vs. `nosnippet`)
- [ ] Is it the whole page or just specific sections that shouldn't be
      quoted? (`nosnippet` vs. `data-nosnippet`)
- [ ] Would capping snippet length (`max-snippet`) meet your goal instead
      of a full block, preserving more visibility?

## Measuring the effect

Per [[google-ai-features-appearance-guide]], AI-feature traffic shows up
in Search Console's Performance report under the **"Web"** search type —
use this to check whether your control directives are having the
intended effect, and to see baseline AI-feature click volume before
applying any restriction.

Since June 2026 Search Console also has dedicated generative AI
performance reports, which gained clicks and average CTR on 2026-12-01
([[google-search-generative-ai-insights-2026]]). Use them to isolate
the effect; see [[google-ai-search-visibility-measurement]].

## See also

- [[technical-seo-audit-checklist]] — the opposite goal: verifying AI
  crawlers (GPTBot, ChatGPT-User, Claude-User, etc.; this line
  previously named the older `Claude-Web`) *aren't
  accidentally* blocked in robots.txt, for sites that want inclusion
  rather than exclusion.
- [[generative-engine-optimization]] — the parent concept, and the
  opposite strategic default: most of this wiki is about *getting*
  included in generative answers, whereas this playbook covers the
  cases where you deliberately don't want to be.
- [[robots-txt-strategy]] — the crawl-control-vs-indexing-control
  distinction that determines which directive actually achieves your
  goal here.

## Supporting sources

Sources that fed this page but aren't cited inline above:

- [[ahrefs-beginner-guide-technical-seo]]: source of the AI search technical risks (JS rendering, third-party blocking, hallucinated URLs).
- [[sej-ai-user-agents-crawler-list-2026]]: current AI crawler names; replaced the outdated `Claude-Web` reference.
- [[semrush-technical-seo-checklist]]: AI crawler access checks in a full technical audit.
