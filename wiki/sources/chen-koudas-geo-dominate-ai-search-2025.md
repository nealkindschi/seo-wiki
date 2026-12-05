---
type: source
tags: [aeo, seo]
date_published: 2025-09-10
date_ingested: 2026-12-05
origin: raw/studies/chen-koudas-geo-dominate-ai-search-2025.html
---

# Generative Engine Optimization: How to Dominate AI Search (Chen, Wang, Chen, Koudas — University of Toronto, arXiv 2025)

**Citation:** Chen, Mahe; Wang, Xiaoxuan; Chen, Kaiwen; Koudas, Nick
(University of Toronto). "Generative Engine Optimization: How to
Dominate AI Search." arXiv:2509.08919v1 [cs.IR], 2025-09-10.
https://arxiv.org/html/2509.08919v1 (text:
`raw/studies/chen-koudas-geo-dominate-ai-search-2025.txt`)

A long report comparing Google's top-10 results with the citations of
web-enabled ChatGPT (gpt-4o-search-preview), Perplexity (sonar-pro),
Gemini (2.5-flash with Search grounding) and Claude (3.5 Sonnet with
web search), all via API, in roughly August–September 2025. Almost all
prompts are **ranking-style** ("Top 10 … brands", "Rank the best
smartphones"). Every cited domain is labelled **Brand** (official
brand/retailer site), **Earned** (independent media, review,
comparison, encyclopedic, government) or **Social** (Reddit, Quora,
YouTube, forums) by GPT-4o. This is the paper other studies cite for
AI search's "earned media bias" (e.g.
[[smirnov-llm-overview-bias-manipulation-2026]]).

## Key takeaways

- **AI engines lean heavily on Earned media; Google is mixed.**
  1,000 consumer ranking prompts, US and Canada, GPT vs Google top 10:
  - Consumer electronics (US): GPT 92.1% Earned, negligible Social.
    Google: 32.9% Brand, 15.4% Social, rest Earned.
  - Automotive (US): GPT 81.9% Earned / 18.1% Brand / 0% Social.
    Google: 39.5% Brand / 15.4% Social / 45.1% Earned.
  - Software (Canada): Google 53.8% Brand; GPT 74.2% Earned, 0%
    Social.
  - Top-k overlap between GPT and Google was low to moderate (e.g.
    smartphones/laptops 15–32% at top 5).
- **Engines differ in how much Brand and Social they allow.** Brand
  queries (well-known vs niche):
  - ChatGPT 93.5% Earned / 6.5% Brand / 0% Social (well-known);
    95.1% Earned for niche brands.
  - Claude 87.3% Earned / 6.8% Brand / 5.9% Social.
  - Perplexity 67.4% Earned / 8.8% Brand / **23.8% Social** (mostly
    YouTube).
  - Gemini 63.4% Earned / **25.1% Brand** / 11.5% Social.
  - Engines agreed on the top brand 76–81% of the time for well-known
    brands, 71–76% for niche ones.
- **Intent shifts the mix.** Informational: GPT Earned-heavy;
  Perplexity the most Brand-heavy. Consideration ("best X for Y",
  "A vs B"): Earned dominates everywhere. Transactional: Brand share
  rises on every system, most strongly on GPT.
- **Banking (persona-conditioned):** 64.6% Earned, 34.1% Brand, 1.2%
  Social overall; Bankrate and NerdWallet lead. Engine identity
  explained more variation than persona. Gemini was the most
  brand-leaning.
- **Each engine has its own domain pool.** Automotive: Claude 350
  distinct domains, GPT 212, Perplexity 347; pairwise Jaccard
  0.10–0.25; 50–61% of each engine's domains appear in no other
  engine. Only a small core (Car and Driver, Edmunds, Consumer
  Reports; TechRadar, Tom's Guide, RTINGS) appears in all three.
- **Local services are the most fragmented.** AI-vs-Google domain
  overlap: Home Cleaning 20.6%, Dentists 11.9%, Auto Repair 2.5%, IT
  Support 0.1%. Across engines, Gemini and Perplexity surfaced 2–3×
  more distinct local domains than Claude and GPT.
- **Big-brand bias on unbranded prompts.** 50 "most popular / best
  cola" prompts: major brands were 56.3% of brand mentions on
  ChatGPT and 67.9% on Perplexity; niche brands 12.3% and 5.8%.
  ChatGPT leaned on Wikipedia (~19.7% of citations); Perplexity on a
  long tail led by YouTube (~8.9%).
- **Language changes sources more than paraphrasing does.**
  - Same intent in 5 other languages: Claude reused the same
    (English-heavy) authority domains across languages; GPT swapped to
    almost entirely different local-language site ecosystems
    (near-zero overlap); Gemini and Perplexity sat in between.
  - Seven paraphrase templates (require justification, sources,
    quotes, confidence, ranking; imperative list; keywords only)
    moved cited domains far less, and brand lists hardly at all. AI
    engines were steadier across paraphrases than Google.
  - Brand lists overlapped across languages much more than domains
    did.
- **Freshness varies by vertical.** Claude's consumer-electronics
  citations: mean age ~117 days (median 62). Automotive: mean ~331
  days (median 148), with only ~61% of links datable. GPT similar;
  Perplexity somewhat fresher via YouTube and retail pages.
- **Reddit-derived AI query taxonomy.** From AI-focused subreddits
  (Aug 2025): 12 general task types and 14 shopping task types.
  Shopping prompts are mainly decision support (what to buy, compare,
  justify), with growing delegation (price scraping, "buy it for
  me").
- **Recommended "GEO agenda"** (the authors' interpretation, not
  tested): make content scannable and justification-rich (comparison
  tables, pros/cons, explicit value claims); treat the site as an API
  (rigorous Schema.org for price, specs, availability, warranty,
  reviews); prioritise earned media and backlinks from cited outlets;
  use engine-specific tactics (YouTube and retailer listings for
  Perplexity; owned deep content counts more on Gemini); localise
  earned coverage, not just translations; niche brands should dominate
  a narrow niche through specialty press and YouTube.

## Caveats

- Ranking-style prompts throughout. This prompt type naturally pulls
  review/comparison sites, so the Earned share is probably higher than
  for an average query.
- API endpoints and 2025 model versions (gpt-4o-search-preview, Claude
  3.5 Sonnet), not consumer interfaces. Engines and source mixes have
  changed since (see the Reddit notes on [[ai-citation-landscape]]).
- Domain labelling done by GPT-4o; YouTube counted as Social. No
  inter-rater checks reported.
- No significance testing; most results are shares and heatmaps.
- The optimisation agenda (schema "with extreme rigor", earned media
  as "the core GEO strategy") is extrapolation from source-mix
  observations. Nothing in the paper tests whether doing these things
  changes visibility. The closing section reads as a pitch for
  managed GEO services.

## What this updated

- [[ai-citation-landscape]]: Brand/Earned/Social mix by engine and
  intent, cross-language and paraphrase stability, local fragmentation.
  New conflict on Perplexity/Gemini UGC share.
- [[ai-source-selection-biases]] (created): earned-media and big-brand
  bias.
- [[reddit-and-community-sources-in-ai-search]]: Social share by
  engine (YouTube-driven for Perplexity).
- [[geo-content-optimization-tactics]]: multilingual earned-authority
  strategy; justification-rich comparison content.
- [[digital-pr-strategy]]: earned-media evidence and local-language
  coverage.
- [[ai-answer-volatility]]: language vs paraphrase sensitivity.
- [[generative-engine-optimization]]: academic support for "SEO
  necessary but not sufficient".
