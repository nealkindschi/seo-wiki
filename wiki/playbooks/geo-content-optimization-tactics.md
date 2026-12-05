---
type: playbook
tags: [seo, aeo]
updated: 2026-12-05
---


# GEO Content Optimization Tactics

**Why/when to use this:** Apply these when writing or revising content
you want cited/quoted by generative engines (AI Overviews, Perplexity,
ChatGPT search, etc.), as opposed to classic keyword-ranking SEO. See
[[generative-engine-optimization]] for the underlying concept. For
classic organic-SERP ranking tactics specifically, see
[[classic-seo-ranking-factors]] instead — the two overlap in places but
are grounded in different correlation studies. If a specific page
already isn't getting cited and you're not sure why, run
[[geo-diagnostic-checklist]] first to identify which layer is failing
before picking a tactic below.

Ranked by measured visibility improvement
([[geo-generative-engine-optimization-aggarwal-2023|source]]), from best
to worst, tested against a no-optimization baseline:

## Tier 1 — High performing (do these)

1. **Quotation Addition** — add credible, quotable quotes from relevant
   sources. Best overall performer: up to +40% on the benchmark, +22%
   validated live on Perplexity.ai.
2. **Statistics Addition** — include quantitative statistics instead of
   qualitative/vague claims wherever possible. +37% validated live on
   Perplexity.ai (Subjective Impression metric).
3. **Cite Sources** — add citations to credible sources for factual
   claims. Especially effective for lower-ranked content (see
   [[generative-engine-optimization]]'s equity finding — up to +115% for
   a rank-5 site).
4. **Fluency Optimization** — improve the fluency/flow of the writing
   itself, no new content required. +15–30%.
5. **Easy-to-Understand** — simplify language/reduce jargon. +15–30%.

**Best combination tested:** Fluency Optimization + Statistics Addition
together outperformed any single tactic by 5.5%+. If you can only pick
one pairing, use this one.

> **Contested (2026-11):** DEJAN's 2,249-experiment LLM re-ranking
> study found the opposite of Tier 1 for credentials — statistics and
> study citations, .gov/.edu citations, awards, and expert endorsements
> were among the *least* effective edits. See the next section and the
> Conflicting Evidence entry on [[generative-engine-optimization]].

## Framing and query alignment beat credentials (LLM re-ranker win rates)

Per [[dejan-content-optimization-engine-2026]] (2,249 experiments, 113
client sites, an LLM ranker judging each one-change edit against the
page's real competitors; vendor data, not public). Share of tested
ideas that produced a real rank gain:

| Idea family | Win rate | Strongest single levers | Win rate |
|---|---|---|---|
| Framing (list, definition, how-to angle) | 31.4% | "Best of" / top-N framing | 38.4% |
| Alignment (query words and intent) | 26.2% | "What is" / definition framing | 36.7% |
| Architecture (opening line, sentence length, formatting) | 25.4% | Clear category definitions | 33.3% |
| Style (voice, readability) | 25.2% | Short, concise sentences | 33.1% |
| Substance (facts, entities, numbers) | 25.1% | How-to / step-by-step framing | 30.9% |
| Proof (awards, endorsements, citations) | **15.4%** | Matching query intent | 27.7% |

Weakest single levers: awards/certifications 13.1%, expert endorsements
14.8%, scale signals 15.6%, statistics and study citations 18.2%,
.gov/.edu citations 18.9%, adding more raw numbers 20.7%.

How to use it:

- **Fix framing and query match first.** Decide whether the page should
  be a list, a definition, or a how-to for the target query, and make
  the opening line answer it directly. "Best of" framing also matches
  the dominant fanout injection pattern ([[listicles-in-ai-search]]).
- **Keep credentials for humans and E-E-A-T**, but don't expect them to
  tip an LLM choosing between comparable pages.
- **Test every edit in context.** For Gemini, the two strongest positive
  factors also appeared on the negative list — a lever can help one
  competitive set and hurt another. ~3 of 4 edits did nothing or hurt.

## Publish citation-ready primary research/benchmarks

Per [[growth-memo-why-most-original-data-never-gets-cited]] — this
sharpens Tier 1's "Statistics Addition"/"Cite Sources" tactics: having
original data isn't enough, and most organizations' proprietary data
still fails to get cited because of *how* it's packaged, not because
the numbers themselves are weak. In one 301-page citation dataset,
primary research was rare (2.7% of pages) but earned 3.3x the citation
density of other content — and 75 of 90 primary-research citations came
specifically from **benchmarks** (named items compared head-to-head on
a measurable axis), not data dumps or narrative-buried stats.

- **Frame it as a comparison, not a data drop.** Structure the page
  around "which option is best on X" with a table of named
  competitors/options — this only works in topics that have a natural
  comparison axis (speed, cost, latency, performance); topics without
  one (e.g. category education content) don't see this effect.
- **Lead with the result.** Put the comparison finding in the first 30%
  of the content, not buried after setup/narrative. Per
  [[growth-memo-why-proprietary-data-is-your-most-defensible-asset]],
  this isn't just directional advice — **44.2% of all citations come
  from the first 30% of a page** in that source's dataset, one of the
  more concentrated placement effects measured in this wiki.
  Independently corroborated: [[similarweb-how-to-be-the-brand-ai-recommends-2026]]
  states the same figure ("44% of AI citations come from the first 30%
  of a page") from a separate analysis — two independent sources
  converging on the same number.
- **Owning the data doesn't guarantee the citation.** Per
  [[growth-memo-why-proprietary-data-is-your-most-defensible-asset]], an
  aggregator can repackage someone else's original research into a
  cleaner, more extractable format and capture the citation instead of
  the data's originator — publishing proprietary data is necessary but
  not sufficient; the structural packaging tactics on this list are what
  actually wins the citation.
- **More unique figures correlates with higher originality/information
  gain.** Per the same source (On-Page.ai data), pages with 15+ unique
  figures averaged an information-gain score of 62.1 vs. 40.2 for pages
  with minimal original data — "most pages are middling on originality,"
  so genuine data differentiation (not just more content) is what
  separates the two tiers.
- **Box the methodology visibly**: sample, timeframe, measurement
  approach, and confidence level, as a distinct callout — not folded
  into prose.
- **Use real, labeled first-party data**, not synthetic estimates —
  and say so explicitly.
- **Link raw data/sources** so claims are independently verifiable.
- **Show credibility signals**: dated corrections and acknowledged
  limitations outperform a page that claims no caveats.
- **Structure headings so a question maps directly to an answer** —
  AI-retrievable structure, not just human-readable prose.
- **Keep the URL stable.** In the source dataset, 64 of 365 cited URLs
  were dead or redirected, taking 203 citations offline — don't
  reorganize or relaunch a benchmark page's URL once it's earning
  citations.
- **Don't gate it.** Proprietary data behind a lead-gen form can't be
  crawled/cited — if citation is the goal, publish the benchmark
  itself openly, even if a deeper report stays gated.
- **Make it corroborable.** At least one production AI engine
  (Baidu) filters documents whose answer-relevant factual claims
  can't be verified externally
  ([[baidu-answer-oriented-context-construction-2026]]). Pair original
  data with visible methodology and third-party coverage. Unresolved
  tension, see [[ai-citation-landscape]] § Conflicting Evidence.

## Optimize for absorption, not just citation count

Per [[citation-selection-vs-absorption-geo-framework-2026]] — getting
cited and being *used* substantially within an answer are separate
achievements, so don't stop at "am I cited":

- **Structure content as reusable semantic units** ("Evidence-Container
  Hypothesis"): clear topical scope per section, modular
  headings/sections that stand alone when extracted, and real evidence
  density — not just length or a Q&A wrapper.
- **Lead with high-absorption evidence genres**: definitions, direct
  comparisons, and code/procedural steps measurably increase how much
  of your content ends up used in the answer (definitions +57%,
  comparisons +55%, code +77% in the source study).
- **Q&A formatting alone isn't a shortcut.** Wrapping content in a
  question-and-answer structure without backing it with real evidence
  density showed a *negative* relative influence effect in this study
  — the formatting has to carry substance, not stand in for it.
- **Match structure to the target platform's citation pattern.**
  Engines that cite broadly-but-shallowly (e.g. Perplexity-style
  behavior) reward being one of many usable sources; engines that cite
  narrowly-but-deeply (e.g. ChatGPT-style behavior) reward being the
  clearly best single source for a sub-claim — a one-size-fits-all
  structure strategy underperforms a platform-aware one.
- Don't over-read this as causal: the source study is explicit that its
  findings are correlational/descriptive, not proven optimization
  rules — treat these as informed hypotheses to test, not guarantees.

## Focus over comprehensiveness (fan-out breadth finding)

Per [[airops-fan-out-effect-2026]] — nuances the Tier 1 tactics above:
being retrieved and relevant is necessary but writing an exhaustively
comprehensive page can actively *hurt* citation odds relative to a
focused one:

- **Don't try to cover every fan-out subtopic.** Controlling for query
  relevance, pages covering 26-50% of a query's fan-out subtopics were
  cited more often (38.2%) than pages covering 100% (34.0%). Matching
  3-4 distinct subheadings reduced citation 6pp versus matching only
  0-1 — write a focused, high-relevance answer rather than a
  comprehensive guide.
- **Heading-query match matters more than depth.** Pages with headings
  closely matching the query's language cited 41.0% of the time (0.90+
  similarity) vs. 29-30.2% for weak matches — write headings that
  mirror likely query phrasing, not generic section titles.
- **Retrieval rank is the real gatekeeper — content quality can't
  compensate for it.** Position 1 in ChatGPT's retrieval results = 58.4%
  citation rate vs. 14.2% at position 10, a gap that overwhelms every
  content-level signal measured. This means classic retrieval-
  eligibility work (technical crawlability, ranking well enough to be a
  retrieval candidate at all — see the Technical crawlability checklist
  below) is a harder prerequisite for AI citation than previously
  documented in this wiki, not just for classic SERP ranking.

## LLM-chat-specific tactics (distinct from AI Overview optimization)

Per [[wix-generative-engine-optimization]] — see
[[generative-engine-optimization]]'s new GEO-vs-AI-Overview distinction
section for why this is a separate target from the rest of this
playbook, which mostly concerns Google's AI-Overview/citation behavior.

- **On static pre-trained LLMs (Claude, older GPT, Gemini 1.5,
  NotebookLM), optimize for brand mentions, not links** — these models
  rarely surface links at all, so track bulk brand/entity queries as
  your visibility metric instead of referral traffic.
- **Use the feedback loop.** Thumbs-up/down responses on incorrect
  brand information can correct a static model's answers even between
  training updates — worth doing as an ongoing maintenance task, not
  just a one-time fix.
- **On search-augmented LLMs (Perplexity, Copilot, GPT-4), optimize for
  the underlying search engine**, not the LLM directly — Copilot
  visibility tracks Bing rankings, for example, not Google's. Check
  core queries at regular intervals since visibility fluctuates like
  search rank.
- **Build internal links from already-cited pages to pages you want
  newly cited.** When a search-augmented LLM already references a page
  (check by querying it), that page is the highest-leverage internal-
  link source for pulling other pages into the LLM's citation set — an
  LLM-citation-specific variant of [[link-and-anchor-text-best-practices]]'s
  cornerstone-content linking guidance.
- **Manage the LLM crawl deliberately.** LLM crawlers exist to help the
  model understand content, not to rank it — they don't need access to
  navigation/pagination pages the way a ranking crawler might benefit
  from; prioritize crawler access to brand/product/service content
  instead. Known user agents: `OAI-SearchBot`/`ChatGPT-User`/`GPTBot`
  (ChatGPT), `BingBot` (Copilot), `Google-Extended` (Gemini; confirmed by Google docs 2026-12-03,
  previously marked inferred),
  `ClaudeBot` (Claude), `PerplexityBot` (Perplexity) — see
  [[robots-txt-strategy]] for directive syntax and
  [[ai-crawlers-and-user-agents]] for the current, fuller list.
- **Go beyond content optimization — engage the platforms directly**:
  publisher content-partnership programs (OpenAI, Perplexity Publisher
  Program), custom GPTs (which also rank on Google and can embed
  outbound links), and Perplexity Pages (curated in-app brand
  experiences) are direct-visibility channels with no content-SEO
  equivalent elsewhere in this playbook.

## Chunk-level ("Fraggle") optimization and relevance-scoring tools

Per [[ipullrank-optimize-for-sge]] (2024, the oldest tactical source in
this playbook — treat the mental model as durable, the specific
case-study numbers as dated/anecdotal) — the underlying mechanism
behind the "focus over comprehensiveness" finding above: Google AI
Overviews' RAG pipeline retrieves and cites specific text chunks
("Fraggles"), not whole pages.

- **Optimize at the chunk/section level, not just the page level.**
  Identify which specific paragraph or section is likely to be
  retrieved for a target query, and make *that* chunk clear, complete,
  and self-contained — a great page with one weak target section can
  still fail to get cited.
- **Score chunk relevance before publishing**, using tools like
  MarketBrew's AI Overviews Visualizer, Orbitwise, SurferSEO, or
  MarketMuse. Target 80%+ similarity to currently-surfaced
  top-performing chunks as a practical pre-publish benchmark.
- **Supplement keyword research with People Also Ask and platform
  follow-up/related searches**, not just seed keywords — folds directly
  into [[keyword-mapping-and-cannibalization]]'s "expand keyword
  variations" step when the target is AI Overviews specifically.
- **AI Overview content has three format types** — informational
  (paragraphs/lists/images/citations), local (+ maps/Business
  listings), and shopping (+ product cards) — match your optimization
  tactics to the format your query actually triggers (e.g. Shopping
  Graph/product-feed optimization only matters for shopping-format
  queries).

## Patent-based selection mechanics (Google AI Overviews specifically)

Per [[richsanger-ai-overview-patent-insights]] (analysis of Google
patent US11769017B1) — a more mechanistic account of *why* the
chunk-level and query-fanout tactics above work, specific to Google AI
Overviews:

- **Two-stage selection**: Google drafts an AI Overview summary from
  direct-match query results, then separately verifies each candidate
  citation via **embedding distance** — semantic similarity between the
  generated summary statement and the actual source text — before
  including a link. Write content whose phrasing is semantically close
  to how the *answer* would plausibly be summarized, not just close to
  the query's literal wording.
- **You must already be a ranking candidate.** AI Overviews reuse
  pre-ranked index results rather than re-scoring content in real
  time — this is the same retrieval-eligibility gate as the Technical
  crawlability checklist below, restated with patent-level detail:
  no rank, no AI Overview inclusion, regardless of content quality.
- **Position 1-2 for the primary query drives direct-match inclusion**:
  53% link-inclusion rate at position 1, ~50% at position 2, dropping
  meaningfully further down — ranking top-2, not just top-10, is the
  target if the primary keyword is your inclusion pathway.
- **The related/reformulated-query pathway is the bigger lever**:
  targeting adjacent, less-competitive related queries raised link
  inclusion from 46% to over 67% in the cited research — often a more
  tractable win than fighting for position 1-2 on a highly competitive
  primary keyword.
- **YouTube is a third, separate pathway** into AI Overviews alongside
  ranking well in text results — consistent with the brand-level
  YouTube-correlation finding below.
- **Sector pattern**: Health, Finance, and Education trigger AI
  Overviews disproportionately often (informational-query-heavy),
  with YouTube/Wikipedia/Investopedia dominating as linked sources for
  informational queries in those sectors.

## Structural findings (word count, headings, schema, readability)

Per [[airops-fan-out-effect-2026]]:

- **Word count sweet spot: 500-2,000 words.** Pages over 5,000 words
  underperformed shorter content (28.6% vs. 30.5% citation) — don't
  assume longer/more thorough always wins.
- **4-10 H2-H4 headings optimal for articles** (33.2% citation); product
  pages performed best with **zero** headings (43.2%) — structure
  guidance is page-type-specific, not universal.
- **Add JSON-LD schema markup**: +6.5pp citation advantage overall.
  Strongest types: MedicalWebPage (47%), BreadcrumbList (46.2%),
  FAQPage (45.6%).
- **Write at a college reading level** (Flesch-Kincaid 16-17): 35.9%
  citation, outperforming both simpler and more academic writing.

## Reduce perplexity and front-load core claims

Per [[goliath-david-generative-search-perplexity-2025]] (4,060 queries,
98,477 sites, Google AI Overview) — a linguistic-level lever distinct
from the structural/schema findings above:

- **Lower-perplexity writing gets cited more.** A one-standard-
  deviation drop in a page's perplexity (more predictable, less
  convoluted phrasing — think clear, conventional sentence structure
  over dense or idiosyncratic prose) raised citation probability from
  ~47% to ~56% in this study. This is a property of how easily the
  underlying language model processes the text, separate from topical
  relevance.
- **LLM-based content polishing is worth doing, and doesn't just
  homogenize you into the pack.** Rewriting a page for fluency/lower
  perplexity increased AI Overview citation diversity in this study
  (+1-2 additional sources cited on average) rather than narrowing the
  citable pool — don't avoid polishing content for fear it'll make you
  indistinguishable from lower-quality competitors also using it.
- **Front-load your core argument.** Content near the beginning of a
  document gets preferential consideration by generative retrieval —
  consistent with the inverted-pyramid guidance in
  [[seo-copywriting]] and the chunk-level ("Fraggle") optimization
  above, now with citation-specific evidence behind it.
- Practical test method: because this preference is intrinsic to the
  LLM family rather than platform-specific engineering (reproduced
  independently via Gemini's RAG API), you can offline-test a page's
  citability using a RAG pipeline built on the same/similar model
  family before publishing, rather than waiting to observe live AI
  Overview behavior.

## Write for sentence-level extraction (grounding snippets)

Per [[dejan-grounding-snippets-2026]] (7,060 queries, 883,262 snippets;
directional) — the mechanism under the front-loading and
focus-over-comprehensiveness findings above. See [[grounding-snippets]].

- **Each query gets ~2,000 words of grounding, split by rank** (#1 ≈
  28%, #5 ≈ 13%). Length doesn't buy more share: coverage drops from
  ~61% (<1,000 words) to ~13% (3,000+), and selection plateaus near
  540 words. Make the page dense, not long.
- **Opening paragraphs are extracted almost wholesale** — put the
  answer, the category definition, and key facts there.
- **Write sentences that stand alone.** Extraction is per sentence and
  stitched with ellipses, so pronouns and "as mentioned above" lose
  their meaning.
- **Keep core service info, process steps, pricing, and examples in the
  main text** — those survive. Navigation, boilerplate, promos, and
  verbatim testimonials get dropped.
- **Strip structural noise** (inline TOCs, repeated headers, stray
  markers) from the main content; it gets scored like sentences.
- **Cover the fanout angles** a question splits into, since each
  sub-query extracts separately ([[query-fanout]]).
- Check what actually gets pulled with a grounding-snippet tool (e.g.
  DEJAN's free snippets.dejan.ai) rather than guessing.

## Freshness by vertical

Per [[airops-fan-out-effect-2026]] — extends the existing "keep content
fresh" guidance with a specific age curve and vertical-level variance:

- **Optimal content age is 30-89 days** (32.8% citation); content over 2
  years old declines (-5pp); content under 30 days old also underperforms
  slightly (25.3%), likely an indexing-delay effect rather than a
  genuine freshness penalty.
- Freshness only meaningfully helps when relevance is already strong
  (+4.2pp advantage) — among weak query-match pages, age effects are
  negligible, so don't expect a refresh alone to fix a fundamentally
  off-topic page.
- **Vertical-specific gaps**: Finance shows a 15pp gap between fresh and
  5+-year-old content, Travel shows the largest gap in the dataset
  (19pp); e-commerce content freshness barely matters — prioritize
  refresh cycles by vertical, not a blanket schedule.

**Unresolved tension**: [[ahrefs-why-chatgpt-cites-pages-2026]] found
the opposite pattern within search-result citations specifically —
older/established pages (median ~500 days) cited more than fresh ones
— though its own news-vertical data does show a freshness preference,
partially consistent with the above. See
[[ai-citation-landscape]]'s Conflicting Evidence section. Until
resolved, don't apply a single universal freshness curve — check
whether your content type more closely resembles a search-result page
or a news article.

**Content time, not publish date** (2026-12-05): Baidu's production AI
Search judges freshness by *when the described state applied*, using a
per-query expiry boundary
([[baidu-answer-oriented-context-construction-2026]]). Re-dating a page
without changing the facts would not pass that check. Update the
content, label effective dates and versions, and leave
still-accurate older pages alone. See [[ai-context-readiness-checklist]].

## Authority-building caveat (unresolved conflict)

Per [[airops-fan-out-effect-2026]], domain authority/backlinks showed no
positive (slightly inverse) correlation with which *specific page* gets
cited, once retrieval rank and relevance are accounted for — this is in
tension with the brand-level authority correlations in
[[ai-visibility-correlation-factors]] and
[[growth-memo-topics-matter-for-third-party-authority]] (see that page's
Conflicting Evidence section, unresolved). Practical takeaway until
resolved: don't rely on authority-building alone to win a specific page's
citation — prioritize retrieval rank and query-relevance work first;
treat brand-level authority-building as a separate, longer-horizon
strategy rather than a lever for any one page's citation odds.

## Tier 2 — Modest performers

6. **Authoritative tone** — rewrite to sound more persuasive/authoritative.
   Small or no significant improvement on average — generative engines
   are largely robust to tone alone. Works better in specific domains
   (see table below) than as a general-purpose tactic.
7. **Technical Terms** — add domain-specific technical vocabulary.
   Modest, inconsistent gains.

## Tier 3 — Don't bother (traditional SEO tactics that don't transfer)

8. **Unique Words** — adding rare/unique vocabulary. ~0% improvement.
9. **Keyword Stuffing** — the classic SEO tactic. **~0% or negative** on
   the benchmark, and measured **10% worse than baseline** when validated
   live on Perplexity.ai. Do not use this for AEO/GEO purposes.

## Also don't bother (per Google's official guidance)

Per [[google-ai-optimization-guide]], Google explicitly says these do
**not** help visibility in AI Overviews/AI Mode — don't spend effort on:

- Creating `llms.txt` files or other special AI-only markup/text files —
  Google Search doesn't use them.
- "Chunking" content into unnaturally small pieces for AI to parse.
- Obsessing over structured data specifically for AI purposes (still fine
  to use for general SEO, just not an AI-visibility requirement).
- Pursuing inauthentic mentions or backlinks.
- Rewriting content in a way that's specifically "for AI" rather than for
  people — write for people first (see
  [[generative-engine-optimization]]'s Conflicting Evidence section on
  how this squares with the tactics above).

## Provider-specific tactics

Per [[ai-citation-landscape]], ChatGPT/Claude/Gemini cite from largely
non-overlapping sources — treat them as separate targets, not one
generic "generative engine":

- **Targeting ChatGPT or Claude?** Invest in a solid **Wikipedia**
  presence — it's a top-3 cited domain in 12/17 industries for ChatGPT
  and 8/17 for Claude. Skip this if Gemini is your main target (top-3 in
  only 3/17 industries for Gemini).
- **Targeting Gemini?** Reddit presence matters — it's Gemini's single
  most-cited domain (2.4% of citations) and essentially absent for the
  other two providers. Quora shows up prominently for Gemini too.
- **Targeting Claude specifically?** It cites far less often (55% of
  responses) but much more deeply (13 citations) when it does, and
  favors academic/reference sources like PubMed Central. It never cites
  YouTube — don't rely on video content to reach Claude.
- **Local/"best of" queries (hotels, restaurants, services)**: ChatGPT
  leans heavily on **Google Maps** results, not articles or reviews
  (188 citations per 1,000 such queries) — a current, accurate Google
  Business Profile matters more than written content here. Claude
  essentially doesn't do this.
- **Keep content fresh**: 57% of journalism citations are from the past
  12 months — publishing once and never updating loses ground to
  freshly-dated coverage over time.
- **Consider short-form, cross-topic coverage**: Axios is the one
  outlet that breaks through across most industries in ChatGPT's
  citations, plausibly due to its concise, high-frequency format —
  worth testing as a content-format hypothesis, not just a content-style
  one.

## Measure presence, portability, and concentration separately

Per [[sej-the-consensus-gap]] — don't rely on a single blended "AI
visibility" score, since engines pull from largely disjoint source
pools (only 2.35-2.45% of cited URLs appear across ChatGPT, Perplexity,
and Google AI Overviews for the same prompt; 91% appear in only one):

- Track **presence** (do you appear in any engine at all),
  **portability** (do the same cited URLs survive across engines), and
  **concentration** (what share of your citations comes from one
  engine) as three separate numbers, not one composite score.
- Don't assume ranking well in one engine predicts ranking in another —
  treat each engine as a genuinely separate optimization target (this
  reinforces the [[ai-citation-landscape]] provider-specific guidance
  above, now with direct URL-level overlap data rather than just
  domain-mix differences).
- **Prioritize explanatory content** (guides/tutorials) over
  brand-centric or transactional pages if cross-engine portability is
  your goal — guides/tutorials showed the highest (still low, 2.3%)
  portability, vs. 1.1% for homepages. Ask "does this page directly
  answer the query well" (utility) rather than "does this page
  represent our brand well" (brand centrality) — the source's framing
  is that engines favor the former.
- Pick a priority engine deliberately rather than chasing generic
  cross-engine visibility — given how low universal portability is
  (even Wikipedia is only 1.3% universal), spreading effort thin across
  all engines may be less effective than committing to the 1-2 engines
  that matter most for your actual audience/business.

## The three-layer source strategy (works across all engines at once)

Per [[brightedge-ai-search-same-brands-different-sources]] — despite the
low source-level portability above, *brand*-level recommendations
converge much more across engines (36-55% brand overlap vs. 16-59%
source overlap). This means one unified strategy, weighted per engine,
can beat five separate playbooks:

- Build presence across all three layers every engine draws from, just
  weighted differently per engine:
  1. **Authority** — trade associations, analyst firms, standards
     bodies, vertical-specific experts. Treat "authority" as
     **category-relative**, not a fixed .gov/.edu checklist — identify
     which authoritative sources actually dominate citations in *your*
     specific category.
  2. **Commercial & Editorial** — PR, trade press, review-site
     visibility, comparison content. This is the single widest lever:
     37-51% of citations across *every* engine studied, the largest
     layer everywhere.
  3. **UGC** — video, forums, community/creator coverage. Low overall
     share for most engines, but **non-negotiable specifically for
     Google AI Overviews** (~18% of its citations, with a single video
     platform alone at 10.6%) — understand which specific videos/forum
     threads it cites and earn authority within those conversations,
     rather than producing generic short-form video.
- Weight engine investment by where your actual buyers are: B2B/SaaS
  audiences skewing ChatGPT/Perplexity → emphasize authority +
  commercial/editorial, UGC supplemental. Consumer audiences skewing
  Google AI Overviews → emphasize UGC + commercial/editorial, authority
  reinforcing.
- Track Google's own surfaces separately rather than as one "Google AI"
  bucket — AI Mode and AI Overviews share 59% source overlap with each
  other (a win on one plausibly transfers), but Gemini overlaps *more*
  with ChatGPT (39%) than with either Google surface (27-34%) — Gemini
  needs its own strategy, not a "just optimize for Google" shortcut.

## Five-component intent framework and AI-reuse formatting

Per [[similarweb-how-to-win-the-race-for-gen-ai-search-2026]] — a more
granular way to align content with what an AI retriever selects than
matching a query's keywords alone. Break each target prompt into five
intent components and make sure content satisfies all five:

1. **Task intent** — what the user wants to accomplish (compare,
   choose, define, troubleshoot, plan, evaluate, configure, summarize).
2. **Format intent** — how the answer should be structured (steps,
   bullet list, comparison table, definition, checklist, pros/cons).
3. **Entity intent** — which specific brands/tools/concepts must be
   named.
4. **Depth intent** — how detailed the answer should be (high-level
   overview vs. expert deep-dive vs. beginner explanation).
5. **Constraint intent** — requirements the answer must respect (budget,
   speed, region, year, difficulty level, niche audience). The more
   granular the constraint match, the better the citation odds.

**AI-reuse formatting checklist** (make selected content easy to extract
and cite):
- [ ] Concise TL;DR (40-80 words) at the top of the page
- [ ] A "Short answer" block using bullets or numbered steps
- [ ] Clear H2/H3 headings that mirror likely user phrasing
- [ ] Short, atomic paragraphs — one idea per block
- [ ] Predictable templates the model recognizes (definitions,
      comparisons, FAQs, steps)
- [ ] Schema markup where relevant (FAQPage, HowTo, Article)
- [ ] Explicit, consistent entity naming throughout

## Measuring AI visibility as sustained topical authority

Per [[similarweb-how-to-be-the-brand-ai-recommends-2026]] (quoting
Aleyda Solis) — a concrete visibility-measurement target that sharpens
the wiki's general "track presence per topic" guidance:

- Don't chase perfection on any single prompt. Build structured prompt
  sets reflecting real buyer journeys — representative prompts across
  key topical hubs, product categories, and funnel stages (early
  research through final transaction).
- Ask "are we consistently visible across this intent category?" rather
  than "are we showing up for this one query?"
- **Target being cited/mentioned in roughly 70-80% of relevant,
  high-intent prompts within a topic cluster** as the bar for "won" — a
  concrete, quotable target where the wiki previously only had
  qualitative "track presence per topic" guidance.

## Third-party authority building (topic-specific)

Per [[growth-memo-topics-matter-for-third-party-authority]] — extends the
three-layer source strategy above with tactics specifically for earning
third-party citations/mentions:

- **Map trusted sources per topic, not per category.** Trusted-source mix
  can shift sharply even within one category depending on the specific
  query topic (competitor domains: 33.5% of citations for invoicing
  queries vs. 7% for business-startup queries) — build a source map for
  each topic you're targeting rather than assuming one map covers a
  whole category.
- **Concentrate in fewer, higher-authority placements rather than
  spreading thin.** Authority gains are tiered, not linear — three
  placements in a top-decile-authority source outperformed a dozen
  placements across low-authority sites in the source's 1,000-domain
  analysis. Prioritize getting into the top 1-2 outlets AI already cites
  for your topic over broad low-authority PR/guest-post campaigns.
- **Use named, credentialed authors instead of brand-account bylines.**
  Fresh, expert-authored, clearly time-stamped content earned faster
  visibility than faceless brand-account publishing (per LinkedIn's
  analysis, cited in the source).
- **Prioritize targets with a two-factor score.** Per
  [[similarweb-how-to-win-the-race-for-gen-ai-search-2026]], once you've
  identified the domains and specific cited URLs AI relies on for a
  topic, rank outreach targets by **Influence score** (how authoritative
  the domain is within that specific topic) × **Prompt frequency** (how
  often that URL is cited across user prompts) — the higher the combined
  score, the more citation impact a mention there is likely to have.
- **Action checklist**:
  - [ ] Identify 2-3 credible subject-matter experts to author/be quoted
        in third-party content.
  - [ ] Map which sources AI already cites for your specific topics
        (not just your category).
  - [ ] Concentrate outreach/PR effort on the highest-authority
        publications in that map.
  - [ ] Pursue nofollow placements too — citation value doesn't require
        a dofollow link.
  - [ ] Create embeddable data assets (charts/widgets other sites can
        embed, carrying a link back).
  - [ ] Publish on LinkedIn for faster indexing/visibility alongside
        primary publication.

## Target common query-fanout injection angles

Per [[peec-ai-chatgpt-query-fanouts-2026]] (5M query fanouts,
ChatGPT/Perplexity/Grok, April 2026) — write toward the hidden
sub-queries an engine actually issues, not just a page's literal
target query:

- **Cover comparison/best-of/review angles explicitly**, even if the
  target query doesn't use that language — ChatGPT injects "best" into
  24.3% of advice-style questions and "reviews" is its third
  most-injected word overall. A page that already addresses "best X,"
  "X vs Y," and "X reviews" framing is more likely to match what the
  engine is actually retrieving against.
- **Maintain a review-platform presence** (G2, Glassdoor, Sitejabber,
  or category-equivalent) since ChatGPT actively searches review
  content even when the user didn't ask for it — this shapes brand
  description regardless of whether your own site ranks for the
  literal query.
- **Keep a current-year reference current** on pages likely to be
  fanned out with a year token (5.44% of ChatGPT prompts get one
  injected) — stale "2024" mentions on an otherwise-good page can
  mismatch a freshness-weighted fanout subquery.
- **If targeting Grok specifically**, note it fans out far more
  aggressively (6.8 subqueries/query vs. ChatGPT's 2.1) and explicitly
  site-targets a small set of trusted domains (Reddit, Wirecutter,
  Consumer Reports) at very high rates — presence within those
  specific trusted sources may matter more for Grok visibility than
  general on-site optimization.
- **Don't rely on ranking for a query's literal phrasing alone** —
  since fanout results are combined via Reciprocal Rank Fusion,
  content that surfaces across multiple fanout angles (e.g. both a
  "best X" list and an "X reviews" page) has a structural ranking
  advantage over content matching only one angle.

## Optimize for search-index citation and semantic relevance (ChatGPT)

Per [[ahrefs-why-chatgpt-cites-pages-2026]] (1.4M ChatGPT prompts) —
sharpens the "get retrieved, then compete on relevance" framing above
with source-type-specific data:

- **Prioritize ranking in the search index over other channels.**
  ~88% of ChatGPT citations come from the search-index reference type;
  Reddit, YouTube, and academic sources are each cited under 2% of the
  time even when retrieved — classic search visibility remains the
  dominant lever for ChatGPT citation specifically.
- **Write toward semantic alignment with likely fanout sub-queries,
  not just the surface prompt.** Cited pages score meaningfully higher
  on title-level semantic similarity to both the user's literal prompt
  (0.602 vs. 0.484 for non-cited) and ChatGPT's internal fanout
  sub-queries (0.656) — reinforces the query-fanout-angle tactic above
  with a direct relevance-score mechanism.
- **Use natural-language URL slugs.** Search results with
  natural-language slugs were cited at 89.78% vs. 81.11% for
  non-natural-language URLs — a small but measurable structural lever.
- **Don't expect Reddit presence to earn direct citation** — it's
  retrieved constantly (67.8% of all non-cited URLs) but rarely
  attributed. Treat Reddit presence as shaping ChatGPT's background
  understanding/consensus of a topic, not as a citation-generating
  channel in its own right.

## Target listicle rank, not just listicle inclusion

Per [[peec-ai-listicle-rank-effect-2026]] (see
[[listicles-in-ai-search]] for the full listicle picture) — extends
the third-party authority-building guidance above with a rank-specific
tactic: getting *into* a third-party listicle isn't the finish line,
since position within it measurably shifts visibility, answer
placement, and mention count.

- **Identify which listicles AI engines actually cite repeatedly** for
  your commercially important prompts, not listicles in general — a
  low-retrieval listicle contributes little regardless of your rank in
  it.
- **Concentrate on rank within those specific sources.** Five strong
  placements in frequently-cited listicles outperform fifty placements
  in rarely-retrieved ones — this reinforces the topic-specific
  authority-building guidance above ("concentrate in fewer,
  higher-authority placements").
- **Match strategy to market maturity.** In fragmented/emerging
  markets, prioritize immediate rank/placement work (steepest rank
  dropoff, biggest marginal win from #1). In established markets,
  pair listicle rank work with broader brand-building — rank
  sensitivity is flatter once a brand is already included.
- **Weight effort by target engine.** Tight-retrieval engines (ChatGPT,
  GPT-5 Search, Microsoft Copilot) reward top listicle rank more
  heavily than broad-retrieval engines (Google AI Overview, AI Mode) —
  prioritize listicle-rank work if those tighter-retrieval engines are
  your primary target.

**Caution — self-promotional listicles are not a recommended shortcut.**
Per [[peec-ai-self-promotional-listicles-2026]], publishing a
self-promotional "best of" listicle on your own domain does still get
cited on some platforms (~11% of citations in the studied sector,
higher on Google AI Mode/Perplexity than ChatGPT) — but this is
reported as an inconsistent retrieval-filtering gap, not a validated
tactic. Third-party listicle placement, authentic third-party reviews,
and educational content remain the recommended path; see
[[e-e-a-t-and-page-quality]] for the trust/disclosure risk of
undisclosed self-interest.

**It can actively backfire.** Per
[[sej-why-calling-yourself-the-best-2026]], even when a self-ranked
listicle *does* get cited by Google AI Overviews, the AI's actual
recommendation goes to a competitor named within that same listicle
roughly 69% of the time — your own content ends up promoting a rival,
unless you already have strong pre-existing authority signals (high
Domain Rating, backlink volume, established AI-mention frequency).
Google has reportedly also begun demoting domains with a pattern of
excessive self-promotional content and adding AI Overview disclaimer
language around "self-proclaimed expert" sources. If you don't already
have strong domain authority, skip self-ranked listicles entirely and
invest in earning a mention in someone else's.

## Brand-level visibility factors (correlational, not causally tested)

Per [[ai-visibility-correlation-factors]] — unlike the Tier 1-3 tactics
above, which were causally tested via controlled experiment, these are
**correlations only** (explicitly not causation per the source):

- **Build a YouTube presence.** Of all factors studied, YouTube mentions
  correlated strongest with AI-mention visibility (~0.737) — stronger
  than branded web mentions, backlinks, or Domain Rating.
- **Earn genuine mentions rather than manufacturing content volume.**
  Content volume showed almost no correlation with AI visibility —
  publishing more, by itself, isn't associated with more visibility.
- **If you're a smaller/challenger brand without established authority,
  target ChatGPT specifically.** It shows the weakest correlation with
  pre-existing brand-authority metrics of the three platforms studied —
  AI Mode in particular behaves like a "consensus engine" favoring
  already-known brands, so it's a harder surface to break into without
  existing authority.
- Backlinks and Domain Rating still correlate, but are the *weakest*
  correlates measured (0.19–0.33) — don't expect classic link-building
  alone to move AI visibility much.

## Sentiment monitoring and correction

Per [[similarweb-how-to-win-the-race-for-gen-ai-search-2026]] — a
distinct GEO workstream from citation/visibility: being cited isn't
enough if the AI's answer frames the brand negatively, inaccurately, or
as a "budget"/"lower-tier" option, since that shapes user perception
before any click happens. AI answers reflect the tone of the sources
they trust, not an invented judgment.

- **Track sentiment per topic, not just brand-wide** — a brand can read
  positively overall while one specific topic (e.g., a product line or
  use case) carries disproportionately negative framing.
- **Find the root cause before fixing anything**: are review sites
  describing the product inaccurately? Are outdated articles still
  ranking/getting cited? Are competitor comparisons framing the brand
  poorly? Is the brand's own content unclear or missing key information?
- **Fix via two levers, not one**:
  - *On-page*: clarify misunderstood features, correct outdated
    information, directly address the weaknesses users are asking
    about, add explicit positive entity descriptions, include
    structured facts the model can easily reuse.
  - *Off-page*: strengthen or correct the external sources AI relies on
    — fresh expert reviews, updated product comparisons, data-backed
    press mentions, new directory listings, improved UGC, corrected
    Wikipedia/G2/niche-directory entries.
- **Recheck after updates, on a delay.** Sentiment shifts slowly — re-run
  sentiment analysis after content updates, PR improvements, or new
  citations land, rather than expecting an immediate change.

## Query-format AIO risk (which pages to prioritize/audit)

Per [[aio-ctr-impact]], AI Overview trigger rate varies enormously by
query format — prioritize AEO/GEO work on pages targeting these formats,
since they're the most likely to have an AIO inserted above them:

| Query format | AIO trigger rate |
|---|---|
| Comparison ("X vs Y") | 95.4% |
| Review queries | 86.3% |
| Question-format | 85.9% |
| Price/cost/buy queries | 83.4% |
| "Best of" queries | 81.3% |
| "Near me" queries | 76.9% |
| Single-word queries | 27.3% (don't assume short queries are safe) |

Being cited within the AIO on these pages is worth **+120% more clicks**
than not being cited (though still below a no-AIO baseline) — see
[[aio-ctr-impact]] for the full economics.

Two independent activation signals from
[[arxiv-measuring-google-ai-overviews-2026]] (55,393 trending queries,
Mar–Apr 2026) sharpen how to apply the table above:

- **Question phrasing is the single strongest activation lever
  measured**: 64.7% for question-form queries vs. 9.5% otherwise
  (6.8x), and `how`/`why` queries top out at 84.3%/73.4%. If a page
  targets an explanatory "how"/"why" query, assume an AIO will sit
  above it.
- **Query length matters on its own**, not just as a proxy for
  question phrasing: among *non-question* queries, activation runs
  9.9% at one word up to 38.7% at six or more. Long-tail ≠ AIO-safe.
- **Category matters too** — Hobbies & Leisure (46.1%), Science
  (39.9%), Health (26.6%) and Business & Finance (26.2%) run far above
  Beauty & Fashion (3.5%), Politics (7.5%) and Travel (8.7%).

## Verify how you're represented, not just whether you're cited

Per [[ai-overview-grounding-and-fidelity]]
([[arxiv-measuring-google-ai-overviews-2026]]), **~11% of AI Overview
claims are not supported by the sources the AIO credits** — 6.98%
mention nothing in any cited source, 2.66% are directly contradicted
by a cited source. A citation next to a sentence is not evidence the
sentence came from your page.

- [ ] When auditing AIO appearances, check that the claim attributed
      near your citation actually exists on your page — brand-safety
      risk lands on the cited publisher, not the model.
- [ ] Prioritize this check in categories where you'd be blamed for an
      error (Health, Finance, Law) even though those categories score
      *highest* on fidelity — the consequence, not the rate, drives the
      priority.
- [ ] State key facts **literally and in one place**. The "Vague"
      (4.36%) and "Ambiguous" (1.39%) verdicts are source-text
      failures: inferable-but-not-stated, and cited-sources-disagree.
      Explicit, self-contained factual sentences are less likely to be
      paraphrased into either.
- [ ] Don't build AIO-accuracy monitoring on a crawl-the-source-later
      pipeline for anything with live data (pricing, stock, scores,
      availability) — the source will have changed by the time you
      check, and every claim will look like a hallucination. This is
      exactly the artifact that produced the study's anomalous Climate
      score.
- [ ] Note what this **doesn't** buy you: source quality and claim
      fidelity are statistically independent in the study. Improving
      the authority of your content raises citation odds, not the odds
      of being quoted faithfully.

## Measurement checklist: don't panic on CTR alone

Per [[aio-ctr-impact]], a falling CTR on AIO-cited queries can be a
measurement artifact rather than a real problem:

- [ ] Before reacting to a CTR drop, check impressions and clicks
      separately — did clicks actually fall, or did impressions surge
      (meaning you're earning *more* citations, not losing existing ones)?
- [ ] Track organic and paid CTR separately — they respond to AIOs very
      differently and one can look fine while the other looks alarming.
- [ ] Treat single-brand/single-account CTR anomalies with suspicion —
      aggregate benchmarks can be skewed by one outlier account.

## Join the AI search conversation (Google's tips)

Per [[google-ai-search-conversation-2026]] (official, 2026-12-01), on
top of normal SEO:

- [ ] Publish non-commodity content from your own testing or experience
      instead of common-knowledge listicles.
- [ ] Pair text with good images and video; Google says one in five AI
      Mode searches use voice, images or documents.
- [ ] Be active on social and video platforms; first-hand activity there
      can surface in AI responses.
- [ ] Take part in forums, comments and reviews openly and within each
      site's rules. Undisclosed paid praise is called inauthentic.
- [ ] Offer a Google Favorite button and claim your Search profile.
- [ ] Find gaps with Search Console's AI query groups
      ([[google-ai-search-visibility-measurement]]).

## Technical crawlability (retrieval-eligibility prerequisite)

Per [[how-google-search-works]], none of the tactics above matter if a
page is never crawled, indexed, or served in the first place — this is
the layer beneath E-E-A-T:

- [ ] Is the page accessible to Googlebot — not accidentally blocked by
      `robots.txt`, and not requiring a login to view?
- [ ] Per [[malte-landwehr-llmo-geo-aio-guide]]: is `robots.txt`
      accidentally blocking LLM-specific crawlers too (GPTBot, CCBot,
      Google-Extended, Anthropic-ai, omgilibot)? A generic "block all
      bots except Googlebot" rule silently kills GEO eligibility for
      every generative engine at once — see [[robots-txt-strategy]]'s
      per-bot user-agent table. (`Anthropic-ai` and `omgilibot` are older
      names; check current tokens such as `ClaudeBot`,
      `Claude-SearchBot`, `Claude-User` and `webzio` in
      [[ai-crawlers-and-user-agents]].)
- [ ] If content is rendered via JavaScript, does it still appear when
      rendered with a headless/recent Chrome (i.e., does Google actually
      see it after rendering, not just in the raw HTML)?
- [ ] Is the page linked from somewhere Google can discover (internal
      links, a submitted sitemap), not an orphan page?
- [ ] Is there a clear canonical version if similar/duplicate content
      exists elsewhere, so Google doesn't pick the wrong page as
      canonical or split signals across duplicates?
- [ ] If a page is indexed but never appears in results, check whether
      it's a relevance/quality issue (see E-E-A-T checklist below) or a
      `robots` meta rule blocking serving specifically — these are
      different problems with different fixes.

## E-E-A-T signal-building (retrieval-eligibility foundation)

Per [[e-e-a-t-and-page-quality]], these don't move citation-stage
visibility metrics directly, but they're the retrieval-eligibility
foundation everything above depends on — Trust is the most important
factor, and low-E-E-A-T content risks not being surfaced as a candidate
source at all:

- [ ] Does the page or its author have a real, verifiable "About"/bio
      with genuine credentials or experience for the topic?
- [ ] For YMYL topics (health, finance, government/civics/safety), is
      the content expert-sourced and accurate, not just well-written?
- [ ] Is there independent evidence of trustworthiness (reviews, press,
      citations from others) beyond what the site says about itself?
- [ ] Are there conflicts of interest undisclosed (e.g., a manufacturer's
      own "review" of its product)? Disclose them or avoid the format.

**Critical warning — Scaled Content Abuse**: per
[[e-e-a-t-and-page-quality]], Google explicitly rates pages **Lowest
quality** when generative AI (or any automation) is used to produce many
low-effort, low-value pages — "no matter how it's created," and even
under mere suspicion of the pattern. This isn't just "content volume
doesn't help" (per [[ai-visibility-correlation-factors]]) — scaled,
low-effort AI content is an explicit penalty target. If using AI to help
draft content, ensure each page has genuine added value, editing, and
originality; don't publish AI output at scale with little to no human
curation.

**This risk is now common, not hypothetical**: per
[[ahrefs-b2b-seo-statistics-2025]], 87% of marketers already use AI for
content creation, at roughly 4.7x lower cost and 42% higher publishing
volume than non-AI-using marketers — the exact volume/cost dynamic that
makes Scaled Content Abuse easy to fall into unintentionally. Treat AI
drafting as a starting point requiring genuine editorial work per page,
not a volume lever.

## Know-Simple answer structuring

Per [[search-intent-and-needs-met]], "Know Simple" queries (short,
factual, one-right-answer) get pulled into concise direct-answer
treatments. For any page targeting this kind of query:

- [ ] Is there one clear, complete, correctly-stated 1-2 sentence answer
      to the specific factual question, not buried in a longer narrative?
- [ ] Does that answer appear early/prominently rather than only at the
      end of a long article?

## Domain-specific guidance

Tactic effectiveness varies by content domain/query type — pick the
tactic that matches your content's domain rather than defaulting to the
Tier 1 list blindly:

| Tactic | Works best for |
|---|---|
| Authoritative | Debate-style content, History, Science |
| Fluency Optimization | Business, Science, Health |
| Cite Sources | Factual/statement content, Law & Government |
| Quotation Addition | People & Society, Explanation, History |
| Statistics Addition | Law & Government, Debate, Opinion |

## Win the comparison, not an absolute score

Source selection is relative to the other candidates
([[ai-source-selection-biases]]). In
[[smirnov-llm-overview-bias-manipulation-2026]], rewriting a snippet
on its own didn't change whether it was picked. Rewriting it against
the competing results did.

1. **Pull the actual competing set.** For each target query, collect
   the pages the engines cite now, plus the review/comparison pages
   ranking for it.
2. **Compare what the model sees first:** title, URL/domain, and the
   opening sentence or snippet. Boilerplate (carousel text, nav,
   "Shop now") loses to a specific, benefit-led summary. Make the first
   lines say what the page offers *for this query*.
3. **Give "justification attributes" explicitly.** Per
   [[chen-koudas-geo-dominate-ai-search-2025]], answers to "best X"
   prompts are short justified shortlists. Comparison tables, pros and
   cons, and plain claims like "best for small kitchens" or "longest
   warranty in class" are what the model can lift as reasons. The
   authors recommend this but didn't test it. It fits the framing
   results above.
4. **Expect model differences.** The rewrite that worked for small
   GPT-4.1/GPT-5-nano models failed on gpt-5-mini, which weighted the
   URL more. Domain reputation can outweigh on-page edits for some
   engines.
5. **For brand-owned pages on "best X" queries, expect to lose to
   earned sources.** Spend at least as much effort getting onto the
   review/comparison pages that get cited ([[digital-pr-strategy]],
   [[listicles-in-ai-search]]).

## Multilingual: localize earned authority

[[chen-koudas-geo-dominate-ai-search-2025]] ran the same prompts in
English, Chinese, Japanese, German, French and Spanish:

- **GPT** cited almost entirely different, local-language sites per
  language. You need coverage in each market's own authoritative
  outlets.
- **Claude** reused the same mostly English authority domains across
  languages. Strong English earned coverage carries over.
- **Gemini and Perplexity** sat in between. Japanese and French prompts
  localized most, German and Spanish least.
- Translating your own pages doesn't substitute for local earned
  coverage on GPT-like engines.

On schema: the same paper calls Schema.org markup "non-negotiable",
but it doesn't test that. The structural findings above report a
modest +6.5pp citation advantage for JSON-LD. Treat schema as a modest
citation lever. Its stronger case is agentic tasks (price,
availability, specs), where an agent needs machine-readable facts.

## Checklist for a page you want cited by AI answer engines

- [ ] Does every non-trivial claim have a citation to a credible source?
- [ ] Are there direct quotes from authoritative sources, not just
      paraphrase?
- [ ] Are quantitative stats included instead of vague qualitative claims
      where possible?
- [ ] Is the writing fluent and easy to understand, not just
      keyword-dense?
- [ ] Have you avoided keyword stuffing and unnatural repetition?
- [ ] Does the tone/tactic match the content's domain (see table above)?
- [ ] Is the page framed for the query (list / definition / how-to), with
      the opening line answering it directly?
- [ ] Does the opening paragraph carry the key facts, in sentences that
      make sense when extracted alone?
- [ ] Is the page dense rather than padded (coverage falls sharply past
      ~1,000 words)?
- [ ] Was each edit tested against the page's real competitors, not
      assumed to help?
- [ ] Do the title and first sentence beat the competing results'
      titles/snippets for this query, with no boilerplate?
- [ ] Are ownership, contact and a named, credentialed author visible,
      and is the layout free of ad or overlay clutter? (SourceBench
      accountability and layout rubrics, see [[e-e-a-t-and-page-quality]].)

## Related: how an AI engine filters and assembles context

[[ai-search-context-construction]] describes what Baidu's AI Search
checks after retrieval:

- **Answer support:** does the page contribute facts or premises?
- **Trust gates:** source/domain alignment, content time, and claim
  corroboration.
- **Context organization:** extraction, and merging of duplicate
  information across pages.

Actionable version: [[ai-context-readiness-checklist]].

## Related: how AI systems judge relevance

If you're building your own LLM-based eval pipeline to measure GEO/AI
visibility (e.g. "does an LLM judge rate my page as relevant/citable
for query X"), see [[llm-as-judge-behavioral-grounding]]: semantic-only
LLM judges diverge most from real user preference on ambiguous
queries, and grounding the judge in historical engagement data
measurably improves alignment. It's evaluation methodology, not a
content tactic, but relevant background for anyone measuring the
tactics above.

## Supporting sources

Sources that fed this page but aren't cited inline above:

- [[ahrefs-ai-brand-visibility-correlations]]: YouTube and earned-mention tactics, and ChatGPT targeting for smaller brands.
- [[entity-oriented-search-balog-2018]]: entity recognition and disambiguation guidance.
- [[google-how-search-works]]: the technical crawlability checklist.
- [[google-search-quality-evaluator-guidelines-2025-09]]: the E-E-A-T checklist, the scaled-AI-content warning, and Know-Simple structuring.
- [[inlinks-entity-based-seo-guide]]: entity extraction and topic-cluster expansion.
- [[muckrack-generative-pulse-ai-reading-may-2026]]: provider- and channel-specific tactics.
- [[seerinteractive-aio-ctr-impact-2026-update]]: the query-format AIO-risk table and the impressions-vs-clicks check.
- [[sej-ai-user-agents-crawler-list-2026]]: current crawler names; marks older ones as deprecated.
- [[spotify-llm-search-eval-behavioral-grounding-2026]]: background for the LLM-as-judge section above.
- [[sourcebench-ai-answer-source-quality-2026]]: the accountability and layout-clarity items in the citation checklist.
