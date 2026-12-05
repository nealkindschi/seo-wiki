---
type: concept
tags: [aeo]
updated: 2026-12-05
---

# AI Visibility Stage Model (Match × Exposure × Selection + Prior)

A way to break "why is (or isn't) our brand in the AI answer?" into
stages that fail separately. It comes from
[[aiso-stage-model-brand-visibility-2026]] (vendor author, 34,960
unbranded GPT/Gemini runs, observational).

> AI visibility ≈ Prior + (1 − Prior) × Match × Exposure × Selection

The author calls it a measurement framework and mnemonic, not the
engines' algorithm. The SEO analogy: classic search is roughly
relevance + authority. Generative search adds two more steps,
**retrieve** and **select**, plus a path that skips retrieval
entirely.

## The stages

| Stage | Question | How to measure | Failure looks like |
|---|---|---|---|
| Demand | Are we tracking prompts people really ask? | Real prompt/conversation logs, not a synthetic keyword list | Optimizing for prompts nobody sends |
| Match | Does one of our pages (or a third-party page) answer the request? | Prompt-to-page relevance score (BM25, embeddings, cross-encoder), with the method stated | No page answers it |
| Exposure | Does the engine search, and does it surface evidence for us? | Fan-out queries, retrieved/cited domains, per engine, over time | Good page, never retrieved or cited |
| Selection | Given the evidence, does the brand make the answer? | Mention/recommendation rate conditional on exposure | Cited but not named or recommended |
| Prior | Does the brand appear with no live evidence? | Citation-free runs, no-search controls, history of past mentions | Competitors named from memory; you aren't |

## What the data says about each stage

- **Exposure dominates.** With no own-domain citation and no branded
  fan-out, mention rates were 2.8% (GPT) and 3.8% (Gemini). An
  own-domain citation alone raised them to 49% / 58%. The effect held
  within the same prompt across repeated runs. It is an association,
  not proof that citations cause mentions.
- **Match is real but modest, and engine-specific.**
  - Lexical page match barely predicted GPT citation (AUC 0.545).
  - It predicted Gemini citation better (0.641), doubling the citation
    rate from bottom to top quartile.
  - A well-matched page that isn't exposed still loses (8% mention for
    Gemini).
  - Compare [[ai-citation-landscape]]'s ChatGPT finding that semantic
    relevance separates cited from uncited pages *inside* a retrieval
    set. That is a different question from whether your domain gets
    retrieved at all.
- **Search only fires for some prompts.** In 80 real prompts,
  ChatGPT searched for 78% of commercial and 4% of informational ones.
  The fan-outs rebuilt the request as an evaluation ("what to look
  for" plus "best X"). See [[query-fanout]].
- **Prior is large for established brands.** Competitors were named
  in 30 of 40 citation-free ChatGPT runs while the newer client was
  named in none. Past visibility was the single best predictor of the
  next run (AUC ~0.92–0.94 alone). See
  [[parametric-memory-vs-grounding]].
- **Engines differ.** The same match score has different value on
  GPT and Gemini. The two engines disagree on whether to mention the
  brand about 15% of the time. Model upgrades move the baseline (GPT-5
  nano 1.8% vs GPT-5.4 6.3% no-evidence mention rate).

## What to do at each stage

- **Weak Match: content work.** Build or fix a page that answers the
  real request and the engine's fan-out angles. Cover both the
  criteria query ("what to look for") and the shortlist query ("best
  X").
- **Strong Match, weak Exposure: distribution work.** More on-site
  content may not help. Work on indexing and crawlability
  ([[getting-pages-into-ai-indexes]]), third-party coverage,
  comparison pages, directories, partnerships and listicles
  ([[listicles-in-ai-search]]).
- **Exposure without Selection.** Study how the answer chooses among
  evidence: positioning, representation accuracy, and trust caveats.
  See the trust layer in [[ai-visibility-four-layer-diagnostic]].
- **Weak Prior: a long-run brand-footprint problem.** It needs
  repeated independent mentions over time; see
  [[ai-visibility-correlation-factors]] and
  [[brand-entity-seo-strategy]].

## Measurement implications

- Report Match once, then Exposure and Selection **per engine**.
- Keep cited-source dashboards apart from brand-mention dashboards.
  They answer different questions, and the gap between them is
  diagnostic.
- Track pages *about* the brand, not just pages the brand owns.
  Third-party pages can carry the brand into the answer.
- Log model version, since baselines shift across versions.
- See [[ai-visibility-measurement-checklist]] for run counts and noise
  floors. The stage model needs repeated runs to separate history
  from live evidence.

## Related

- [[ai-visibility-four-layer-diagnostic]]: a complementary
  practitioner triage (discoverability, clarity, authority, trust).
- [[ai-search-context-construction]]: what happens between Exposure
  and Selection inside one engine (Baidu).
- [[generative-engine-optimization]]
