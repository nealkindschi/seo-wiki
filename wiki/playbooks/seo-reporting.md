---
type: playbook
tags: [seo, aeo]
updated: 2026-12-05
---

Why / when to use this: use when setting up or refreshing recurring
stakeholder/client reporting — turns scattered tool data (GSC, GA4,
rank tracking, AI Visibility, backlinks, site audit) into one
consistent, business-facing narrative. Reporting now explicitly
includes AI-search performance alongside traditional metrics, not as a
separate initiative.

## What an SEO report is now

"An overview of selected metrics that illustrate a website's
performance in regular search **and** AI search" — AI Visibility (a
1-100 score, brand mentions, citation counts) is a standard reporting
section in current practice, not optional or experimental.

## Metrics to include

- Organic clicks (traffic from search results)
- AI Visibility score, brand mentions, and citation counts
- Click-through rate (CTR)
- Conversion rate
- Keyword rankings
- Backlinks and referring domains
- Site health / technical indicators

## Data sources, mapped to metric

- **Google Search Console** (Performance > Search Results) — organic
  clicks, average CTR, page-level export.
- **Search Console generative AI reports** — AI clicks, impressions,
  CTR and query-group impression share for Google surfaces
  ([[google-ai-search-visibility-measurement]]).
- **AI Visibility tooling** — AI Visibility score, brand mentions,
  citation counts.
- **Google Analytics 4** (Reports > Engagement > Landing page, filtered
  to organic) — conversions.
- **Organic Traffic Insights** (or equivalent) — de-anonymizes
  "not provided" keyword data by page.
- **Rank/position tracking** — weekly automated ranking updates.
- **Backlink tooling** — referring domains, new/lost backlinks,
  Authority Score/Domain Rating trend.
- **Site audit tooling** — crawlability, performance, and UX health
  across 100+ technical factors.

## Report structure

Executive summary → traffic overview → AI Visibility data → keyword
performance → conversions and ROI → backlink analysis → content
performance → technical health status → recommended actions.

## Presentation best practices

- Use a logical structure aligned to business goals, not a raw metrics
  dump.
- Explain **why** a metric changed and what caused the movement — don't
  just report the delta.
- Keep a consistent cadence (weekly, monthly, or quarterly — monthly is
  most common).
- End on actionable positives and next steps, not just a list of
  problems.
- Use data visualizations to simplify complex or multi-metric sections.
- Don't present lower CTR on AI-answer-heavy queries as failure on its
  own. Search engines now count on-page answer consumption ("good
  abandonment") as success. Pair CTR with impressions, AI mentions,
  and branded-search lift. See
  [[good-abandonment-and-search-success-metrics]].

## Automation

Drag-and-drop/widget-based reporting tools can pull from multiple data
sources into one dashboard, schedule automated report generation, and
handle recurring email delivery — worth setting up once cadence and
structure are settled, rather than rebuilding the report manually each
period.

## Checklist

- [ ] Report includes both traditional metrics and AI Visibility
      metrics.
- [ ] Structure follows: summary → traffic → AI visibility → keywords →
      conversions/ROI → backlinks → content → technical health →
      actions.
- [ ] Each significant metric change has a stated cause, not just a
      number.
- [ ] AI visibility is reported as presence/share over a period (per
      engine), not single-run screenshots or "ranked #1 in ChatGPT".
      Exact AI answers almost never repeat day to day; leaders do
      persist ([[ai-answer-volatility]]).
- [ ] Report ends with recommended next actions, not only problems.
- [ ] Cadence is fixed and consistent across reporting periods.
- [ ] Where GA4 organic and Search Console clicks are both shown, the
      gap is labeled as expected (blocked tracking, blank referrers,
      redirects, paid traffic in analytics) and channel rules are
      checked first ([[google-search-traffic-attribution]]).
- [ ] Automated/scheduled delivery set up if this is a recurring
      report.

## See also

- [[generative-engine-optimization]] and [[ai-visibility-correlation-factors]]
  — background on what AI Visibility metrics actually measure.
- [[ai-answer-volatility]] — why AI visibility needs window-based
  measurement.
- [[ai-visibility-measurement-checklist]] — what any AI citation or
  visibility number must declare before it can be compared.
- [[seo-competitive-analysis]] — competitor benchmarking data that can
  feed into the same report.
- [[google-search-traffic-attribution]] — Google's referrer values and
  why analytics won't match Search Console.
- [[keyword-mapping-and-cannibalization]] — the keyword-ranking data
  source for the keyword-performance section.

See [[semrush-seo-report]] for the full source writeup.

## Supporting sources

Sources that fed this page but aren't cited inline above:

- [[detailed-ai-volatility-2026]]: why AI visibility needs window-based measurement.
- [[google-identify-search-traffic]]: why analytics and Search Console numbers differ.
- [[google-search-generative-ai-insights-2026]]: the Search Console generative AI reports (2026-12-01).
