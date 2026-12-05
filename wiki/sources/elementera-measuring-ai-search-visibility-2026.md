---
type: source
tags: [aeo]
date_published: 2026-11-26
date_ingested: 2026-12-05
origin: raw/studies/elementera-measuring-ai-search-visibility-2026.html
---

# Measuring AI Search Visibility for AEO and GEO (Elementera, arXiv 2026)

**Citation:** Mehri, Soroush; Mehrbod, Mehrdad; Ebadi, Mojtaba;
Gomrokchi, Maziar (Elementera AI). "Measuring AI Search Visibility for
AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews
and Perplexity Measure." arXiv:2611.36697v1 [cs.IR], 2026-11-26.
https://arxiv.org/html/2611.36697v1 (text with math:
`raw/studies/elementera-measuring-ai-search-visibility-2026.txt`)

A methods paper. It defines what citation-rate, citation-stability and
visibility-score numbers estimate, proves what study designs can
identify, and illustrates the results with July 2026 captures from
ChatGPT, AI Overviews, Perplexity and Gemini (via DataForSEO and the
APIs) plus a simulation. It claims nothing about the effect of
AEO/GEO actions.

## Key takeaways

- **Every citation number is an average of one quantity**: the
  probability a source is shown for a query, through a capture path,
  on an occasion and draw. Numbers average over five "rungs": draws,
  occasions, queries, capture paths (engine, interface, locale,
  provider, parser), and the engine's own query fan-out. Two figures
  can disagree with no disagreement about the engines at all.
- **The fan-out rung can't be removed by any outside observer.** A
  change in how an engine expands a query looks exactly like citation
  drift. Exposed sub-query lists (ChatGPT, Gemini) are lower bounds.
- **Most observed churn is draw noise.** One draw per occasion can't
  separate "engine resamples each request" from "membership changes
  daily". You need at least 2 draws per query per occasion. Evidence:
  - ChatGPT (100 queries × 12 occasions × 3 draws): Jaccard
    similarity of cited-domain sets was 0.30 between same-occasion
    draws and 0.28 across days. 66% of variance was within-occasion
    redraws and under 4% was day or occasion effects.
  - AI Overviews: a raw per-wave exit rate of 0.457 deconvolved to
    about 0.045 latent exit (the authors' review of this is
    incomplete).
- **Same-day noise floor:** two identical AI Overview requests on the
  same day agreed on about two-thirds of cited URLs (0.66) and domains
  (0.69).
- **Core vs. fringe, not URL vs. domain.** Sources present on all 3
  early days were present on the last day 82–84% of the time; one-day
  sources only 15–18%. This held at both URL and domain grain, so the
  folk claim "URLs churn, domains persist" didn't hold.
- **Definitions move headlines more than 3×.** "Cited on any of 11–13
  waves" labelled 72% of cells, vs 19% single-wave and 33% for
  "at least two". Stable-core size depends heavily on the threshold:
  report the whole curve.
- **Query-only bootstrap intervals are too narrow.** Occasion effects
  are shared across queries, so coverage tends to zero as queries are
  added. Resample occasions too.
- **Log-linear decay projections are biased downward**, and
  normalizing by the noise floor doesn't change a free-intercept fit's
  rate. Their own preregistered "28-day retention" projection failed
  identification, and they published that failure.
- **The rendered citation list is attribution written with the
  answer, not the retrieval pool.** On ChatGPT's scraped interface,
  only 5 of 604 credited URLs appeared in the exposed
  `search_results` (1,481 URLs). On Perplexity Sonar and Gemini
  grounding, the "candidate" and "credited" fields were identical.
  Conditioning on the rendered list is conditioning on a collider, and
  the resulting bias doesn't shrink with more data or better parsing.
  "Cited given retrieved" rates computed from such fields aren't
  conditional probabilities.
- **AIO vs. top 10:** across a non-branded US commercial panel, more
  than half of the sites AI Overviews cited weren't in Google's top 10
  (a pooled statement about that panel).
- **What can identify admission:** controlled apparatus (GEO lab
  studies), publisher-side server logs of answer-time fetches, and
  contract tests that try to make API fields diverge.
- **11-item reporting checklist**, filed as
  [[ai-visibility-measurement-checklist]].

## Caveats

- Authors sell AI-visibility measurement.
- Empirical exhibits are small (18–150 queries, July 2026) and mostly
  illustrative. The latent-exit figure is under internal review.
- The ChatGPT field finding is one capture path (DataForSEO scraper).

## What this updated

- Created [[ai-visibility-measurement-checklist]].
- [[ai-answer-volatility]]: added a draw-noise section.
- [[ai-citation-landscape]]: new conflict on retrieved-vs-cited
  funnel rates; added a supporting citation to the top-10 conflict.
- [[google-ai-search-visibility-measurement]] and [[seo-reporting]]:
  added cross-links.
