---
type: concept
tags: [seo, aeo]
updated: 2026-12-05
---

# Generative Engine Optimization (GEO / AEO)

**Generative Engines (GEs)** are systems — BingChat, Google's SGE,
Perplexity.ai, and by extension ChatGPT/Claude-style answer engines —
that satisfy a query by retrieving sources and generating a single
synthesized, cited answer, rather than returning a ranked list of links.
**Generative Engine Optimization (GEO)** is the practice of optimizing
content to increase its visibility (how much it's used and cited) inside
those generated answers.

This wiki treats **GEO and AEO as the same underlying idea** — GEO is the
term coined by the founding academic paper on the topic
([[geo-generative-engine-optimization-aggarwal-2023|source]]); AEO
("Answer Engine Optimization") is the term that stuck in industry usage.
Pages in this wiki may use either term depending on the source being
cited.

## GEO (LLM chat optimization) vs. AI Overview optimization — distinct disciplines

Per [[wix-generative-engine-optimization]] — this wiki's tactics have so
far mostly concerned Google's AI Overviews and citation behavior inside
generative engines generally, but **optimizing for LLM chat products
(ChatGPT, Gemini, Perplexity, Claude) is a genuinely separate discipline
from optimizing for Google AI Overviews**, with a different user
journey:

| | LLMs for search | AI Overviews in Google Search |
|---|---|---|
| Entry | Users choose to use the LLM | Users happen upon it (doesn't trigger for every query) |
| Interaction | Users interact, ask follow-ups, go deeper | Users passively receive the generated content |
| Control | Users control which LLM/content they engage with | Generated according to system needs, no opt-in |

Treat "get cited in an LLM chat answer" and "get cited in a Google AI
Overview" as separate targets requiring separate tactics, not one
generic "AI search visibility" goal.

### A finer LLM taxonomy (three categories, not just training/indexing/retrieval bots)

Beyond the training/indexing/retrieval crawler taxonomy in
[[how-google-search-works]], LLM *products* themselves split into three
categories relevant to optimization strategy:

1. **Static pre-trained-data LLMs** (Claude 3-3.5, GPT-3, Gemini 1.5,
   NotebookLM, the Copilot app) — answers come from a fixed training
   set; links are often absent. Optimize for **brand mentions, not
   links** — track via bulk brand/entity queries rather than expecting
   referral traffic. Visibility only changes when the training set is
   updated (a model-specific "knowledge cutoff" date gates eligibility
   entirely). User feedback (thumbs up/down on responses) can correct
   brand inaccuracies even between training updates.
2. **Search-augmented LLMs** (Perplexity, Copilot, GPT-4) — a fixed
   training set augmented by live search-engine data; links/citations
   appear and update via web crawling. Optimization here resembles
   optimizing for the *underlying* search engine (e.g. Copilot
   visibility follows Bing rankings, not Google's) — check core queries
   regularly, since visibility fluctuates like search rank.
3. **Reasoning models with search** (DeepSeek R1-R2, Gemini 2.5, OpenAI
   o1-o4) — "mixture of experts" niche-task networks that also crawl
   and cite live web content.

## Two distinct influence mechanisms: training-data co-occurrence vs. retrieval-stage citation

Per [[malte-landwehr-llmo-geo-aio-guide]] — an early (Jan 2024) framing
worth distinguishing from the citation-visibility mechanics above:

- **Co-occurrence / training-data influence**: strategically pairing a
  brand with target keywords/topics on authoritative sites so that a
  model's *training data* links them together, shaping brand
  associations in static pre-trained models even with no retrieval
  step involved. Illustrated by the "Tesla whistle" example — enough
  media co-occurrence of "Tesla" and "whistle" from a PR stunt caused
  ChatGPT's autocomplete to associate the two terms. This targets the
  same **static pre-trained-data LLM** category described above
  (optimize for brand mentions, not links; changes only when the
  training set updates).
- **Citation-stage visibility** (the GEO paper's mechanism, and most of
  this page): given a source is already retrieved by a RAG system, how
  much does the generated answer actually cite/use it. Applies to the
  **search-augmented** and **reasoning-with-search** categories above.

Target authoritative sites for co-occurrence building: heavily-
moderated community sites (Wikipedia, Reddit, Quora), database
platforms (Crunchbase, Yelp, IMDB), major editorial outlets (NYT,
Bloomberg, Reuters, Forbes), and Google's Knowledge Graph source list
(~63k sites) — overlaps heavily with [[brand-entity-seo-strategy]]'s
own Knowledge-Graph-data-source list, reinforcing that brand-entity
work and GEO co-occurrence work are largely the same underlying effort
viewed from two angles.

**Shrinking slice (2026 update)**: per [[ora-ax-is-the-new-aeo-2026]],
training knowledge supplies only 7–10% of a finished answer in current
agent models (vs ~50% for gpt-4.1). So the co-occurrence mechanism
targets a shrinking share of what agents actually say, at least for
fresh-information questions (pricing, setup, comparisons). Stable facts
still come from memory. Ora argues the off-site-seeding arbitrage is
closing; that is in unresolved tension with off-site correlation data;
see [[agent-experience-ax]] and [[ai-visibility-correlation-factors]].

## Why traditional SEO doesn't transfer

Traditional search engines rank by keyword matching plus authority
signals (backlinks, domain age). Generative engines instead have an LLM
read the actual retrieved content and decide what to cite and how much
to quote — so tactics built for keyword-matching rank algorithms largely
don't work:

- **Keyword Stuffing** and **Unique Words** (classic on-page SEO moves)
  showed ~0% or even negative improvement in citation visibility, and
  Keyword Stuffing measured **10% worse than baseline** when validated
  live on Perplexity.ai.
- What *does* work is qualitatively different: making content more
  citable, quotable, and evidence-backed — see
  [[geo-content-optimization-tactics]] for the ranked tactics.

## Visibility is measured differently than SEO ranking

Because a generated answer embeds multiple citations at different
lengths and positions in one block (rather than a linear list),
"visibility" needs its own metrics:

- **Word count** of the sentences attributed to a source.
- **Position-adjusted word count** — same, but weighted down for
  citations that appear later in the answer (earlier = more likely to be
  read).
- **Subjective Impression** — a 7-facet LLM-judged score: relevance,
  influence (how much the answer actually relies on this citation),
  uniqueness of the material, perceived prominence of position, perceived
  amount of content used, likelihood the user clicks through, and
  diversity of material presented.

## GEO disproportionately helps lower-ranked content

A striking finding: content that ranks poorly in traditional search can
gain the most from GEO. In one experiment, a site ranked **#5** in Google
search results gained **+115%** visibility in the generated answer after
adding citations, while the **#1**-ranked site's visibility for the same
treatment *dropped 30%*. Because the generative engine reads content
directly rather than relying on backlink/domain-authority signals, small
or under-ranked creators have a more level playing field inside AI
answers than they do in classic SERPs.

## Effectiveness is domain-specific

No single tactic wins everywhere — see
[[geo-content-optimization-tactics]] for which tactics work best in which
domains, and why combining tactics outperforms using any one alone.

## Appearing & measuring performance in Google's AI features

Per [[google-ai-features-appearance-guide]], Google states there are "no
additional requirements to appear in AI Overviews or AI Mode" beyond
standard indexing/snippet eligibility — reinforcing
[[google-ai-optimization-guide]]. Both AI Overviews and AI Mode may use
"query fan-out" (issuing multiple related sub-queries) to build a
response. AI-feature traffic is measurable: it shows up in Search
Console's Performance report under the "Web" search type, and Google
states AI-Overview clicks show higher-quality engagement. Site owners
who want to *limit* rather than maximize inclusion have explicit
controls — see [[controlling-ai-feature-inclusion]].

### Google's December 2026 framing

[[google-ai-search-conversation-2026]] restates that SEO guidance still
applies, describes AI answers as presenting a web-wide "conversation"
you can take part in, and treats impressions inside answers as a goal
alongside traffic. Google says no term is agreed (AEO, GEO, SEO) and
floats "AI SEO". It also shipped first-party AI measurement beyond the
"Web" search type above: query groups, impression share, AI clicks and
CTR ([[google-ai-search-visibility-measurement]]).

## Conflicting Evidence

- **Claim**: Traditional SEO is largely obsolete for generative engines,
  and content should be optimized specifically for AI citation/visibility
  using distinct tactics (quotes, stats, citations).
  - Supported by: [[geo-generative-engine-optimization-aggarwal-2023]]
    (2023-11), which found classic SEO tactics like keyword stuffing
    don't transfer and citation-style content tactics do.
  - Contradicted by: [[google-ai-optimization-guide]] (2026-06), Google's
    official guidance, which states SEO fundamentals remain "the
    foundation" for AI Overviews/AI Mode and explicitly advises against
    building special AI-only infrastructure (`llms.txt`, chunking,
    AI-specific rewriting).
  - Also contradicted by: [[google-ai-search-conversation-2026]] (2026-12-01), which
    restates that SEO guidance still applies because AI Overviews and AI
    Mode run on core Search ranking and quality systems. Google also
    declines to treat AEO/GEO as a separate discipline and suggests "AI
    SEO" as the name. This is official guidance, not new data, so it adds
    weight without changing the stage-based reading below.
- **Current best guess**: these findings describe **different stages of
  the same funnel**, not a true contradiction:
  - **Retrieval eligibility** (will your content even be considered as a
    candidate source?) — governed by classic SEO fundamentals:
    [[how-google-search-works]] (technical crawling/indexing/serving),
    avoiding thin/manipulative content, and [[e-e-a-t-and-page-quality]]
    (Experience, Expertise, Authoritativeness, Trust). This is what
    Google's guidance addresses, and it doesn't test or claim anything
    about citation-style content within an already-retrieved set.
  - **Citation-stage visibility** (given you're one of the sources fed to
    the model, how much does the generated answer actually use/cite
    you?) — this is what the GEO paper measures, and it's silent on
    retrieval eligibility.
  - Google's specific claims (no need for `llms.txt`, no need to chunk
    content, don't rewrite "for AI") are about **infrastructure/format**,
    not about whether citation-friendly content style (quotes, stats,
    sourcing) matters — and those tactics arguably overlap with Google's
    own "helpful, reliable, people-first" framing rather than opposing it.
  - Flagged as unresolved: whether Google's own AI Overviews specifically
    respond to the GEO paper's citation-style tactics the same way the
    third-party generative engines tested in that paper (GPT-3.5-based,
    Perplexity.ai) did is untested as of this wiki's current sources.

- **Claim**: Adding statistics and citations to credible sources is
  among the most effective ways to raise a page's AI visibility.
  - Supported by: [[geo-generative-engine-optimization-aggarwal-2023]]
    (2023-11) — Statistics Addition and Cite Sources ranked in the top
    tier (+37% live on Perplexity for statistics; up to +115% for a
    rank-5 site with citations).
  - Contradicted by: [[dejan-content-optimization-engine-2026]]
    (2026-07-08) — across 2,249 one-edit experiments judged by an LLM
    re-ranker, the "Proof" family (awards, endorsements, citations) won
    15.4% of the time, about half the rate of framing (31.4%);
    statistics and study citations 18.2%, .gov/.edu citations 18.9%,
    more raw numbers 20.7%.
- **Current best guess**: probably **different measurements**, not a
  clean contradiction. Aggarwal measured how much of a generated answer
  is attributed to a source already in the set (citation-stage share);
  DEJAN measured an LLM choosing an order between comparable competing
  pages (a re-ranking preference). Both can be true: stats and citations
  may increase how much of your page is used once you're in, while
  framing and query alignment decide whether you're picked over a rival.
  DEJAN is newer, larger, and closer to how 2026 engines work, but it's
  vendor data with no public dataset; Aggarwal is peer-reviewed but uses
  2023-era engines. Practical stance until resolved: fix framing and
  query alignment first, keep statistics and sourcing where they're
  genuinely useful, and test both rather than assuming either. Flagged
  as **unresolved**.

## See also

- [[ai-citation-landscape]] — empirical data on what ChatGPT, Claude, and
  Gemini actually cite in practice (media mix, provider differences,
  Wikipedia/Reddit/Axios patterns). Complements the tactics above with
  real-world citation composition data, and partially answers the "does
  this hold for newer/other generative engines" open question below —
  though it studies citation *composition*, not the effect of applying
  GEO *tactics* on ChatGPT/Claude/Gemini specifically.
- [[aio-ctr-impact]] — the economic payoff of citation: being cited in a
  Google AI Overview delivers +120% more clicks than not being cited
  (though still below a no-AIO baseline). This is the real-world traffic
  rationale for why the citation-focused tactics above are worth doing.
- [[e-e-a-t-and-page-quality]] — the retrieval-eligibility foundation
  referenced in Conflicting Evidence above: the actual official framework
  behind "classic SEO fundamentals"/"helpful, people-first content."
- [[how-google-search-works]] — the technical crawl/index/serve pipeline
  underneath "technical crawlability": if a page isn't crawled, indexed,
  or served in the first place, it can never become a candidate source
  for any generative engine either.
- [[search-intent-and-needs-met]] — Google's query-intent taxonomy;
  "Know Simple" queries are directly relevant to structuring
  answer-friendly content.
- [[ai-coding-agent-tool-selection]] — a sibling GEO/AEO domain: the
  same "visibility inside an AI-generated answer" mechanic, but for
  coding agents choosing which *tool/library* to recommend rather than
  chat/search engines choosing which *content* to cite.
- [[agentic-web-optimization]] — a third sibling domain: optimizing a
  site so general-purpose AI agents can *act* on it (browse, fill
  forms, complete purchases), a higher bar than being cited.
- [[wix-generative-engine-optimization]] — the source for the GEO-vs-
  AI-Overview distinction and LLM taxonomy above; also has practical
  tactics in [[geo-content-optimization-tactics]]'s LLM-chat-specific
  section.
- [[malte-landwehr-llmo-geo-aio-guide]] — the co-occurrence/training-
  data-influence mechanism above, and the authoritative-source target
  list for building it.
- [[geo-diagnostic-checklist]] — a six-check triage framework for
  diagnosing *why* a specific page isn't getting cited (eligibility,
  aboutness, chunkability, standalone context, authority, problem-fix
  alignment) before applying the tactics in
  [[geo-content-optimization-tactics]].
- [[ai-traffic-scale-vs-hype]] — a scale check on this whole domain: as
  of early-2026 clickstream data, standalone AI tools remain a tiny
  fraction of overall search/social traffic, so the tactics in this
  page matter most where they overlap with Google's own AI features
  (which inherit Google's dominant search share) rather than in
  isolation.

## Open questions

- The GEO paper's tactics were tested on GPT-3.5-based generative engines
  and Perplexity.ai. Whether those specific tactics (quotes, stats,
  citations) move the needle the same way on ChatGPT, Claude, or Gemini
  specifically is still untested — [[ai-citation-landscape]] shows these
  three providers already behave very differently from each other in
  citation composition, so tactic effectiveness may vary by provider too.
- Whether Google's "don't rewrite specifically for AI" advice is in
  tension with citation-style optimization tactics, or whether those
  tactics are simply a subset of "helpful, people-first" writing, is
  unresolved — see Conflicting Evidence above.

## Supporting sources

Sources that fed this page but aren't cited inline above:

- [[entity-oriented-search-balog-2018]]: entity-oriented retrieval as the foundation AI search builds on.
- [[google-how-search-works]]: the crawl/index/serve pipeline behind "technical crawlability".
- [[google-search-generative-ai-insights-2026]]: Search Console generative AI reports (2026-12-01) for measuring AI visibility.
- [[google-search-quality-evaluator-guidelines-2025-09]]: the official "helpful, people-first" quality framework.
- [[inlinks-entity-based-seo-guide]]: entity optimization serves classic and AI search at once.
- [[lumar-geo-diagnostic-checklist]]: the "diagnose first" companion to the tactics.
- [[muckrack-generative-pulse-ai-reading-may-2026]]: what ChatGPT, Claude and Gemini actually cite (May 2026).
- [[seerinteractive-aio-ctr-impact-2026-update]]: the click economics that make citation worth pursuing.
- [[semrush-optimize-for-agentic-web]]: the agentic-web sibling domain.
- [[sparktoro-influence-happens-everywhere-2026]]: the scale check on AI traffic versus other channels.
- [[chen-koudas-geo-dominate-ai-search-2025]]: University of Toronto comparison of AI engines vs Google (Sept 2025). It concludes that technical SEO is necessary but not sufficient, which agrees with the stage-based reading under Conflicting Evidence.
