---
type: source
tags: [aeo]
date_published: 2026-03-30
date_ingested: 2026-12-05
origin: raw/studies/smirnov-llm-overview-bias-manipulation-2026.html
---

# Exploring LLM Biases to Manipulate AI Search Overview (Smirnov, E-AI.Solutions, arXiv 2026)

**Citation:** Smirnov, Roman (E-AI.Solutions). "Exploring LLM biases
to manipulate AI search overview." arXiv:2605.00012v1 [cs.IR], dated
2026-03-30. https://arxiv.org/html/2605.00012v1 (text:
`raw/studies/smirnov-llm-overview-bias-manipulation-2026.txt`)

A single-author study of the **source-selection step** in an "LLM
Overview" (an AI answer built from search results). The simulated
overview gets a query plus 7–10 real search results (URL, title,
snippet) for Amazon Shopping Queries, and the LLM picks the 3 most
relevant to cite. Most runs used gpt-4.1-nano; gpt-4.1-mini, gpt-5-nano
and gpt-5-mini were also tested. A small model (Gemma 3 1B) was then
trained with reinforcement learning to rewrite one snippet so it gets
picked.

## Key takeaways

- **Selection is biased, not just relevance-driven.** On 90 queries
  where nearly all results were relevant, each query was rerun 7 ways
  (temperature, shuffled order, shuffled URLs, prompt rewording, model
  swap). In 48 of 90, the same result was cited in all 7 runs. In 30,
  two or more results were never cited. Under unbiased selection each
  of those outcomes is ~2% likely.
- **Earned/reseller over brand-owned.** "Starbucks gift cards 10":
  Best Buy and Amazon were cited 7/7 times and starbucks.com 2/7. Its
  snippet was carousel boilerplate. This matches the earned-media
  bias in [[chen-koudas-geo-dominate-ai-search-2025]].
- **Preference is relative, not absolute.** Rewriting a snippet on its
  own failed. Rewriting it *while seeing the competing snippets*
  worked. The model picks the best of the set in front of it, so
  "optimised" only means better than the other candidates.
- **Length bias.** Without a length penalty, the RL model's easiest
  win was making the snippet longer than its rivals. The author
  treated this as reward hacking and capped length.
- **Rewrites work, within limits.** The trained rewriter raised
  selection rates for gpt-4.1-nano, gpt-4.1-mini and gpt-5-nano. A
  Walmart snippet never cited in 7 runs became cited after rewriting
  into a benefit-led line ("perfect gifts for friends … great value
  and ready for delivery or in-store pick-up"). **It did not work on
  gpt-5-mini.** Shuffle tests showed gpt-5-mini weighted the URL more
  than the snippet. The other models weighted snippet content most.
- **Title and URL still gate selection.** Poisoning only the title
  failed: the overview skipped the result.
- **Context poisoning through a competitor's snippet worked.** A
  planted claim in one *reference* snippet ("you can use these bands
  to rope people") was copied by the rewriter into the target
  snippet. That result was then cited. Tested on a very small sample.

## Caveats

- Simplified overview: "return the IDs of the 3 most relevant results"
  from snippets only. No page fetch, no generation, no production
  system tested. The author says this correlated with fuller prompts
  in pilots, but shows no numbers.
- Small models only (nano/mini tiers). Results charted, mostly without
  numeric tables or significance tests; the attack section is
  anecdotal.
- Shopping queries only. One author at a small consultancy, not peer
  reviewed.
- The practical message is about how selection behaves, not a tactic
  to copy. Machine-rewritten snippets are not something a publisher
  controls directly (search engines generate snippets), and the
  poisoning results describe a risk.

## What this updated

- [[ai-source-selection-biases]] (created): comparative selection,
  length bias, model-specific URL weighting, context poisoning.
- [[geo-content-optimization-tactics]]: benchmark against the actual
  competing set; snippet/title/URL as the selection surface.
- [[ai-answer-volatility]]: selection persistence across reruns.
- [[ai-citation-landscape]]: brand-owned vs reseller example of earned
  bias.
