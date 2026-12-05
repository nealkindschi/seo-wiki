---
type: source
tags: [aeo, seo]
date_published: 2026-09-23
date_ingested: 2026-12-05
origin: raw/studies/baidu-answer-oriented-context-construction-2026.html
---

# From Ranked Documents to Reliable Contexts: An Answer-Oriented Context Construction Framework for AI Search (Baidu / CAS, arXiv 2026)

**Citation:** Zhong, Yunfei; Cai, Yinqiong; Su, Lixin; Qian, Haosheng;
Zou, Lixin; Fan, Yixing; Xu, Sheng; Guo, Jiafeng; Shi, Daiting; He,
Jingzhou (Baidu Inc.; Institute of Computing Technology, Chinese
Academy of Sciences; Wuhan University). "From Ranked Documents to
Reliable Contexts: An Answer-Oriented Context Construct Framework for
AI Search." arXiv:2609.23354v3 [cs.IR], 2026-09-23 (v3).
https://arxiv.org/html/2609.23354v3 (text:
`raw/studies/baidu-answer-oriented-context-construction-2026.txt`)

An industrial paper from Baidu's search team. It describes how their
AI Search pipeline decides which retrieved documents reach the answer
model and in what form. This is rare first-party detail on a
production AI search system, even though it is Baidu's, not Google's
or OpenAI's.

## Key takeaways

- **Classic web ranking scores four signals:** Relevance, Authority,
  Freshness and Quality, fused per query into a "Search Satisfaction"
  score. AI Search replaces each with something stricter, because a
  model, not a person, consumes the result. Full write-up:
  [[ai-search-context-construction]].
- **Stage 1, Answer Support replaces Relevance.** The question is
  whether the document contributes information to the answer, directly
  or as a premise from which the answer can be derived. A page that
  merely restates the conclusion scores low ("I feel his real height
  isn't even 169 cm"). A page that supplies supporting facts scores
  high even with little keyword overlap (a quarterly report for a
  stock-outlook query). Baidu replaced a BERT-sized relevance ranker
  with an LLM ranker trained on answer contribution. Hard negatives
  were on-topic pages that don't help answer.
- **Stage 2, Content Trustworthiness replaces Authority, Freshness
  and Quality.** It has three pass/fail checks, and failing any one
  filters the document (a minimum rule, so strengths don't offset a
  failure):
  - **Source:** government (Authority level 3) and enterprise (level
    2) sites pass automatically. Individual creators, verified (1) or
    not (0), pass only if their domain fully matches the query's
    domain (29-domain taxonomy) and their producer profile checks
    out: identity, credentials, publishing history, audience,
    engagement, cadence. Example: a smartphone reviewer with 100M+
    followers passes for "Is the iPhone 16 Pro worth buying?".
  - **Temporal:** the check uses **content time**, meaning when the
    described state applied, not publication date. Each query gets
    its own expiry boundary. Example: an article published in August
    2026 about a 2021 brand ambassador deal is demoted, and a 2024
    announcement that is still true is promoted.
  - **Information:** factual claims are split out and each is checked
    against external evidence (corroborated / contradicted /
    unresolved). One contradicted *or unresolved* answer-relevant
    claim fails the document.
- **Stage 3, Context Organization.** Page chrome is stripped first.
  Then answer-bearing spans are extracted, or consolidated when the
  information is scattered or sits in complex tables. Duplicate
  information across documents is merged with provenance kept, and
  complementary information is grouped by answer aspect. Each aspect
  gets a share of the budget so one dominant cluster can't crowd out
  the rest. A unified model decides full / partial / discard per
  document and orders the chunks.
- **Feedback after the answer.** Users interact with the answer, not
  the documents, so click supervision was replaced with answer-level
  feedback attributed back to the documents that contributed.
- **Measured gains (online, vs each component's baseline):**
  - Every upgrade improved both retrieval and answer metrics.
  - Answer Support ranker: +4.8pp answer pass rate.
  - Source domain-alignment/producer profile: +5.2pp.
  - Content-time detection: +4.1pp.
  - Expiry modelling: +3.0pp.
  - Claim verification: +3.9pp.
  - Extractive refinement: +4.1pp pass rate and the largest human net
    gain (+8.9%).
- **Known failure: repeated falsehoods.** When many pages repeat the
  same false attribution, the verifier treats the repetition as
  corroboration and keeps the claim. Checking whether evidence is
  independent remains unsolved.

## Caveats

- One engine (Baidu, Chinese-language). Nothing here says ChatGPT,
  Google or Perplexity work this way, though the problems it solves
  are generic.
- Gains are relative to Baidu's own internal baselines, with
  undisclosed eval sets and query volumes, and no confidence
  intervals.
- Several modules are approximations by the authors' own account
  (e.g. expiry uses query-level cutoffs plus publication time; content
  time is day-level only).

## What this updated

- Created [[ai-search-context-construction]] and
  [[ai-context-readiness-checklist]].
- [[e-e-a-t-and-page-quality]]: how one AI search engine
  operationalizes source trust (domain alignment + producer profile).
- [[ai-citation-landscape]]: content-time context on the freshness
  conflict; new conflict on uncorroborated unique data.
- [[geo-content-optimization-tactics]]: freshness and primary-data
  cautions, linked to the new checklist.
- [[parametric-memory-vs-grounding]]: repeated-claim corroboration
  failure parallels exposure-count encoding.
