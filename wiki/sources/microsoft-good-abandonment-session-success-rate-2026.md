---
type: source
tags: [seo, aeo]
date_published: 2026-11-01
date_ingested: 2026-12-05
origin: raw/studies/microsoft-good-abandonment-session-success-rate-2026.pdf
---

# Measuring User Success in Randomized Search Experiments: Interpreting Good Abandonment in Generative AI Search (Microsoft, arXiv 2026)

**Citation:** Hwang, Minha; Agrawal, Shavak; Chen, David; Wong, Carto;
Du, Xin; Wang, Tiannan; Buscher, Georg (Microsoft); Chen, Zheng
(Simplex AI). "Measuring User Success in Randomized Search
Experiments: Interpreting Good Abandonment in Generative AI Search."
arXiv:2611.01582v1 [cs.IR], 2026-11-01.
https://arxiv.org/pdf/2611.01582 (text:
`raw/studies/microsoft-good-abandonment-session-success-rate-2026.txt`)

A three-page industry paper from Microsoft's search team. The product
isn't named, but it is almost certainly Bing. It describes **Session
Success Rate (SSR)**, a metric for A/B tests on search pages where
AI answers often satisfy users without a click.

## Key takeaways

- **Click status doesn't tell you success.** In 6,904 human-labelled
  queries:
  - 53.2% of **abandoned** (no-click) queries were successful, which
    is "good abandonment".
  - 6.5% of **clicked** queries were unsuccessful.
  - The sample over-represents hard sessions (multi-query, mobile),
    so these are not population rates.
- **How SSR is built.** Trained judges label full sessions from
  privacy-protected interaction logs and video recordings. Those
  labels train models that score live traffic from:
  - query events (order, clicks, downstream engagement, timing);
  - on-page behavior (dwell, viewport visibility, scrolling);
  - semantic reformulations that signal struggle.

  No single signal decides. Long dwell means success only when it
  comes without heavy scanning and reformulation.
- **What success looks like.**
  - Clicked query: long downstream engagement, little result-page
    scanning, no struggling reformulation.
  - Abandoned query: meaningful engagement with the results page,
    little deep scanning, no immediate scroll down, no struggling
    reformulation.
- **Accuracy (out of sample):** 0.75 balanced accuracy at query
  level, 0.68 within abandoned queries (the old abandonment rule
  scored 0.45), and 0.68 at session level.
- **Used for ship decisions.**
  - Against Sessions per User in 12 experiments: agreed in 7,
    inconclusive in 4, disagreed in 1. Agreement was strongest for
    ranking experiments.
  - Across ~4,000 production experiments, SSR flagged significant
    movement about 2.5× as often. That allowed smaller traffic
    allocations and faster decisions.
- **Two ranking examples.**
  - Clicks improved, but predicted good abandonment fell, so the
    result was a tradeoff.
  - A click metric regressed, but good abandonment improved, so the
    result was mixed rather than a failure.
  - Both were sent back to "investigate and iterate", neither shipped
    nor rejected on clicks.
- **Query Success Rate (QSR)** is the per-query component. It splits
  movement into clicked and abandoned modes and finds which query
  segments drove a change.

## Caveats

- Short paper, and raw production counts are confidential (the 2.5×
  is a rounded ratio).
- Judges infer success from behavior; users weren't surveyed.
- Strongest evidence is for ranking and result-presentation changes.
  The data mixes answer-style and classic search, not generative-only.

## What this updated

- Created [[good-abandonment-and-search-success-metrics]].
- [[aio-ctr-impact]]: zero-click is not the same as failure; the
  engine is measuring on-page success.
- [[seo-reporting]]: don't read lower CTR on answer-heavy SERPs as
  failure on its own.
- [[search-intent-and-needs-met]] and
  [[llm-as-judge-behavioral-grounding]]: cross-links on
  human-grounded success evaluation.
