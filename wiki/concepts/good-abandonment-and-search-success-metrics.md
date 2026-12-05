---
type: concept
tags: [seo, aeo]
updated: 2026-12-05
---

# Good Abandonment and Search Success Metrics

**Good abandonment** is a search that ends without a click because
the results page, now often an AI answer, already satisfied the user.
**Bad abandonment** is a search that ends without a click because the
user gave up. Clicks alone can't tell them apart, and as answers move
onto the results page, clicks become a worse proxy for whether search
worked.

## What the engine is measuring

Per [[microsoft-good-abandonment-session-success-rate-2026]] (Microsoft
search team, almost certainly Bing):

- In a human-labelled sample of 6,904 queries, **53% of no-click
  queries were successes** and **6.5% of clicked queries were
  failures**. The sample oversamples hard sessions, so these are not
  population rates.
- Microsoft built **Session Success Rate (SSR)** to judge A/B
  experiments. Trained judges labelled whole sessions from interaction
  logs and screen recordings, and models trained on those labels score
  live traffic.
- **Signals for a successful no-click query:** real engagement with the
  results page, little deep scanning, no immediate scroll down, and no
  struggling reformulation.
- **Signals for a successful click:** long engagement after the click,
  little scanning first, and no reformulation afterward.
- **No single signal decides.** Long dwell means success with little
  scanning and failure with heavy scanning and reformulation.
- **SSR informs ship decisions across ~4,000 experiments.** In two
  ranking tests, click metrics pointed one way and good abandonment the
  other. Neither was shipped or rejected on clicks alone.

## Why it matters for SEO/AEO

- **The engine doesn't treat zero-click as failure.** A ranking or
  layout change that answers more queries on the page, and so sends
  you fewer clicks, can count as a *win* in the engine's own metrics.
  Expect the trend behind [[aio-ctr-impact]] to continue, not reverse.
- **Pogo-sticking and reformulation are failure signals** in these
  models, in line with long-held SEO intuition. A click that leads to
  a quick return and a rewritten query counts against success.
- **Your reporting needs the same split.** Lower CTR on queries that
  now carry an AI answer can be good abandonment that still builds
  brand exposure. See [[seo-reporting]] and the citation-vs-mention
  distinction in [[ai-citation-landscape]].
- **Human-grounded evaluation is the trend.** Spotify grounds LLM
  judges in behavior ([[llm-as-judge-behavioral-grounding]]). Baidu
  replaces click supervision with answer-level feedback
  ([[ai-search-context-construction]]). Google uses human raters'
  Needs Met scale ([[search-intent-and-needs-met]]). All three measure
  whether the need was met, not whether a link was clicked.

## Caveats

- One short paper with confidential production counts.
- It shows how one engine evaluates experiments. It doesn't show what
  any ranking system optimizes in production.

## Related

- [[aio-ctr-impact]]
- [[ai-traffic-scale-vs-hype]]
- [[google-search-traffic-attribution]]
