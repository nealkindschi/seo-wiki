---
type: source
tags: [aeo, seo]
date_published: 2026-02-18
date_ingested: 2026-12-05
origin: raw/studies/sourcebench-ai-answer-source-quality-2026.html
---

# SourceBench: Can AI Answers Reference Quality Web Sources? (UC San Diego / GenseeAI, arXiv 2026)

**Citation:** Jin, Hexi; Liu, Stephen; Li, Yuheng; Malik, Simran;
Zhang, Yiying (University of California, San Diego; GenseeAI Inc.).
"SourceBench: Can AI Answers Reference Quality Web Sources?"
arXiv:2602.16942v1 [cs.AI], 2026-02-18.
https://arxiv.org/html/2602.16942v1 (text:
`raw/studies/sourcebench-ai-answer-source-quality-2026.txt`)

A benchmark that scores the **web pages AI answers cite**, not the
answer text. 100 queries (20 each: shopping, multi-hop reasoning,
fact-checking, argumentative, social Q&A) were sent to 12 systems:
GPT-5, GPT-4o, Gemini 3 Pro / 3 Flash / 2.5 Flash, Grok 4.1 Fast,
Claude Sonnet 4.5, Perplexity Sonar Pro, Google Search (top 5), and
the AI search APIs Exa, Tavily and Gensee. 3,996 cited pages were
scored 1–5 by an LLM judge calibrated on 45 human-labelled pages
(mean error within 0.5 of human graders on every rubric).

## The eight rubrics

Useful as a page-level checklist ([[e-e-a-t-and-page-quality]]):

| Group | Rubric | A 5 looks like |
|---|---|---|
| Content | Content relevance (CR) | Fully resolves the need; no further lookup |
| Content | Factual accuracy (FA) | Verifiable claims, cited, primary sources preferred |
| Content | Neutrality (NE) | Neutral delivery; no single agenda pushed |
| Meta | Freshness (FR) | Clearly dated/maintained for the query's time context |
| Meta | Ownership accountability (OA) | Transparent owner, funding, contact |
| Meta | Author accountability (AA) | Named author with verifiable credentials |
| Meta | Domain authority (DA) | Established reputation |
| Meta | Layout clarity (LC) | Readable; ads/overlays don't obstruct content |

## Key takeaways

- **GPT-5 cited the highest-quality sources** (weighted 89.1/100),
  first on six of eight rubrics and every query type. Its edge was
  in ownership, author and domain authority: it appears to prefer
  accountable sources even when content is similar. Grok 4.1 Fast
  (83.4) and Gensee (81.8) followed on content relevance. Perplexity
  Sonar Pro had the lowest neutrality (3.62). Tavily ranked last.
- **Google's top 5 placed 7th of 12.** It scored higher content
  relevance than GPT-5 and the best layout clarity of all systems,
  but the **lowest freshness**.
- **The best AI sources are mostly not on Google's first page.** Only
  16% of GPT-5's cited sources appeared in Google's top results.
  Tavily, the worst system, had the highest overlap (55%). Most
  others were 21–45%. The authors read this as AI search finding
  "buried" evidence that keyword ranking misses.
- **Two clusters of correlated rubrics.** Accountability metrics move
  together, ownership and domain authority most strongly. Content
  metrics move together too. **Freshness correlated with nothing**,
  so a page's recency says nothing about its other qualities.
- **Query type matters.** Shopping citations scored highest on
  freshness and accuracy but lowest on layout clarity (cluttered
  retail pages). Fact-checking queries pulled the most authoritative
  sources but the oldest. Multi-hop reasoning got the lowest content
  relevance from every system.
- **Source quality tracks answer quality.** On HotpotQA, factual
  accuracy of sources correlated with answer correctness (author
  accountability correlated negatively). On DebateQA, overall source
  quality largely determined perspective diversity.
- **A better search tool can beat a reasoning model.** DeepSeek's
  non-reasoning chat model with a strong search tool (Gensee) beat
  DeepSeek's reasoning model with a weak one (Tavily): 76.0 vs 75.8,
  with 70.1 for chat + Tavily. Reasoning helped most with the weak
  tool, by spotting missing requirements and re-searching.

## Caveats

- Small benchmark: 100 queries and 45 human-labelled pages.
  Single-run scores, no confidence intervals. Several gaps are a few
  points apart.
- **Conflict of interest:** the corresponding author is affiliated
  with GenseeAI, and Gensee ranks 3rd and is the "high-quality" tool
  in the DeepSeek experiment.
- Scores come from an LLM judge (Qwen-Plus, few-shot). "Domain
  authority" is the judge's view of reputation, not a Moz/Ahrefs
  metric.
- Measures which sources get cited, not how a publisher gets cited.
  Its SEO value is indirect: it shows the page traits the
  best-performing engines appear to select for.

## What this updated

- [[ai-source-selection-biases]] (created): accountability vetting as
  a selection preference; engines differ in source-quality profile.
- [[e-e-a-t-and-page-quality]]: SourceBench's eight rubrics as an
  AI-era source-quality checklist.
- [[ai-citation-landscape]]: overlap of AI citations with Google's top
  results; freshness is independent of other quality signals (context
  on the freshness conflict).
- [[geo-content-optimization-tactics]]: accountability signals and
  layout clarity in the citation checklist.
