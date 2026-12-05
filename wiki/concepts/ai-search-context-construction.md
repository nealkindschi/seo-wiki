---
type: concept
tags: [aeo, seo]
updated: 2026-12-05
---

# AI Search Context Construction

What happens between "the engine retrieved your page" and "the model
wrote the answer". In classic search, the ranked list was the product
and the user picked through it. In AI search, a model consumes the
results, so the system has to decide which documents are worth the
model's limited context, whether they can be trusted, and how to
arrange them.

The most detailed public description of a production pipeline is
[[baidu-answer-oriented-context-construction-2026]]: Baidu's AI
Search, operating in Chinese. Treat it as one engine's design, not proof
of how Google or OpenAI work. The problems it solves are generic,
though, and the design choices are a useful guide to what AI search
engines reward.

## From four ranking signals to three stages

| Classic web search signal | AI Search replacement | What changes |
|---|---|---|
| Relevance | **Answer Support** | From "matches the query" to "contributes information the answer needs" |
| Authority | **Source Trustworthiness** | From a fixed site-category grade to "is this source qualified *for this query's domain*?" |
| Freshness | **Temporal Trustworthiness** | From publication date to "is the described state still valid now?" |
| Quality (presentation) | **Information Trustworthiness** | From "well organized" to "are its factual claims corroborated?" |
| (user does it) | **Context Organization** | The system extracts, dedupes and arranges content before the model sees it |

## Stage 1: Answer Support

- A document gets credit when it supplies **answer-bearing
  information or premises the answer can be derived from**. It does
  not need to answer the whole question.
- High relevance with little contribution scores low. Example: a page
  that only asserts the conclusion.
- Low keyword overlap with high contribution scores high. Example: a
  quarterly report for a "where is the stock headed" query.
- Baidu trained an LLM ranker with on-topic but unhelpful pages as
  hard negatives. That gave +4.8pp answer pass rate over a BERT-style
  relevance ranker.
- Their ICLR example goes further. For "latest time to register," the
  ranker also pulled a time-zone conversion page because the user was
  in Beijing. Pages that supply the *missing step* get pulled in.

Overlaps with [[grounding-snippets]] (extractable sentences) and the
"information gain" theme in [[ai-citation-landscape]].

## Stage 2: Content Trustworthiness (pass/fail, minimum rule)

All three checks must pass. A strong score on one doesn't offset a
fail on another.

- **Source.** Government and enterprise sites pass outright.
  Individual creators pass only with **full domain alignment** to the
  query (29-domain taxonomy) **and** a healthy producer profile:
  identity and verification, credentials, publishing history and
  representative content, audience and engagement, and cadence and
  behavior. A query that explicitly asks for an official source
  admits only official sources. Compare Google's E-E-A-T in
  [[e-e-a-t-and-page-quality]]: a similar idea, applied
  mechanically per query.
- **Temporal.** The engine estimates **content time**, meaning when
  the described state applied. It does this with an LLM agent that
  reads the page and searches for evidence. Each stale-sensitive query
  gets a learned expiry cutoff. A freshly published page about an old
  state is demoted, and an older page that is still valid is promoted.
  Republishing or re-dating doesn't fool it.
- **Information.** Answer-relevant factual claims are split out and
  each is checked against external evidence. **Contradicted or
  unresolved claims fail the document.** Subjective or experiential
  content is exempt where it makes no verifiable claims.

## Stage 3: Context Organization

- Page chrome (navigation, ads, templates) is stripped before this
  stage.
- **Within each document**, answer-bearing spans are extracted with
  their wording intact. When the information is scattered or sits in
  complex tables, a generative extractor consolidates it.
- **Across documents**, the same information under the same conditions
  is merged into one unit, with provenance kept. Content stays separate
  when it adds complementary information, a different condition
  (entity, version, time, place), or independent evidence.
- **Budget** is spread across answer aspects so one dominant cluster
  can't crowd out the rest. A unified model labels each document
  *full*, *partial* or *discard* and orders the chunks.
- Extractive refinement alone was the biggest human-rated answer gain
  (+8.9% net).

Implication: information already in other retrieved pages adds
little and gets merged away. Distinct conditions, edge cases and
complementary facts survive as separate units.

## After the answer: answer-level feedback

Users interact with the answer, not the documents, so document clicks
stop being a usable training signal. Baidu replaced click supervision
with answer-level judgments: is the need resolved, are the facts
verified, is coverage adequate. Those judgments are attributed back
to the contributing documents. This parallels Microsoft's move away
from click-based success metrics in
[[good-abandonment-and-search-success-metrics]].

## Known weakness: repetition looks like corroboration

If many pages repeat the same false claim, the verifier can treat the
repetition as independent support. This mirrors how repetition gets
facts into model memory ([[parametric-memory-vs-grounding]]). It is
also why coordinated or scaled restating of a claim is risky in both
directions: it can work now and become a target later.

## Practical checklist

See [[ai-context-readiness-checklist]].

## Conflicting Evidence

- **Claim**: unique, uncorroborated data (original stats, proprietary
  benchmarks) helps a page get cited in AI answers. See the full entry
  on [[ai-citation-landscape]] § Conflicting Evidence.

## Related

- [[ai-visibility-stage-model]]: Exposure → Selection from the
  outside; this page is the inside view.
- [[ai-overview-grounding-and-fidelity]]: whether the final answer
  stays faithful to its sources.
- [[query-fanout]]
