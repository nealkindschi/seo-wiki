---
type: concept
tags: [aeo, seo]
updated: 2026-12-05
---

# AI Source-Selection Biases

When an AI answer engine has a set of candidate sources, it does not
pick among them on relevance alone. Studies have found systematic
preferences: for some source *types*, for big brands, for longer or
better-framed snippets, and for accountable publishers. These
preferences differ by engine and by model. This page collects them.
For *what* engines end up citing, see [[ai-citation-landscape]]. For
how a production engine filters candidates before the model sees them,
see [[ai-search-context-construction]].

## Earned-media bias

AI engines prefer independent third-party sources (reviews,
comparison sites, publishers, encyclopedias, government) over
brand-owned pages and, on most engines, over social/UGC.

- [[chen-koudas-geo-dominate-ai-search-2025]] (ranking-style prompts,
  2025 APIs): GPT cited 72–93% Earned across verticals where Google's
  top 10 was 32–54% Earned. ChatGPT and Claude were the most
  Earned-heavy (87–95%). Perplexity let in more Social (mostly
  YouTube, 17–24%). Gemini let in the most Brand (21–25%). Brand share
  rises on transactional queries on every engine.
- [[smirnov-llm-overview-bias-manipulation-2026]]: in a simulated
  overview, resellers (Best Buy, Amazon) were cited 7/7 times for a
  Starbucks gift-card query, and starbucks.com 2/7.
- Consistent with [[muckrack-generative-pulse-ai-reading-may-2026]]
  (~84% of citations earned media).

Practical reading: for "best / top / compare" queries, your own pages
compete against the review and comparison layer, and that layer
usually wins. Coverage *in* that layer ([[digital-pr-strategy]],
[[listicles-in-ai-search]]) is the main route in. Owned pages matter
more for transactional and brand-navigational queries, and on Gemini.

## Big-brand bias

On unbranded "most popular / best" prompts, engines default to market
leaders. In Chen et al.'s cola test, major brands were 56% (ChatGPT)
and 68% (Perplexity) of brand mentions, and niche brands 12% and 6%.
Cross-engine agreement on the top brand was also higher for
well-known brands (76–81%) than niche ones (71–76%). This fits the
memory-side explanation in [[parametric-memory-vs-grounding]]: brands
repeated more in training data come to mind first. See
[[brand-entity-seo-strategy]].

## Selection is comparative, not absolute

[[smirnov-llm-overview-bias-manipulation-2026]] found that rewriting a
snippet in isolation did nothing. Rewriting it against the competing
snippets in the same result set did work. An LLM picking 3 of 10
chooses the best of what's in front of it. A page is never
"AI-optimised" in the abstract, only relative to the other candidates
for that query. This matches the in-context finding from DEJAN's
re-ranker tests ([[geo-content-optimization-tactics]]): the same edit
can help against one competitor set and hurt against another.

## Length and framing bias

- Longer snippets were the easiest way to win selection in Smirnov's
  setup (capped as reward hacking). Real search snippets have fixed
  lengths, so this is mainly a warning for systems that feed whole
  passages.
- Benefit-led, query-matched rewrites won where boilerplate lost. The
  ignored starbucks.com snippet was carousel markup text.
- Related, from other sources: framing and query alignment beat
  credentials in LLM re-ranking
  ([[geo-content-optimization-tactics]]). The ConflictingQA work cited
  by Chen et al. found LLMs weigh textual relevance over the stylistic
  credibility cues humans use. Lower perplexity and semantic fit with
  the rest of the cited set also help
  ([[goliath-david-generative-search-perplexity-2025]]).

## Models weight URL, title and snippet differently

Smirnov's shuffle tests: for gpt-4.1-nano/mini, swapping snippet
content changed selections most. For gpt-5-mini, the **URL** mattered
most, and snippet rewriting stopped working. Poisoning only the title
made a result drop out. So the domain (reputation) and the title are
part of the selection surface, not just the body text. How much each
counts depends on the model. Treat any snippet-level "optimisation"
result as model-specific.

## Accountability vetting

[[sourcebench-ai-answer-source-quality-2026]] scored 3,996 cited
pages. GPT-5's top ranking came mostly from choosing sources with
transparent ownership, named accountable authors and established
domains, even when content relevance was similar. Other systems (Grok,
Gensee) won on relevance but cited less accountable sources.
Perplexity Sonar Pro's citations were the least neutral. Freshness
was uncorrelated with every other quality signal. This is the AI-side
counterpart to [[e-e-a-t-and-page-quality]]. Baidu's production filter
is an explicit version of it
([[baidu-answer-oriented-context-construction-2026]]).

## Bias as an attack surface

The same preferences can be exploited. Smirnov showed that a false
claim planted in one competitor's snippet was copied into a rewritten
target snippet, which the overview then cited ("context poisoning",
tiny sample). Baidu reports a related failure: repeated falsehoods
pass claim verification because repetition looks like corroboration
([[parametric-memory-vs-grounding]]). The practical lesson for brands
is defensive. Monitor how AI answers describe you
([[geo-content-optimization-tactics]], "Verify how you're
represented") because third-party misinformation can be picked up.

## Caveats

- Chen et al. and SourceBench use API endpoints and specific model
  versions from 2025–early 2026. Smirnov uses small models in a
  simplified selection task. None is a production consumer interface.
- Source-type labels (Earned/Brand/Social) were assigned by LLMs, and
  definitions differ between studies. YouTube counts as Social in Chen
  et al. and as UGC in BrightEdge. See the UGC-share conflict on
  [[ai-citation-landscape]].

## See also

- [[ai-citation-landscape]] — what engines cite, by provider and query type.
- [[ai-search-context-construction]] — production filtering before selection.
- [[ai-visibility-stage-model]] — where selection sits in the prompt-to-recommendation funnel.
- [[reddit-and-community-sources-in-ai-search]] — UGC share by engine.
