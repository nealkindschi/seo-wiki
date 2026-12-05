---
type: playbook
tags: [aeo]
updated: 2026-12-05
---

# AI Visibility Measurement Checklist

**Why / when to use this:** before you report, buy, or compare any AI
citation rate, citation stability figure, share of voice or "AI
visibility score", whether from your own tracking, a vendor dashboard
or a published study. Every such number is an average over choices
that are usually left unstated, and two numbers are rarely comparable.
Based on [[elementera-measuring-ai-search-visibility-2026]]; the
background is on [[ai-answer-volatility]].

## Designing a tracking panel

1. **Run each query at least twice per occasion** (same day, same
   settings, cache defeated). With one run you can't tell sampling
   noise from real change. Same-day runs agree on only about 2/3 of
   cited URLs in AI Overviews and about 30% of domains in ChatGPT.
2. **Measure the noise floor and report it next to any change.** A
   drop smaller than the same-day disagreement is not a finding.
3. **Spread occasions out.** Use several occasion pairs at each lag
   that don't share a start day, and a span several times longer than
   the horizon you care about.
4. **Don't trust zero-from-three.** Zero citations in 3 runs is
   compatible with a true per-run rate above 50%. A single spot-check
   says almost nothing.
5. **Track core vs. fringe.** Report presence by how many occasions a
   source appeared on (a recurrence curve), not one "stable" threshold.

## Reporting checklist (declare all 11)

- [ ] **Grain:** URL, host or registrable domain, and the
      canonicalization rules.
- [ ] **Metric:** retention (with which occasion is the anchor),
      Jaccard or another overlap measure; whether rank is used.
- [ ] **Union convention and runs per occasion:** a single run, or the
      union of k runs. If k = 1, state that the noise floor isn't
      identified.
- [ ] **Occasions and span:** first and last dates, the layout, and the
      number of independent occasion pairs at each lag.
- [ ] **Collapse rule:** how several occasions become one label (for
      example "cited on any" vs "at least two"). This alone moved one
      panel's headline 3×.
- [ ] **Inference:** whether intervals resample occasions as well as
      queries. Query-only intervals are falsely narrow.
- [ ] **Missing outcomes:** how failed captures and answers with no
      sources were scored. Scoring failures as "not cited" adds fake
      churn.
- [ ] **Query population:** how queries were chosen and weighted, and
      whether results are per query or pooled.
- [ ] **Capture path:** engine, interface or API, reported model,
      locale, device, data provider, and parser.
- [ ] **Conditioning:** whether a rate is conditioned on appearing in
      the rendered list, and whether funnel stages are really nested
      on the fields used.
- [ ] **Extrapolation:** flag any horizon beyond the observed span.
      Log-linear decay projections bias downward.

## Red flags in vendor or study numbers

- "Cited X% of retrieved sources" computed from an exposed
  search-results field. On ChatGPT's interface that field barely
  overlaps the cited list; on Perplexity and Gemini it is identical to
  it. See the conflict on [[ai-citation-landscape]].
- Engines pooled into one score (different engines cite different
  sources for the same query).
- Day-over-day changes reported without a same-day baseline.
- Half-lives or "30-day retention" projected from a one-week panel.
- Claims that a metric shows the *effect* of an optimization. These
  observation-process numbers can't identify action effects.

## Stage-level tracking (from the stage model)

Per [[ai-visibility-stage-model]]:

- [ ] Track **own-domain citations and brand mentions separately**,
      per engine. The gap between them is diagnostic.
- [ ] Record **fan-out queries** where exposed, and whether any name
      the brand.
- [ ] Keep **run history** per prompt. Past mention rate is a strong
      predictor of the next run, so a one-off snapshot hides it.
- [ ] Log **model version**, since baselines shift across versions.
- [ ] Track **third-party pages that mention the brand**, not only
      owned URLs.

## Related

[[ai-answer-volatility]] · [[google-ai-search-visibility-measurement]]
(Google's first-party reporting) · [[seo-reporting]] ·
[[ai-visibility-content-gap-audit]] · [[query-fanout]]
