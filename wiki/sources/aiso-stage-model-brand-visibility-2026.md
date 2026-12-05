---
type: source
tags: [aeo]
date_published: 2026-09-19
date_ingested: 2026-12-05
origin: raw/studies/aiso-stage-model-brand-visibility-2026.html
---

# From Prompt to Recommendation: A Fitted Stage Model of Brand Visibility in AI Search (Aiso, arXiv 2026)

**Citation:** Tannenbaum, Benjamin (Aiso Boost Ltd.). "From Prompt to
Recommendation: A Fitted Stage Model of Brand Visibility in AI
Search." arXiv:2609.23162v1 [cs.IR], 2026-09-19.
https://arxiv.org/html/2609.23162v1 (text with math:
`raw/studies/aiso-stage-model-brand-visibility-2026.txt`)

The sixth paper in the author's series on AI-search measurement. It
asks what makes a brand appear in a GPT or Gemini answer, using three
small cohorts plus one large monitoring panel: 34,960 unbranded
prompt-engine runs across 75 anonymized client projects (2,854
prompts, June–September 2026). Everything is observational. The author
says the model is diagnostic, not a description of how the engines
work.

## Key takeaways

- **The model:** AI visibility ≈ Prior + (1 − Prior) × Match ×
  Exposure × Selection. Each term is a separate failure point:
  - **Match:** does a page actually answer the real request?
  - **Exposure:** does the engine's search surface brand-supporting
    evidence?
  - **Selection:** given that evidence, does the brand make it into
    the answer?
  - **Prior:** does the brand appear with no visible live evidence?
  The multiplication means one weak stage cancels strong later ones.
  The added Prior means some recommendations don't come from live
  search at all. Full write-up: [[ai-visibility-stage-model]].
- **Exposure is the big one.** On the large panel (unbranded prompts
  only), brand-mention rates by live-evidence state were:

  | Evidence state | GPT | Gemini |
  |---|---|---|
  | Neither own-domain citation nor branded fan-out | 2.8% | 3.8% |
  | Own domain cited only | 49.0% | 58.4% |
  | Branded fan-out only (rare) | 64.4% | 84.8% |
  | Both | 91.4% | 100% |

  The relationship held inside the same prompt across repeated runs:
  when own-domain exposure varied, mention rates rose 40.2 points
  (GPT) and 49.0 points (Gemini). Stratified odds ratios were 15.3 and
  29.7.
- **Page match matters less, and differently per engine.** On one
  client's 199 prompts, a BM25 best-page match score barely
  predicted GPT own-domain citation (AUC 0.545, interval includes
  chance). It did better for Gemini (AUC 0.641): top-quartile match
  doubled the citation rate (50% vs 22%). Being cited moved mention
  rates about 10× (GPT 100% vs 9.5%; Gemini 73.8% vs 8.2%).
- **High match without exposure still loses.** Among the
  best-matching quarter of prompts, Gemini mentioned the brand 84% of
  the time when it cited the brand's domain and 8% when it didn't.
- **Commercial prompts trigger search; informational ones mostly
  don't.** Of 80 real user prompts, 25% triggered an observable
  ChatGPT fan-out: 78.3% of commercial prompts against 3.6% of
  informational ones. Triggered prompts averaged 2.10 sub-queries.
  39 of 42 fan-outs were commercial, and they built an "evaluation
  space" ("what to look for in mascara" plus "best mascaras").
- **Established brands get mentioned without being cited.** Across
  160 repeated ChatGPT runs, two competitors were mentioned 74 and 65
  times while their own URLs were cited only 7 and 5 times. On 40
  runs that produced no citations at all, those competitors appeared
  30 and 28 times; the client appeared 0 times. One page ranked in
  Bing's top 30 for a prompt where ChatGPT never mentioned the brand
  in 10 runs.
- **History predicts next-run visibility.** Prior-only model held-out
  AUC was 0.937 (GPT) / 0.917 (Gemini). Live evidence alone scored
  0.880 / 0.840, and both together 0.963 / 0.942. A brand not
  mentioned last run and not cited now had a 1.6–1.9% next-run
  mention rate. Mentioned last run and cited now: 80.5–83.7%.
- **Engines disagree.** GPT and Gemini agreed on brand mention for
  84.7% of paired observations. Gemini-only mentions outnumbered
  GPT-only ones 1,999 to 680.
- **Model versions shift the baseline.** No-evidence mention rate was
  1.8% on GPT-5 nano and 6.3% on GPT-5.4, but the exposure gradient
  held on both.
- **Diagnostic rule:** weak Match means fix the page. Strong Match
  with weak Exposure is a distribution problem (indexing,
  crawlability, third-party coverage, comparison pages, directories),
  so more on-site content may not help. Exposure without Selection
  means study how the answer picks among evidence. A weak Prior is a
  long-run brand-footprint problem.

## Caveats

- **Conflict of interest:** the author founded and runs Aiso, which
  sells AI-search measurement software. The paper says so and reports
  weak and null results.
- **Observational only.** Citation and mention are produced together
  by the engine, so the paper cannot say that getting cited causes
  mentions. "Branded fan-out" and "own-domain exposure" are signals
  observed during the run, not levers you can set in advance.
- **Small cohorts for some claims.** The fan-out finding is 80
  prompts in four verticals; the match analysis is one client; the
  citation-free finding is 16 prompts on one model in the UK.
- **Time mismatch.** Organization A's pages were crawled in September
  2026, after the July visibility run, so match is retrospective.
- **BM25 is lexical** and may understate semantic match.
- **Own-domain citation understates exposure.** Third-party pages
  about the brand aren't counted, which probably explains some of the
  uncited mentions.

## What this updated

- Created [[ai-visibility-stage-model]].
- [[query-fanout]]: search-trigger rates by intent.
- [[parametric-memory-vs-grounding]]: citation-free mention data for
  established brands; history as a measurable prior.
- [[ai-citation-landscape]]: citations-vs-mentions section; a
  qualifier on the ChatGPT semantic-relevance finding; supporting
  data point in the AIO-vs-top-10 conflict.
- [[listicles-in-ai-search]]: note on how this squares with the
  citation-vs-recommendation decoupling.
- [[ai-visibility-four-layer-diagnostic]]: stage-model mapping.
- [[ai-visibility-measurement-checklist]]: track citations and
  mentions separately, per engine and model version.
