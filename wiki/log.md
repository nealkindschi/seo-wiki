# Log

Append-only chronological record of wiki activity. Each entry starts with
a consistent prefix so the file stays greppable, e.g.
`grep "^## \[" wiki/log.md | tail -5`.

Format:
```
## [YYYY-MM-DD] ingest | <source title>
## [YYYY-MM-DD] query | "<question>"
## [YYYY-MM-DD] lint | <summary of findings>
## [YYYY-MM-DD] conflict | <topic> — <one-line description>
```

---

## [2026-07-07] ingest | GEO: Generative Engine Optimization (Aggarwal et al., 2023/2024)

First source ingested. Created [[generative-engine-optimization]] (concept)
and [[geo-content-optimization-tactics]] (playbook). No prior wiki content
existed, so no conflicts to reconcile.

## [2026-07-07] ingest | Google's Guide to Optimizing for Generative AI Features on Google Search

Updated [[generative-engine-optimization]] and
[[geo-content-optimization-tactics]] with Google's official AI-optimization
guidance.

## [2026-07-07] conflict | GEO/AEO tactics vs. Google's official guidance — retrieval-stage vs. citation-stage framing

[[generative-engine-optimization]]: reconciled as addressing different
funnel stages (see Conflicting Evidence section on that page); flagged as
not fully resolved whether Google's AI Overviews respond to GEO's
citation-style tactics the same way third-party generative engines do.

## [2026-07-07] ingest | AI Features and Your Website (Google Search Central)

Extended [[generative-engine-optimization]] with a measurement section
(Search Console "Web" reporting) and created new playbook
[[controlling-ai-feature-inclusion]] for opt-out/control mechanisms.
Agrees with and extends [[google-ai-optimization-guide]]; no conflicts.

## [2026-07-07] ingest | Generative Pulse: What Is AI Reading? (Muck Rack, May 2026)

Created new concept [[ai-citation-landscape]] for empirical citation
patterns across ChatGPT/Claude/Gemini. Added a provider-specific tactics
section to [[geo-content-optimization-tactics]] and cross-linked from
[[generative-engine-optimization]]. Landscape/empirical data, complements
rather than conflicts with existing sources.

## [2026-07-07] ingest | Top Brand Visibility Factors in ChatGPT, AI Mode, and AI Overviews (Ahrefs)

Created new concept [[ai-visibility-correlation-factors]] for the
75k-brand correlation study. Added brand-level correlational guidance to
[[geo-content-optimization-tactics]] (YouTube presence, earned mentions,
ChatGPT-targeting for smaller brands).

## [2026-07-07] conflict | Cross-provider domain-level divergence vs. brand-level mention overlap

[[ai-citation-landscape]] and [[ai-visibility-correlation-factors]]:
reconciled as different units of analysis (which source domains get
cited, vs. whether a brand gets mentioned at all) — see Conflicting
Evidence sections on both pages; flagged as unresolved since no source
has directly tested both at once.

## [2026-07-07] ingest | AIO Impact on Google CTR: 2026 Update (Seer Interactive)

Created new concept [[aio-ctr-impact]] for the citation-premium and CTR
economics data. Added query-format AIO-risk table and an
impressions-vs-clicks measurement checklist to
[[geo-content-optimization-tactics]]; cross-linked from
[[generative-engine-optimization]] as the economic rationale for
citation tactics. No conflicts.

## [2026-07-07] ingest | Google Search Quality Rater Guidelines (Sept 2025 edition)

Created two new concepts: [[e-e-a-t-and-page-quality]] (YMYL, E-E-A-T,
Page Quality tiers, and the three AI-era abuse patterns) and
[[search-intent-and-needs-met]] (query intent taxonomy, Needs Met
scale). Added E-E-A-T signal-building and Know-Simple answer-structuring
guidance to [[geo-content-optimization-tactics]], including an explicit
warning against Scaled Content Abuse. Cross-linked from
[[generative-engine-optimization]] (retrieval-eligibility foundation)
and [[ai-visibility-correlation-factors]] (official policy explanation
for the content-volume finding). No conflicts — this source provides
the official policy foundation several prior sources' findings were
implicitly describing.

## [2026-07-07] ingest | Google Search Status Dashboard — History

Backfilled ~34 dated ranking updates/incidents (July 2021–June 2026)
into `wiki/timeline.md`, extending its earliest entry back from
2023-11-16 to 2021-07-26. Created new concept
[[google-algorithm-update-history]] describing the update-type taxonomy
and the pattern of helpful-content/reviews updates merging into core
updates after 2023. This is a live page — re-ingest periodically for new
entries. No conflicts.

## [2026-07-07] ingest | How Google Search Works

Created new concept [[how-google-search-works]] (crawl/index/serve
pipeline) — the technical foundation underneath "retrieval eligibility"
and "technical crawlability," previously referenced but never defined.
Added a technical crawlability checklist to
[[geo-content-optimization-tactics]]. Cross-linked from
[[generative-engine-optimization]] and [[e-e-a-t-and-page-quality]]. No
conflicts.

## [2026-07-07] ingest | Ranking Factors Study 2024 (Semrush)

Created new concept [[traditional-seo-ranking-factors]] (classic
organic-SERP correlation data) and new playbook
[[classic-seo-ranking-factors]] (kept separate from
[[geo-content-optimization-tactics]] given the latter's growing size and
AEO-specific focus). Cross-linked from [[ai-visibility-correlation-factors]]
(direct classic-vs-AI comparison table) and [[e-e-a-t-and-page-quality]]
(independent empirical confirmation via reviews/star-rating correlation).
No conflicts — reinforces existing findings from an independent,
larger-scale, classic-SERP-focused dataset.

## [2026-07-07] ingest | Make links crawlable (Google Search Central)

Created new source [[google-links-crawlable]] and new playbook
[[link-and-anchor-text-best-practices]] (crawlable `<a href>` markup
requirements, anchor text writing rules, internal/external linking
guidance, `rel` attribute usage). Cross-linked from
[[how-google-search-works]] (links feed the crawling stage's URL
discovery) and [[classic-seo-ranking-factors]] (backlink-building
tactic now points to the link-mechanics playbook). No conflicts —
net-new technical guidance with no prior wiki coverage of link markup
or anchor text.

## [2026-07-07] ingest | Internal Links for SEO: An Actionable Guide (Ahrefs)

Created new source [[ahrefs-internal-links-for-seo]]. Substantially
expanded [[link-and-anchor-text-best-practices]]'s internal-linking
section: pyramid site structure/3-click rule, siloing + topic clusters,
reasonable-surfer link placement, power-page/content-refresh linking,
pagination markup, dofollow/crawler accessibility, and a broken-link/
orphan-page audit workflow.

## [2026-07-07] conflict | ideal number of internal links per page

[[ahrefs-internal-links-for-seo]] recommends 3-5 contextual links per
article as an "optimal" density (PageRank-dilution argument); Google's
own [[google-links-crawlable]] explicitly declines to give a number
("no magical ideal number of links... if you think it's too much, then
it probably is"). Logged as unresolved Conflicting Evidence on
[[link-and-anchor-text-best-practices]] — current best guess: treat
3-5 as a starting heuristic for typical posts, not a hard rule, since
Google is the primary ranking-authoritative source and deliberately
avoids a numeric target.

## [2026-07-07] conflict | ideal number of internal links per page — resolved

User directive: trust Google over Ahrefs on this — no numeric cap on
internal links per page. Updated [[link-and-anchor-text-best-practices]]'s
Conflicting Evidence entry and §4 "Link count" bullet to drop the "3-5"
heuristic and defer entirely to Google's "if you think it's too much,
then it probably is" guidance. Ahrefs' claim remains recorded in the
Conflicting Evidence section for reference, marked superseded rather
than deleted.

## [2026-07-07] ingest | Internal linking for SEO: why and how (Yoast)

Created new source [[yoast-internal-linking-for-seo]]. Added
cornerstone-content two-way linking, taxonomy/tag-page linking hubs, and
related/popular-posts modules to [[link-and-anchor-text-best-practices]]
§4. Cross-linked to [[generative-engine-optimization]] for the source's
GEO/AI-context framing. Noted (not applied) a minor tension: this
source recommends exact-match anchor text "when possible," which leans
more keyword-forward than Google's "avoid keyword stuffing" guidance
already in the playbook — per the user's standing preference to trust
Google over third-party SEO blogs on divergence, kept the playbook's
existing natural/varied anchor-text guidance unchanged. No numeric
link-count claim from this source — consistent with the wiki's current
Google-aligned no-cap position.

## [2026-07-07] ingest | What Claude Code Actually Chooses (Amplifying, Feb 2026)

New topic area: optimizing for coding-agent tool recommendations, not
just chat/search content citation. Created new concept
[[ai-coding-agent-tool-selection]] and new playbook
[[optimizing-for-coding-agent-recommendations]] from
[[amplifying-claude-code-picks-2026]] (2,430-prompt study of Claude
Code's tool picks across 20 categories/4 repos/3 models). Cross-linked
as a sibling domain from [[generative-engine-optimization]] — same
"visibility inside an AI-generated answer" mechanic, different engine
type (coding agent vs. chat/search) and audience (tool vendors vs.
content publishers). No conflicts — first source on this topic.

## [2026-07-07] ingest | Codex vs Claude Code: AI Agent Tool Selection Study (Amplifying, Mar 2026)

Created new source [[amplifying-codex-vs-claude-code-picks-2026]].
Extended [[ai-coding-agent-tool-selection]] with cross-agent findings:
7/12 category agreement (mostly Custom/DIY), parent-company acquisition
bias (Codex/Statsig, Claude/Bun), Cloudflare-vs-Vercel platform
lock-in, and "conversion differs more than awareness." Extended
[[optimizing-for-coding-agent-recommendations]] with a new tactic
(§7): measure and optimize per-agent, since top picks diverge sharply
between Codex and Claude Code outside standardized categories. No
conflicts — complementary follow-up to
[[amplifying-claude-code-picks-2026]], reinforcing its build-over-buy
finding on a second agent and adding acquisition/platform-affinity
data.

## [2026-07-07] ingest | The Consensus Gap (Search Engine Journal, Kevin Indig)

Created new source [[sej-the-consensus-gap]] (3.7M-URL-citation study,
ChatGPT/Perplexity/Google AI Overviews). Added the presence/
portability/concentration measurement framework, the ~2.35-2.45%
universal-overlap finding, and content-type portability ranking to
[[ai-citation-landscape]]. Added a cross-reference note to
[[ai-visibility-correlation-factors]]'s Conflicting Evidence section —
this source independently corroborates the citation-fragmentation
side of that unresolved reconciliation (different engine set,
different methodology, same conclusion) but doesn't resolve the
brand-vs-URL tension since it also measures URL-level, not
brand-level, overlap. Added measurement/prioritization tactics to
[[geo-content-optimization-tactics]]. No new conflicts — strengthens
an existing wiki finding.

## [2026-07-07] ingest | Why AI Engines Cite Different Sources but Recommend the Same Brands (BrightEdge)

Created new source
[[brightedge-ai-search-same-brands-different-sources]] (5-engine
citation study: ChatGPT, Perplexity, Gemini, Google AI Mode, Google AI
Overviews). Added engine sourcing-personality profiles, the
Google-surfaces-aren't-monolithic finding, sentiment data, and the
three-layer source framework to [[ai-citation-landscape]]. Added the
three-layer strategy, category-relative-authority guidance, and
buyer-reliance engine-weighting to [[geo-content-optimization-tactics]].

## [2026-07-07] conflict | citation-source fragmentation vs. brand-mention convergence — resolved

This source directly tests both sides of the previously-unresolved
conflict (flagged 2026-07-07, earlier today) on the same 5-engine
dataset: pairwise source overlap (16-59%) is measurably wider/more
inconsistent than pairwise brand overlap (36-55%) across every engine
pair studied. Updated the Conflicting Evidence sections on
[[ai-citation-landscape]] and [[ai-visibility-correlation-factors]]
from "unresolved, plausible inference" to "resolved, directly tested" —
old claims kept and marked superseded-with-reasoning, not deleted, per
the wiki's conflict-handling convention. One residual methodology
caveat noted (not a contradiction): BrightEdge's aggregate top-100-list
overlap numbers read higher than [[sej-the-consensus-gap]]'s per-prompt
exact-URL overlap, which is a granularity difference between the two
measurement approaches.

## [2026-07-07] ingest | Why Most Original Data Never Gets Cited (Growth Memo)

Created new source
[[growth-memo-why-most-original-data-never-gets-cited]] (analysis of
Gauge's 301-page/1,075-citation dataset). Added a new "Publish
citation-ready primary research/benchmarks" section to
[[geo-content-optimization-tactics]], extending Tier 1's existing
Statistics-Addition/Cite-Sources tactics with the structural finding
that primary research only earns outsized citation density (3.3x) when
packaged as a named-item benchmark comparison, not raw data — plus a
7-characteristic checklist and URL-stability warning (64/365 cited
URLs in the dataset were dead/redirected). No conflicts — first source
on benchmark/primary-research content structure specifically.

## [2026-07-07] ingest | Technical SEO Checklist for Search Engines and AI Search (Semrush)

Created new source [[semrush-technical-seo-checklist]] and new playbook
[[technical-seo-audit-checklist]] (crawling/indexing, UX/Core Web
Vitals, navigation, code/config, and AI grounding/agent readiness
including new ecommerce/agentic-commerce checkout guidance). Navigation
section cross-links to [[link-and-anchor-text-best-practices]] rather
than duplicating it (site-structure/breadcrumbs/orphan-page content
already covered there). Cross-linked from [[how-google-search-works]]
and [[controlling-ai-feature-inclusion]] (opposite goal: ensuring AI
crawlers aren't accidentally blocked, vs. deliberately excluding them).
No conflicts.

## [2026-07-07] ingest | How to Optimize for the Agentic Web (Semrush)

Created new source [[semrush-optimize-for-agentic-web]], new concept
[[agentic-web-optimization]] (the agentic-web definition, five-layer
optimization stack, four emerging protocol standards — MCP/WebMCP/ACP/
UCP), and new playbook [[optimizing-for-the-agentic-web]] (actionable
layers 2-5, cross-linked to [[technical-seo-audit-checklist]] for
layer 1, plus a visibility+action measurement framework). This is a
third sibling domain alongside [[generative-engine-optimization]]
(citation-focused) and [[ai-coding-agent-tool-selection]]
(coding-agent tool picks) — cross-linked from both. Added the "AI
visitor worth 4.4x more in conversion value" stat to [[aio-ctr-impact]]
as a related-but-distinct data point (session conversion value, not
citation-premium CTR). No conflicts — all layers either net-new or
consistent with/complementary to existing wiki content.

## [2026-07-07] ingest | Topics Matter for Third-Party Authority Signals (Growth Memo)
Ingested Kevin Indig/Amanda Johnson's Growth Memo piece on topic-specific
AI source trust. Extended [[ai-citation-landscape]] (topic-level source
trust variance: 33.5% vs. 7% competitor-domain citation share by topic),
[[ai-visibility-correlation-factors]] (Authority Score's 0.65 Pearson
correlation, flagged with a metric-comparability caveat vs. this page's
existing Domain Rating figures), and [[geo-content-optimization-tactics]]
(new "Third-party authority building" section: tiered authority
accumulation, named-author-over-brand-account bylines, and a 6-item
action checklist). No conflicts — all additions extend existing claims.

## [2026-07-07] ingest | Why proprietary data is your most defensible AI citation asset (Growth Memo)
Ingested Kevin Indig/Amanda Johnson's companion piece (2026-06-29, published
~1 week before [[growth-memo-why-most-original-data-never-gets-cited]], on
a different dataset — On-Page.ai information-gain research). Extended
[[geo-content-optimization-tactics]]'s "Publish citation-ready primary
research/benchmarks" section with a quantified placement stat (44.2% of
citations from a page's first 30%), an "ownership doesn't guarantee
citation" note, and information-gain-by-figure-count correlation data
(62.1 vs. 40.2). Cross-linked as a companion source with
[[growth-memo-why-most-original-data-never-gets-cited]] — independent
datasets converging on the same core claim, no conflicts.

## [2026-07-07] ingest | Semrush AI Overviews Study (2025 full-year data)
Ingested Semrush's 10M+-keyword AI Overview study. Extended
[[aio-ctr-impact]] with a full-2025 AIO prevalence trajectory
(6.49%→24.61% peak→15.69%), intent-based expansion, a zero-click-rate
decrease (33.75%→31.53%), industry saturation data, AIO-keyword
characteristics, and SERP feature co-occurrence shifts. Flagged two soft
tensions (not contradictions) against the existing Seer-based intent
prevalence figures and CTR data — different studies/snapshots/metrics,
noted inline rather than resolved as a formal conflict.

## [2026-07-07] ingest | Influence Happens Everywhere (SparkToro, Rand Fishkin)
Ingested SparkToro's clickstream study of the top 5,000 most-visited
sites. Created new concept page [[ai-traffic-scale-vs-hype]]: search+social
≈ half of all visits, Google ~73% of search and bigger than the next 13
sites combined, AI tools ~1/1,000th their press coverage in actual
traffic, influence-precedes-search, attribution bias toward search, and
the case that Google-embedded AI (not standalone AI tools) is the bigger
competitive stake. Cross-linked from [[generative-engine-optimization]]
and [[aio-ctr-impact]] as a scale caveat. No conflicts — this measures a
dimension (overall channel scale) not previously covered in the wiki.

## [2026-07-07] ingest | The Fan-Out Effect: What Happens Between a Query and a Citation (AirOps)
Ingested AirOps/Kevin Indig's large-scale ChatGPT retrieval study
(16,851 queries, 353,799 pages). Added a new "Retrieval rank as the
primary citation gatekeeper" section to [[ai-citation-landscape]]
(58.4% citation at retrieval rank 1 vs. 14.2% at rank 10; bimodal
citation distribution; memory citations). Extended
[[geo-content-optimization-tactics]] with focus-over-comprehensiveness
guidance, structural findings (word count/headings/schema/readability),
and freshness-by-vertical data.

## [2026-07-07] conflict | AI-mention authority correlation — brand-level vs. page-level
AirOps' page-level ChatGPT study found no positive (slightly inverse)
correlation between domain authority/backlinks and citation, contradicting
the brand-level authority correlations in
[[ai-visibility-correlation-factors]] (Ahrefs Domain Rating, 0.266-0.326)
and [[growth-memo-topics-matter-for-third-party-authority]] (Authority
Score, 0.65 Pearson). Added an unresolved Conflicting Evidence section
to [[ai-visibility-correlation-factors]] — current best guess is a
brand-level-vs-page-level unit-of-analysis difference (parallel to the
existing source-vs-brand-overlap resolution on that page), plus a
possible engine-mix artifact (AirOps studies ChatGPT only), but flagged
as genuinely unresolved since no single source tests both at once.

## [2026-07-07] ingest | How to Win the Race for Gen AI Search (Similarweb)
Ingested Similarweb's 38-page tactical GEO playbook (PDF). Extended
[[geo-content-optimization-tactics]] with a five-component intent
framework (task/format/entity/depth/constraint), an AI-reuse formatting
checklist (TL;DR, atomic paragraphs, templates, schema, explicit
entities), an off-page-authority prioritization score (influence ×
prompt frequency), and a net-new "Sentiment monitoring and correction"
section (per-topic sentiment tracking, on-page/off-page correction
levers). Added new playbook [[genai-search-90-day-sprint]] (12-week,
4-phase execution plan). No conflicts — reinforces
[[airops-fan-out-effect-2026]]'s retrieval-rank finding qualitatively
and extends existing tactics with more granular guidance.

## [2026-07-07] ingest | How to Be the Brand AI Recommends (Similarweb)
Ingested Similarweb's companion playbook (Darrell Mordecai, PDF, 18
pages) to [[similarweb-how-to-win-the-race-for-gen-ai-search-2026]].
Added a new "Citations vs. brand mentions" section to
[[ai-citation-landscape]] (mention vs. citation distinction,
training-data-vs-live-retrieval framing, recommendation-vs-citation
signal lists) — reframes [[airops-fan-out-effect-2026]]'s "memory
citations" finding as a training-data-sourced mention. Added Aleyda
Solis's 70-80%-of-prompts sustained-topical-authority measurement target
to [[geo-content-optimization-tactics]]. Noted independent corroboration
of the existing 44.2%-of-citations-from-first-30%-of-page stat (two
sources now agree). Added an AI-visit-vs-referral-growth cross-reference
to [[aio-ctr-impact]]. No conflicts.

## [2026-07-07] ingest | The Downstream Impact of AI Visibility (Similarweb)
Ingested Similarweb's US-desktop-panel study tracing ChatGPT
recommendations to downstream site visits (Finance/Travel/Beauty
verticals, named brand pairs, July-Dec 2025). Added a new "AI
recommendation → downstream visit impact" section to [[aio-ctr-impact]]:
2.5x visit-rate multiplier for AI-recommended brands, ~2x engagement
(pages/time), and a significant attribution caveat — 55.9% of
AI-influenced traffic arrives via search and gets invisibly absorbed
into branded-search analytics rather than counted as AI referral,
suggesting AI's true traffic influence is undercounted by referral-based
measurements like [[ai-traffic-scale-vs-hype]]'s SparkToro data (not a
conflict — an attribution caveat on how to read that data). Cross-linked
from [[ai-citation-landscape]]'s citations-vs-mentions section as direct
measured backing for the "mentions build presence" claim. No conflicts.

## [2026-07-07] ingest | AI Overviews are expanding across commercial intent search (Semrush)
Ingested Semrush's 600K+-keyword follow-up study (same research team as
[[semrush-ai-overviews-study-2025]], later window Nov 2025-Apr 2026).
Added a "Commercial vs. transactional AIO divergence and CPC clustering"
section to [[aio-ctr-impact]]: commercial-intent AIOs grew 71% while
transactional-intent AIOs declined 5% (flagged as a genuine trend shift
continuing the earlier study's peak-then-settle pattern, not a
contradiction), AIOs clustering on highest-CPC keywords, and Google
Ads+AIO coexistence roughly doubling year-over-year. No conflicts.

## [2026-07-08] ingest | Why Server Logs Are Crucial for AI Search Strategy (Peec AI)

Created new source [[peec-ai-server-logs-ai-search-2026]]. Added an
"AI bot types (training vs. indexing vs. retrieval)" subsection to
[[how-google-search-works]]'s Crawling stage, and a server-log
crawl-vs-citation gap-analysis method (§5) to
[[technical-seo-audit-checklist]]. No conflicts — net-new taxonomy and
diagnostic method filling a gap in the existing AI-crawler-access
guidance, which previously only covered the binary
allowed/blocked-in-robots.txt check.

## [2026-07-08] ingest | The Listicle Rank Effect (Peec AI)

Created new source [[peec-ai-listicle-rank-effect-2026]] (~200,000 AI
responses, 5.7M+ data points, 8 engines, Sept 2025-Mar 2026). Added a
"Listicle rank effect" section to [[ai-citation-landscape]], sharpening
[[airops-fan-out-effect-2026]]'s retrieval-rank-as-gatekeeper finding
with a third-party-listicle-specific rank mechanism and market-maturity
breakdown. Added a "Target listicle rank, not just listicle inclusion"
tactic to [[geo-content-optimization-tactics]], extending the existing
third-party authority-building guidance. No conflicts — reinforces and
sharpens the "concentration beats spread" and retrieval-rank findings
already in the wiki.

## [2026-07-08] ingest | Patterns We See in ChatGPT Query Fanouts (Peec AI)

Created new source [[peec-ai-chatgpt-query-fanouts-2026]] (5M query
fanouts, ChatGPT/Perplexity/Grok, April 2026). Added a "Query fanout
mechanics" section to [[ai-citation-landscape]], explaining the
engine-side hidden-subquery injection behavior previously only named
in passing (Google's "query fan-out" term in
[[generative-engine-optimization]]) — explicitly distinguished from
[[airops-fan-out-effect-2026]]'s different fan-out finding (content
subtopic coverage vs. this source's engine-side subquery injection).
Added a "Target common query-fanout injection angles" tactic to
[[geo-content-optimization-tactics]]. No conflicts — clarifies and
extends existing terminology rather than contradicting it.

## [2026-07-08] ingest | Self-Promotional Listicles Analysis (Peec AI)

Created new source [[peec-ai-self-promotional-listicles-2026]] (13,000
listicles, 232,000 citations, 12 weeks Dec 2025-Feb 2026, software
sector, 6 platforms). Added a "Self-promotional listicles still get
cited" section to [[ai-citation-landscape]] (~11% of citations
self-promotional, sharp platform divergence, no algorithmic correction
observed) and a caution note to the listicle-targeting tactic in
[[geo-content-optimization-tactics]]. Not logged as a formal
Conflicting Evidence entry against [[e-e-a-t-and-page-quality]]'s
undisclosed-conflict-of-interest guidance — the two make different
kinds of claims (stated best practice vs. empirical filtering-gap
evidence), noted inline in both pages instead. No factual conflicts.

## [2026-07-08] ingest | Why ChatGPT Cites One Page Over Another (Ahrefs)

Created new source [[ahrefs-why-chatgpt-cites-pages-2026]] (1.4M
ChatGPT prompts, Feb 2025, cosine-similarity semantic analysis
segmented by reference type). Added a "Citation rate by source type
and semantic relevance (ChatGPT)" section to [[ai-citation-landscape]]
(search-index dominance, Reddit's retrieved-but-uncited pattern,
semantic-relevance scores, URL-slug data) and matching tactics to
[[geo-content-optimization-tactics]].

## [2026-07-08] conflict | optimal content age for AI citation

[[ahrefs-why-chatgpt-cites-pages-2026]] finds older/established pages
(median ~500 days) cited more than fresh ones within search-result
retrieval sets, contradicting [[airops-fan-out-effect-2026]]'s 30-89
day optimal-freshness finding. Logged as unresolved Conflicting
Evidence on [[ai-citation-landscape]] and flagged inline in
[[geo-content-optimization-tactics]]'s "Freshness by vertical"
section — current best guess is a reference-type/segmentation
difference (Ahrefs's own news-vertical data does show a freshness
preference, partially consistent with AirOps), but not directly
tested by either source.

## [2026-07-08] ingest | We Studied Over 1 Million Domains to Find the Most Common Technical SEO Issues (Ahrefs)

Created new source [[ahrefs-site-audit-study-2023]] (1,002,165
domains, Ahrefs Site Audit tool, 2023). Added prevalence data and
priority calibration to [[technical-seo-audit-checklist]] §1
(redirect/HTTPS chain-vs-presence distinction) and §4 (title tags
worth fixing, meta descriptions not a ranking factor, alt text as
accessibility-first, multiple/missing H1 low-severity, Open Graph as
social-only). No conflicts — independent large-scale prevalence data
reinforcing and calibrating the existing Semrush-based checklist;
downgrades a few commonly-over-prioritized issues (multiple H1s,
incomplete Open Graph) to explicitly low-priority rather than
contradicting anything already in the wiki.

## [2026-07-08] ingest | Anchor Text: A Data-Driven Guide (Ahrefs)

Created new source [[ahrefs-anchor-text-2020]] (384,614-page + 16,000-
page correlation studies). Added a "Backlink anchor text: don't
manipulate it" section to [[link-and-anchor-text-best-practices]],
extending the existing internal-linking-focused anchor text guidance
with the external/backlink-specific angle: weak-to-negligible
correlation for every anchor type, the don't-manipulate-your-ratio
conclusion, the guest-blogging exception, and Penguin-update history.
Added a matching "don't bother" entry to [[classic-seo-ranking-factors]].
No conflicts — new scope (backlink anchor text vs. the wiki's existing
internal-linking anchor text coverage), directionally consistent with
existing "vary anchor text, avoid keyword stuffing" guidance.

## [2026-07-08] ingest | 43 B2B SEO Statistics for 2025 (Ahrefs)

Created new source [[ahrefs-b2b-seo-statistics-2025]] (a compilation
of 43 third-party B2B SEO/marketing statistics). Selectively applied
the most novel/actionable subset: added an independent 345x traffic-
ratio corroboration to [[ai-traffic-scale-vs-hype]]; added AI Overview
citation-composition data (76% from top-10 organic, 28.9% from top-50
brands) and a citation-without-organic-visibility nuance (28% of
ChatGPT's top-cited pages have zero organic visibility) to
[[ai-citation-landscape]]; added an AI-content-adoption-scale note
(87% of marketers, 42% higher output) to
[[geo-content-optimization-tactics]], cross-linked to the existing
Scaled Content Abuse warning. B2B buyer-journey and general
content-marketing-budget stats archived in the source/raw pages but
not written into playbooks — not directly SEO/AEO-actionable. No
conflicts.

## [2026-07-08] ingest | Why Calling Yourself The Best Could Be Helping Your Competitors Win In AI Search (SEJ, Lily Ray)

Created new source [[sej-why-calling-yourself-the-best-2026]] (323
tracked citation instances, 100 B2B queries). Added a
"Citation-without-recommendation in self-promotional listicles"
section to [[ai-citation-landscape]] (69% failure rate, authority-based
exemptions, reported Google countermeasures) and strengthened the
existing self-promotional-listicle caution in
[[geo-content-optimization-tactics]]. Reconciled inline (not logged as
a formal conflict) against [[peec-ai-self-promotional-listicles-2026]]'s
"no algorithmic correction" finding over the overlapping Dec 2025-Feb
2026 window — the two measure different mechanisms (raw citation rate
vs. citation-to-recommendation conversion and organic-visibility-level
countermeasures), so both can be simultaneously true.

## [2026-07-11] ingest | Google Sitemaps Overview

Created new source [[google-sitemaps-overview]] providing sitemap-specific
deep-dive complementing [[google-search-fundamentals-get-started]]. Key
contributions: metadata types (video, image, news, language) enabling
specialized search features; when sitemaps are needed (500+ pages, new
sites, media-rich content); CMS auto-generation overview; Search Console
monitoring (Sitemaps report, indexation status tracking); critical
limitation that sitemap inclusion doesn't guarantee indexing (sitemaps are
discovery aids, not indexing guarantees). Extended [[technical-seo-audit-checklist]]
§1 with expanded sitemap submission guidance and GSC Sitemaps report
monitoring checklist. No conflicts — supplementary reference providing
sitemap-focused implementation details.

## [2026-07-11] ingest | Inlinks: Entity-Based SEO Guide

Created new source [[inlinks-entity-based-seo-guide]] and new playbook
[[entity-based-seo-implementation]]. This source provides tactical/practical
counterpart to the theoretical foundation in [[entity-oriented-search-fundamentals]].
Key contributions: Google's four-step NLP pipeline (preprocessing → feature extraction
→ model building → inference), three-step implementation framework (entity extraction,
topic cluster expansion, entity-based internal linking), schema markup guidance ("about"
field with sameAs links), measurable impact (440% impressions, 52% CTR in case study),
and critical insight that entity optimization for traditional search simultaneously
optimizes for AI search (both rely on entity recognition). Extended
[[geo-content-optimization-tactics]] with entity extraction and topic clustering as
Tier 1 tactic; extended [[technical-seo-audit-checklist]] §4 with entity schema markup.
No conflicts — directly operationalizes [[entity-oriented-search-fundamentals]] with
actionable three-step framework and measurable results.

## [2026-07-11] ingest | Entity-Oriented Search (Balog, 2018) — Selective academic ingest

Created new source [[entity-oriented-search-balog-2018]] and concept
[[entity-oriented-search-fundamentals]] covering foundational IR theory on
how modern search systems (Google Knowledge Graph, AI systems like ChatGPT)
organize information around *entities* rather than keywords/documents.
Selectively ingested Chapters 1 (Introduction), 5 (Entity Linking), 8
(Leveraging Entities in Document Retrieval); excluded Chapters 3-4, 6-7
(theoretical algorithms outside SEO scope). Key contributions: entity
definition/properties, knowledge base hierarchy (catalog→repository→KB),
entity linking pipeline (mention detection→candidate selection→disambiguation),
entity-based query expansion. Cross-linked from [[generative-engine-optimization]]
(AI systems rely on entity linking to ground responses) and [[how-google-search-works]]
(entity linking is parallel retrieval process to term-based ranking). No
conflicts — foundational theory that complements existing wiki coverage of
AI search mechanisms.

## [2026-07-08] lint | Full-wiki lint pass: 2 missing cross-refs fixed, listicle content split out, timeline re-sorted, bot names updated

Clean: no broken wikilinks, no orphan pages, all source `origin:`
paths resolve, log format consistent. Fixed with user approval:
(1) added [[ahrefs-b2b-seo-statistics-2025]]'s 25.7% AI-freshness-
preference stat and [[muckrack-generative-pulse-ai-reading-may-2026]]'s
recency finding to the unresolved content-age Conflicting Evidence on
[[ai-citation-landscape]]; (2) registered
[[sej-why-calling-yourself-the-best-2026]]'s authority-moderation
finding on [[ai-visibility-correlation-factors]]'s unresolved
authority-correlation conflict (narrows, doesn't resolve); (3) created
[[listicles-in-ai-search]] consolidating the three listicle sections
previously on [[ai-citation-landscape]] (rank effect, self-promo
citation rates, citation-vs-recommendation decoupling) — that page now
points there; (4) one-time chronological re-sort of `wiki/timeline.md`
(68 entries, content unchanged — ingestion order had drifted from
event order; future entries still appended); (5) updated stale
"Claude-Web" bot name in [[technical-seo-audit-checklist]] §5 to
current OpenAI/Anthropic crawler names mapped onto the
training/indexing/retrieval taxonomy, with a note that bot names
should be verified against vendor docs at audit time.

## [2026-07-11] ingest | Google Search Fundamentals: Get Started

Created new source [[google-search-fundamentals-get-started]] (official
Google documentation on technical SEO fundamentals). Extended
[[technical-seo-audit-checklist]] with additional guidance on robots.txt
strategy (crawl control, not indexing control), sitemaps, canonicalization,
mobile-first indexing as the default pattern, schema markup/rich results,
and updated date from 2026-07-08 to 2026-07-11. This is foundational
official guidance reinforcing and extending existing wiki coverage;
no conflicts — all additions cross-link to existing pages and raise
priority on mobile and schema markup guidance in audits.

## [2026-07-11] ingest | Ahrefs: The Beginner's Guide to Technical SEO

Created new source [[ahrefs-beginner-guide-technical-seo]] with practical
prioritization framework and AI-specific risks. Extended
[[technical-seo-audit-checklist]] with: (1) a priority-tier framework
header (high-impact vs. medium-priority projects per Ahrefs finding that
content/links outperform technical work for most sites), (2) new
"AI search-specific technical risks" subsection in §5 covering JS rendering
invisibility to LLMs, third-party blocking (Cloudflare), hallucinated URLs,
code fingerprints, and AI content detection. Extended
[[link-and-anchor-text-best-practices]] with a new "Link recovery and
discovery: High-impact quick wins" section covering the 301-redirect link
recovery tactic (single redirects restore hundreds of cross-domain links)
and the contextual-internal-link-to-existing-rankings discovery pattern.
No conflicts — reinforces and operationalizes the existing link-building
and technical-audit guidance with a prioritization lens and new AI risks.

## [2026-07-11] ingest | OnCrawl: XML Sitemap Optimization

Created new source [[oncrawl-xml-sitemap-optimization]] and new playbook
[[xml-sitemap-optimization-checklist]]. This source provides tactical
operational guidance on sitemap content optimization complementing the
strategic foundation in [[google-sitemaps-overview]]. Key contributions:
the 20% discovery-from-sitemaps stat (vs. 80% from links), money-pages-only
strategy, exclusion rules (non-200 responses, noindexed pages, canonicalized
URLs), protocol compliance, section organization for GSC monitoring, and
crawl budget efficiency principles. No conflicts — the OnCrawl tactics
operationalize Google's "sitemaps are discovery aids" principle with
concrete optimization rules; all findings consistent with [[how-google-search-works]]'s
crawl budget mechanics.

## [2026-07-11] ingest | Google: Robots.txt Introduction

Created new source [[google-robots-txt-intro]], new concept
[[robots-txt-strategy]], and new playbook [[robots-txt-audit-checklist]].
Key contributions: the critical misconception-correction that robots.txt
does NOT prevent indexing (blocked URLs can still rank if externally linked);
robots.txt manages *crawler traffic*, not *indexing control* (use `noindex`
meta tag for that); proper use cases (admin blocking, parameter cleanup,
media filtering); syntax/crawl optimization rules; GSC testing. The concept
page covers what robots.txt is/isn't; the playbook is an operational audit
checklist. No conflicts — all findings align with
[[google-search-fundamentals-get-started]] and [[how-google-search-works]]'s
crawl-stage mechanics. This source fills a critical educational gap:
most SEO practitioners misuse robots.txt for indexing control, a mistake
this source corrects via official Google guidance.

## [2026-07-11] ingest | Ahrefs: Robots.txt Implementation Guide

Created new source [[ahrefs-robots-txt-guide]]. Extended [[robots-txt-strategy]]
with file structure (500KB max, root-only), user-agent breakdown (Googlebot,
Bingbot, Slurp, etc.), and directive types (Disallow/Allow/Sitemap with examples).
Extended [[robots-txt-audit-checklist]] with critical syntax rules: trailing-slash
gotchas (`Disallow: /de` vs. `/de/`), pattern matching (`*`, `$`), subdomain strategy
(separate robots.txt per subdomain), GSC auditing via Coverage and URL Inspection
tools, and dangerous-mistake warnings ("one character = SEO damage"). Key finding:
overly broad directives like `Disallow: /de` unintentionally block `/designer-dresses/`
and `/delivery-info.html` — a real SEO hazard. No conflicts — Ahrefs' tactical
implementation details operationalize Google's strategic framework with concrete
syntax examples and error scenarios.

## [2026-07-11] ingest | Samuel Schmitt, "Topic Clusters Case Study: Key Insights"
Added [[samuelschmitt-topic-cluster-case-study]]. Case study evidence for the
existing pillar/topic-cluster guidance in [[link-and-anchor-text-best-practices]]:
splitting a 3,500-word tutorial into a 5-page pillar+subpage cluster produced
1000% weekly-pageview growth (16,000 pageviews over 5 months), diagnosed via a
Google Search Console keyword-to-section mapping that showed rankings degrading
deeper into the original article. Added a "when to split into a topic cluster"
subsection with the diagnostic method and 7-step build workflow. No conflicts —
extends existing topic-cluster/pillar-page guidance with a concrete before/after
case study and a diagnostic trigger it previously lacked.

## [2026-07-11] ingest | Lidia Infante/Rise at Seven, "The Beginner's Guide to Keyword Mapping"
Added [[riseatseven-keyword-mapping-guide]] and new playbook
[[keyword-mapping-and-cannibalization]] — no prior page covered
keyword-to-page mapping as a discrete process. Captures the 5-step build
process (GA priority pages → seed keyword → ~10 variations via
Ahrefs/Semrush clustering → maintained/tagged map → optimization
roadmap) and the three-failure-mode diagnostic tree (missing content,
non-ranking content, keyword cannibalization). Cross-linked to
[[link-and-anchor-text-best-practices]] (internal-linking diagnostics)
and [[entity-based-seo-implementation]] (the entity-level version of
cannibalization). No conflicts.

## [2026-07-11] ingest | Rachel Handley/Semrush, "Keyword Mapping for SEO"
Added [[semrush-keyword-mapping]]. Agrees with and extends
[[riseatseven-keyword-mapping-guide]]/[[keyword-mapping-and-cannibalization]]:
same core practice, but starts from topic areas + pillar/subpage clustering
(Keyword Strategy Builder) rather than existing GA traffic, and adds
on-page keyword-placement and keyword-map-aware anchor-text tactics.
Updated [[keyword-mapping-and-cannibalization]] with the topic/pillar-first
build variant and the on-page/internal-linking tactics section. No conflicts.

## [2026-07-11] ingest | Google, "Google Images and Google Search"
Added [[google-images-seo]] and new playbook [[image-seo-checklist]] —
no prior page covered image-search-specific SEO. Key points: images
must be real `<img>` elements (CSS backgrounds are never indexed), image
sitemaps for CDN-hosted/otherwise-undiscovered images, alt text as "the
most important attribute," and preferred-image declaration via
`primaryImageOfPage`/`og:image`. The alt-text guidance directly extends
[[ahrefs-site-audit-study-2023]]'s finding that missing alt attributes
are the most common technical SEO issue (80.4% of sites) — pairs the
prevalence data with positive guidance. Cross-linked to
[[xml-sitemap-optimization-checklist]] and [[technical-seo-audit-checklist]].
No conflicts.

## [2026-07-11] ingest | Joshua Hardwick/Ahrefs, "Image SEO: 12 Actionable Tips"
Added [[ahrefs-image-seo]]. Agrees with and substantially extends
[[google-images-seo]]/[[image-seo-checklist]] with tactical/performance
depth: file-type selection rules, compression-tool benchmarks
(ImageOptim/ShortPixel/TinyPNG), an alt-text authoring formula ("This is
a(n) ___ of ___"), image-sitemap XML tags, SVG minification/GZIP, lazy
loading, browser caching, CDN usage (with a CNAME warning to avoid
losing SEO value to the CDN's own domain), and a bonus link-equity
recovery tactic (reclaiming backlinks that point directly at image
files). Updated [[image-seo-checklist]] with all of the above. No
conflicts.

## [2026-07-11] ingest | Steven van Vessum/Conductor, "Content Pruning"
Added [[conductor-content-pruning]] and new playbook
[[content-pruning-playbook]] — no prior page covered content pruning.
Captures the inventory→audit→decide process, cadence (6mo/3mo by site
size), a 4-tier alternatives-to-deletion ladder (improve → consolidate
→ noindex → remove-with-staging), and the recurring practitioner
warning that redirect discipline, not the pruning decision itself, is
what causes lasting traffic loss. Cross-linked to
[[keyword-mapping-and-cannibalization]] (cannibalization is an audit
trigger here, and "merge weak pages" is the same fix that playbook
recommends) and [[technical-seo-audit-checklist]]. No conflicts.

## [2026-07-11] ingest | Sydney Go/Semrush, "Content Pruning"
Added [[semrush-content-pruning]]. Agrees with and extends
[[conductor-content-pruning]]/[[content-pruning-playbook]]: same core
model (refresh/consolidate/remove vs. Conductor's finer 4-way split
that separates out noindex), a more granular 7-step process with a
concrete traffic threshold example (1,000 monthly organic sessions) and
an explicit "check backlinks before removing" step, the 404/broken-
internal-link risk of removal spelled out, and a first-party case study
(Semrush's own blog traffic growth from refreshing). Updated
[[content-pruning-playbook]] with the threshold example, backlink-check
step, removal risk, and case study. No conflicts.

## [2026-07-11] ingest | Garrett Sussman/iPullRank, "How to Optimize for AI Overviews"
Added [[ipullrank-optimize-for-sge]] (2024, oldest tactical AEO source in
the wiki). Extends [[geo-content-optimization-tactics]] with the
underlying chunk-level ("Fraggle") retrieval mechanism behind the
existing focus-over-comprehensiveness finding, a PAA/follow-up-query
keyword-expansion tactic (folded into
[[keyword-mapping-and-cannibalization]]'s expand-variations step),
chunk-relevance-scoring tools (MarketBrew, Orbitwise, SurferSEO,
MarketMuse) with an 80%+ similarity benchmark, and a three-format
(informational/local/shopping) AI-Overview content taxonomy. Noted but
did not resolve a citation-position tension the source itself flags
(93.8% of citations outside top-10 organic vs. a separate study finding
concentration at positions 1/2/9) — different metric from, and not a
direct conflict with, the wiki's existing ChatGPT search-index-citation
data. No new conflicts requiring a Conflicting Evidence section.

## [2026-07-11] ingest | Rich Sanger, "AI Overview Optimization: Insights from Google's Patent"
Added [[richsanger-ai-overview-patent-insights]] (analysis of US patent
11769017B1). Extends [[geo-content-optimization-tactics]] with a
mechanistic, patent-based account of AI Overview selection: two-stage
direct-match-then-embedding-distance verification (a concrete mechanism
underlying the wiki's existing chunk-retrieval and semantic-similarity
findings), position-1/2 link-inclusion rates (53%/~50%), the
related-query pathway's 46%→67% inclusion lift, a YouTube pathway, and
a query-dependent/query-independent/user-dependent evaluation-signal
taxonomy. No conflicts — corroborates and mechanistically explains
existing findings rather than contradicting them.

## [2026-07-11] ingest | Crystal Carter/Wix, "Generative Engine Optimization: LLM Optimization Strategies"
Added [[wix-generative-engine-optimization]]. Introduces a distinction
the wiki hadn't made explicit: GEO/LLM-chat optimization (ChatGPT,
Gemini, Perplexity, Claude as products) is a separate discipline from
Google AI Overview optimization, with a different user journey
(opt-in/interactive vs. passive/non-opt-in). Updated
[[generative-engine-optimization]] with this distinction and a
static/search-augmented/reasoning-model LLM taxonomy. Updated
[[geo-content-optimization-tactics]] with an "LLM-chat-specific
tactics" section: brand-mentions-not-links framing for static models,
the feedback-loop (thumbs up/down) visibility tactic, citation-based
internal linking for search-augmented models, and direct-platform-
engagement tactics (publisher partnerships, custom GPTs, Perplexity
Pages). Updated [[robots-txt-strategy]] with a concrete per-LLM
crawler user-agent table (GPTBot/OAI-SearchBot/ChatGPT-User, BingBot,
Google-Extended, ClaudeBot, PerplexityBot). No conflicts — the
traffic-scale stats cited are consistent with (not contradicting)
[[ai-traffic-scale-vs-hype]]'s framing.

## [2026-07-11] ingest | Gianluca Fiorelli, "The Role of SEO in Making Branding Understood by Search Engines and AI"
Added [[iloveseo-brand-seo-and-ai]] and new playbook
[[brand-entity-seo-strategy]] — treats the brand itself as the entity
to be made machine-legible (distinct from
[[entity-based-seo-implementation]]'s focus on entities within
content). Four-trial framework: Knowledge Graph/Organization-schema
audit (40+ properties, sameAs, parentOrganization/subOrganization,
about/mention), branded query analysis (GSC + competitor + product-
level), a "winning zone" content framework (buyer persona × audience
persona × business objective intersection), and cross-channel
amplification as its own workstream. Also captured Navboost/CTR brand
bias, the 44.19%-of-searches-are-brand-related stat (SparkToro), and
"monosemanticity" as a new disambiguation concept relevant to
[[entity-oriented-search-fundamentals]]. Cross-linked from
[[entity-based-seo-implementation]]. No conflicts.

## [2026-07-11] ingest | Jes Scholz, "Brand Entity SEO: A 5-Step Framework" (Search Engine Land, 2023)
Added [[sel-brand-entity-seo-5-step-framework]]. Agrees with and
operationalizes [[brand-entity-seo-strategy]] (from the prior iloveseo
ingest) with a tighter, sequenced how-to: leadership-sponsorship
business case via branded-SERP/knowledge-panel gap analysis, a
semantic-triple entity bio validated via Google's NL API, a named
corroboration-platform list (CrunchBase/Trustpilot/Yelp/Entrepreneur/
Forbes/GBP/Wikidata) plus fact-checking old digital PR, a concrete
Organization-schema required/optional property split (required:
url+logo; optional: alternateName/legalName/description/image/contact/
award/@id/sameAs) with a reminder to manually submit the About page URL
in GSC, and related-entity markup (people/products/events/podcasts).
Also names the SameAs-consolidation mechanism for disambiguating
fragmented Knowledge Panel URLs. Updated [[brand-entity-seo-strategy]]
with the full 5-step sequence and disambiguation mechanism. No
conflicts — older (2023) source, but purely additive/operational.

## [2026-07-11] ingest | Patrick Stox/Ahrefs, "Enterprise SEO Strategies For Maximum Growth"
Added [[ahrefs-enterprise-seo]] and new playbook
[[enterprise-seo-strategy]] — a new organizational layer above the
wiki's existing tactical playbooks (stakeholder buy-in messaging,
Impact-Effort prioritization, tiered reporting by audience, org
structure/evangelism, content-dev/redirect-matching/content-gap process
frameworks). Where content/link/technical tactics overlapped existing
pages they agreed and extended rather than conflicted: cannibalized-
content consolidation reinforces
[[keyword-mapping-and-cannibalization]]/[[content-pruning-playbook]],
the ~2/3-links-decay-over-9-years stat reinforces the redirect-
discipline guidance in [[content-pruning-playbook]], and unlinked-
mention recovery is the same tactic family as
[[ahrefs-image-seo]]'s link-equity recovery. Cross-linked the new
playbook to all four. No conflicts.

## [2026-07-11] ingest | Jonas Sickler/Terakeet, "Enterprise SEO: A Marketer's Guide to Search Optimization"
Added [[terakeet-enterprise-seo]]. Agrees with and extends
[[ahrefs-enterprise-seo]]/[[enterprise-seo-strategy]] with an older
(2020) but distinct market-share/brand-reputation framing. Updated
[[enterprise-seo-strategy]] with: brand-reputation/SERP-control
strategy (shoring up owned/preferred content ahead of a crisis, tied to
[[geo-content-optimization-tactics]]'s AI-sentiment section as the
classic-SERP counterpart), a 4-tier keyword funnel framework (research/
category/product/branded) layered onto
[[keyword-mapping-and-cannibalization]], content atomization (75%
per-segment customization ratio), named BPM/dashboard tooling
(Process Street/Pipefy/Kissflow, Domo/Tableau/DashThis/Grow), and
publisher/corporate partnership link-building tactics. Flagged the
source's own case-study stats (265% market-share growth, etc.) as
vendor-reported, not independently verified. No conflicts.

## [2026-07-11] ingest | Carlos Silva et al./Semrush, "SaaS SEO: An Actionable Strategy for Growth"
Added [[semrush-saas-seo]] and new playbook [[saas-seo-strategy]] — the
wiki previously had only a single line on SaaS SEO (in
[[enterprise-seo-strategy]]). Captures the persona/problem-over-keyword
and conversion-over-traffic SaaS reframing, the ToFu/MoFu/BoFu funnel
(compatible with, not conflicting with,
[[terakeet-enterprise-seo]]'s 4-tier Research/Category/Product/Branded
framework), a 9-step build process, the SaaS-specific comparison-
keyword ("[Product] vs. [Competitor]") tactic, and in-content
conversion-mechanism tactics (internal linking across funnel stages,
embedded lead capture, trial/demo CTAs). Cross-linked from
[[enterprise-seo-strategy]]'s SaaS note and to
[[keyword-mapping-and-cannibalization]]/[[technical-seo-audit-checklist]].
No conflicts.

## [2026-07-11] ingest | Chris Long/Go Fish Digital, "SaaS SEO: The Ultimate Guide"
Added [[gofishdigital-seo-for-saas]]. Agrees with and extends
[[semrush-saas-seo]]/[[saas-seo-strategy]] with a sharper, more
contrarian core claim: single-vendor product pages rarely rank for
competitive category terms because aggregators (Capterra alone: 750+
category pages) dominate them, since users want to compare multiple
vendors at once. Updated [[saas-seo-strategy]] with a new "aggregator
competition" section (Capterra-mining, reverse-gap analysis, the
84.3-day sales-cycle stat), a features/industries/alternatives page
taxonomy, the "software" terminology tactic, and tangential-content
link building (95-backlinks/69-domains case example). No conflicts —
this source's "alternatives pages" tactic is functionally the same as
[[saas-seo-strategy]]'s existing comparison-keyword step, just named
differently; noted, not duplicated.

## [2026-07-11] ingest | Kevin Indig, "3 Advanced SaaS SEO Strategies & Best Practices" (SEJ, 2020)
Added [[sej-advanced-saas-seo-strategies]]. Extends [[saas-seo-strategy]]
with a scalable-content-format layer not previously covered: learn hubs
(topic-organized knowledge centers with embedded product mentions —
Zapier/Canva examples), marketplace formats (one page template applied
across many entities — Shopify/Zapier examples), and tools/calculators
as self-linking product gateways (Gusto/Splunk examples). Noted a
nuance versus the existing comparison-keyword/alternatives-page
tactics: this source frames "alternatives to X" as a broad resource-
content angle rather than a head-to-head comparison table — a
complementary framing, not a conflict. Updated [[saas-seo-strategy]]
with the new section and checklist item. No conflicts.

## [2026-07-11] ingest | Viola Eva, "Effective SEO Implementation for Software Businesses" (SEJ, 2019)
Added [[sej-seo-software-businesses]]. Extends [[saas-seo-strategy]]
with a site-architecture layer: a mega-menu strategy (present the same
product through multiple navigation lenses — brand/feature, function,
industry, role, task — but link every overlapping category to one
destination page, preventing cannibalization at the navigation-design
stage rather than after the fact) and a Level 1/2/3 silo depth model
with a concrete 10-30-posts-per-silo threshold, sharpening
[[link-and-anchor-text-best-practices]]'s existing general siloing
guidance. Its "most traffic comes from bottom-level posts" finding
reinforces [[gofishdigital-seo-for-saas]]'s aggregator-competition
conclusion. Updated [[saas-seo-strategy]] with the new section. No
conflicts.

## [2026-07-11] lint | Full-wiki lint pass: no orphans/broken links found, 2 missing cross-refs fixed
Checked: (1) every wiki page is linked from at least one other page —
no orphans found; (2) every `[[wikilink]]` target resolves to an
existing page — no broken links (the only unmatched targets were
`[[concept-slug]]`/`[[source-slug]]`, which are template placeholders
in timeline.md's format documentation, not real links); (3) every page
is listed in index.md — confirmed; (4) frontmatter completeness
(type/tags/updated for concepts/playbooks, type/date_ingested/origin
for sources) — all present; (5) existing Conflicting Evidence sections
reviewed — all still accurate, none newly resolvable by today's
ingests (which were mostly SaaS/enterprise/image/pruning topics
unrelated to the open conflicts); (6) real-world-dated sources checked
against timeline.md — today's 18 ingests are evergreen guides/tactics
articles, not dated events, so correctly excluded per CLAUDE.md's
event-vs-activity distinction.
Fixed 2 missing cross-references: added [[image-seo-checklist]] and
[[content-pruning-playbook]] to [[technical-seo-audit-checklist]]'s See
also section; linked [[brand-entity-seo-strategy]] from
[[enterprise-seo-strategy]]'s brand-reputation section.

## [2026-09-04] ingest | 15 sources: topic clusters, broken link building, digital PR, brand awareness, LLMO/GEO/AIO, SEO reporting, content marketing, SEO copywriting, keyword research, SEO competitive analysis

User handed 18 URLs; 3 were already in the wiki
([[sel-brand-entity-seo-5-step-framework]], [[iloveseo-brand-seo-and-ai]],
[[wix-generative-engine-optimization]]) and were skipped as duplicates.
Ingested the remaining 15:

- Topic clusters (Semrush, Surfer SEO, Sitebulb) → new playbook
  [[topic-cluster-strategy]], cross-linked from
  [[link-and-anchor-text-best-practices]] (which already had a
  topic-cluster subsection tied to the Schmitt case study) and
  [[keyword-mapping-and-cannibalization]] (topic/pillar-first variant).
- Broken link building (Semrush, Ahrefs) → new playbook
  [[broken-link-building]].
- Digital PR (Semrush) → new playbook [[digital-pr-strategy]].
- SEO for brand awareness (Semrush) → extended existing
  [[brand-entity-seo-strategy]] with a lighter-weight, pre-authority
  "brand awareness via content SEO" path (long-tail keyword clustering
  + branded-search-traffic measurement) alongside the existing
  machine-legibility/Knowledge-Graph framework.
- LLMO/GEO/AIO guide (Malte Landwehr, LinkedIn, Jan 2024) → extended
  [[generative-engine-optimization]] with a co-occurrence/training-data-
  influence mechanism distinct from citation-stage RAG visibility, and
  extended [[geo-content-optimization-tactics]] with an explicit
  LLM-crawler robots.txt-blocking check.
- SEO reporting, SEO copywriting, keyword research (2026 update), SEO
  competitive analysis (all Semrush) → four new playbooks:
  [[seo-reporting]], [[seo-copywriting]], [[keyword-research]] (cross-
  linked with [[keyword-mapping-and-cannibalization]] as the
  discovery-before-mapping step), [[seo-competitive-analysis]].
- Semrush Academy course pages (Content Marketing, SEO Essentials) →
  filed as curriculum/reference source pages, no new tactical claims;
  used to justify a new thin connective concept page
  [[content-marketing-strategy]] tying the new and existing content
  playbooks together.
- Crawling Mondays YouTube video (Aleyda Solis) → source page filed as
  a placeholder. Content was not retrievable: YouTube's page returned
  only navigation chrome, oEmbed gave title/channel only, the Sitebulb
  recap of this exact episode 404'd, and Wayback Machine access was
  unavailable this session. No takeaways attributed to it.

No real-world-dated events for the timeline — all 15 are evergreen
guides/courses, consistent with the 2026-07-11 batch's precedent for
this source type. No conflicts found with existing wiki claims.

## [2026-09-04] ingest | Link building: Moz beginner's guide, Ahrefs link building guide, Pitchbox link prospecting hacks, Crawling Mondays outreach video (2020)
Ingested 4 sources on external link building/outreach — a genuinely new
topic area not previously covered (existing [[link-and-anchor-text-best-practices]]
covers link markup/anchor text/internal linking, not backlink acquisition).
Created [[link-building]] (concept: four ways links get built, five link
quality metrics, realistic outreach benchmarks) and
[[link-building-outreach-tactics]] (playbook: prospect qualification,
Skyscraper 2.0/guest-posting/resource-page prospecting, outreach keys to
success, common mistakes). No conflicts with existing pages — the four
sources are mutually consistent. Note: the YouTube video's transcript
could not be retrieved (YouTube's transcript API rejected the request in
this session's sandboxed browser; timedtext endpoint returned empty) —
that source was ingested at the chapter/description level only, flagged
in its source page and raw file for future re-fetch if deeper detail is
needed.

## [2026-09-04] ingest | Lead magnet checklists (LiveAgent, Ivyforms) and PDF SEO optimization (Digital Chakra)
Ingested 3 sources — new topic area, no prior lead-magnet or PDF-SEO
coverage in the wiki. Created [[lead-magnet-checklist]] (playbook:
strategy/content/format/delivery/landing-page/follow-up/tracking,
merging LiveAgent's process-stage checklist with Ivyforms'
benchmark-tiered checklist — no conflicts between the two, just
different depth/focus) and [[pdf-seo-optimization]] (playbook: 11-point
PDF-specific SEO checklist plus indexability/ranking-vs-HTML technical
constraints). Cross-linked into [[content-marketing-strategy]],
[[image-seo-checklist]], [[technical-seo-audit-checklist]], and
[[robots-txt-strategy]]. Noted LiveAgent's "add chat button" item as a
vendor plug rather than a general best practice. No real-world-dated
events for the timeline (evergreen guides). No conflicts with existing
wiki claims.

## [2026-09-04] lint | Full-wiki lint: structure clean; 8 playbooks missing concept backlinks, 7 dated research sources missing timeline entries
Scope: 17 concepts, 26 playbooks, 86 sources, 89 raw files.

Clean (no action needed):
- **Broken links** — every `[[wikilink]]` target resolves. The only
  unmatched targets are `[[source-slug]]`/`[[concept-slug]]` in
  timeline.md's format documentation (template placeholders, as noted
  in the 2026-07-11 lint).
- **Index coverage** — all 129 pages are listed in index.md; index.md
  lists no page that doesn't exist.
- **Frontmatter** — `type`/`tags`/`updated` present on every concept
  and playbook; `type`/`tags`/`date_ingested`/`origin` present on every
  source page.
- **Raw ↔ source integrity** — every `origin:` path resolves to a real
  file under `raw/`, and every file in `raw/` is referenced by exactly
  one source page. No orphaned raw material, no dangling origins.
- **Open conflicts re-checked** — the four unresolved Conflicting
  Evidence sections (content-age/freshness in
  [[ai-citation-landscape]], authority-vs-citation in
  [[ai-visibility-correlation-factors]], traditional-SEO-vs-GEO in
  [[generative-engine-optimization]], internal-link-count in
  [[link-and-anchor-text-best-practices]]) were tested against the 20
  sources ingested on 2026-09-04. None of those sources carries
  freshness, content-age, or authority-correlation data, so no conflict
  is newly resolvable and none needed reopening.

Findings (reported, not yet fixed):
1. **8 playbooks link sideways but never up to a concept page**, which
   CLAUDE.md's playbook schema requires ("links back to the concept(s)
   it belongs to"): [[broken-link-building]],
   [[content-pruning-playbook]], [[controlling-ai-feature-inclusion]],
   [[enterprise-seo-strategy]], [[image-seo-checklist]],
   [[keyword-mapping-and-cannibalization]], [[saas-seo-strategy]],
   [[seo-competitive-analysis]]. All are well cross-linked to sibling
   playbooks and sources — only the upward link to the concept layer is
   missing.
2. **2 concepts link to no playbook**: [[e-e-a-t-and-page-quality]] and
   [[google-algorithm-update-history]]. Both have obvious downstream
   playbooks ([[seo-copywriting]]/[[content-pruning-playbook]] and
   [[classic-seo-ranking-factors]] respectively) that they don't point
   at.
3. **7 dated research/analysis sources missing from timeline.md**,
   inconsistent with directly comparable peers that do have entries
   (e.g. [[ahrefs-why-chatgpt-cites-pages-2026]],
   [[growth-memo-why-most-original-data-never-gets-cited]],
   [[peec-ai-listicle-rank-effect-2026]]):
   [[semrush-ai-overviews-study-2025]] (2025-03-01),
   [[sparktoro-influence-happens-everywhere-2026]] (2026-03-25),
   [[growth-memo-topics-matter-for-third-party-authority]] (2026-06-15),
   [[similarweb-downstream-impact-of-ai-visibility-2026]] (2026-06-24),
   [[growth-memo-why-proprietary-data-is-your-most-defensible-asset]]
   (2026-06-29), [[semrush-ai-overviews-commercial-search-2026]]
   (2026-07-02), and [[richsanger-ai-overview-patent-insights]]
   (2024-11-19). The evergreen how-to guides correctly stay off the
   timeline per the 2026-07-11 event-vs-activity ruling; these seven are
   studies/reports/patent analysis, i.e. events by that same ruling.
4. **[[robots-txt-strategy]]'s Conflicting Evidence section doesn't use
   the schema format** — it's a prose paragraph about practitioner
   folklore vs. Google's stance, with no Claim / Supported by /
   Contradicted by / Current best guess structure and no source
   citations on either side. It's also not really a source conflict;
   arguably it should be a "Common misconception" section instead.
5. **1 orphan: [[crawlingmondays-strategical-content-optimization]]** —
   no inbound links except index.md. This is intentional and documented
   on the page itself: the video's content could not be retrieved, so it
   was filed as a placeholder with no citable claims. Flagged for
   visibility, not as a defect — leave it until a transcript is
   available.

Fixes applied (same day, user go-ahead):
- **Finding 1 & 2 — cross-reference layer repaired.** Added concept
  backlinks to all 8 playbooks (creating a `## See also` section on the
  4 that had none: [[content-pruning-playbook]],
  [[enterprise-seo-strategy]], [[image-seo-checklist]],
  [[saas-seo-strategy]]), and playbook links to
  [[e-e-a-t-and-page-quality]] and [[google-algorithm-update-history]].
  ~20 new cross-references; each names *why* the pages relate rather
  than just listing a slug. `updated:` bumped to 2026-09-04 on all 10.
  Every playbook now links to at least one concept and every concept to
  at least one playbook.
- **Finding 3 — 7 timeline entries backfilled** in chronological
  position, each marked "Backfilled during the 2026-09-04 lint" so the
  append-only convention stays auditable:
  [[richsanger-ai-overview-patent-insights]] (2024-11-19),
  [[semrush-ai-overviews-study-2025]] (2025-03-01),
  [[sparktoro-influence-happens-everywhere-2026]] (2026-03-25),
  [[growth-memo-topics-matter-for-third-party-authority]] (2026-06-15),
  [[similarweb-downstream-impact-of-ai-visibility-2026]] (2026-06-24),
  [[growth-memo-why-proprietary-data-is-your-most-defensible-asset]]
  (2026-06-29), [[semrush-ai-overviews-commercial-search-2026]]
  (2026-07-02). Timeline verified in date order end to end (77 entries).
- **Finding 4 — [[robots-txt-strategy]] restructured.** The off-schema
  "Conflicting Evidence" section is gone; its content is now a
  "The 'quick fix for duplicate content' version of this mistake"
  subsection folded into the page's existing "Critical misconception"
  section, with both sides cited ([[google-robots-txt-intro]],
  [[ahrefs-robots-txt-guide]]) and the mechanism spelled out — blocking
  in robots.txt prevents Google from ever seeing the `noindex` that
  would have worked. Added an explicit note that this page carries no
  Conflicting Evidence section *because* the disagreement is official-
  guidance-vs-folklore, not source-vs-source, so a future lint doesn't
  re-flag it as a missing section.
- **Bonus fix — internal contradiction on the same page.** The
  misconception section claimed Google "can still crawl and index"
  a robots.txt-disallowed URL, contradicting the rest of the page (and
  the mechanism it's explaining). Corrected to: Google can still index
  the URL from external links without crawling the page.

Not fixed, by decision:
- [[crawlingmondays-strategical-content-optimization]] stays orphaned.
  It's a documented placeholder for a video whose content couldn't be
  retrieved; linking it from a concept/playbook would imply it supports
  claims it can't. Revisit if a transcript becomes available.

Post-fix verification: no broken links, no orphans, index.md complete,
frontmatter complete, raw ↔ source mapping 1:1, timeline chronologically
ordered.

## [2026-09-06] ingest | Footer SEO — three sources (Growth Memo, SEOptimer, HeyDay Marketing)

Ingested as a set, since all three cover the same narrow topic (sitewide
footer optimization) at very different quality levels:

- [[growth-memo-show-me-your-footer]] (Kevin Indig, 2023-07-31) —
  substantive; the only one with a named Google statement, a first-party
  case, and third-party UX research.
- [[seoptimer-website-footer-seo]] (Jay Kang, 2019-10-01) — design/UX
  led, no citations, but the best material on footer *elements* and CTA
  discipline.
- [[heydaymarketing-footer-optimization]] (2024-05-23) — agency
  marketing post, no data; retained for two ideas the others miss
  (footer schema markup, local-SEO NAP) plus a maintenance cadence.

Created:
- [[footer-optimization]] — new playbook consolidating all three, led by
  Indig's honest "low impact, but not no impact" framing and the crawl-
  rate (not ranking-weight) mechanism.

Updated:
- [[link-and-anchor-text-best-practices]] — reasonable-surfer placement
  bullet and audit-checklist item softened to mark placement weighting
  as contested; added a footer-link cross-reference and See also entry.
- [[link-building]] — Placement quality-metric bullet now distinguishes
  acquired backlinks (hierarchy holds) from internal links (contested).
- `wiki/index.md`, `wiki/timeline.md` (3 dated entries: 2019-10-01,
  2023-07-31, 2024-05-23).

Deliberately excluded: HeyDay's advice to seed commercial keywords
("SEO company," "SEO agency") into footer copy. It is footer keyword
stuffing and contradicts the same article's own anti-stuffing warning
two sentences earlier. Recorded as an anti-pattern in
[[footer-optimization]] with the reasoning, so a future lint doesn't
re-add it as a "missing" tactic.

## [2026-09-06] conflict | Footer/boilerplate link weight — Mueller vs. the reasonable-surfer model

[[growth-memo-show-me-your-footer]] quotes John Mueller saying Google
does *not* discount footer links ("whether they're in the header or in
the footer or the sidebar or the main content, that doesn't really
change anything for us"). This contradicts the reasonable-surfer
placement hierarchy the wiki carried unqualified in
[[link-and-anchor-text-best-practices]] and [[link-building]], sourced
from [[ahrefs-internal-links-for-seo]], [[yoast-internal-linking-for-seo]]
and [[ahrefs-link-building]].

Logged as **unresolved**, leaning Mueller for internal links (standing
preference for official Google guidance over third-party SEO blogs; the
reasonable-surfer patent dates to 2004 and Google filed User-Sensitive
PageRank in 2016). Two caveats keep it open: Mueller describes how
Google *treats links it finds*, not practical equivalence of outcomes;
and the hierarchy remains sound for *acquired backlinks*, where an
editorial placement signals endorsement a sitewide footer link doesn't.
Recorded in full on [[link-and-anchor-text-best-practices]].

## [2026-09-06] conflict | Footer link density — "fat but not obese" vs. "simplicity first"

[[growth-memo-show-me-your-footer]] says there's no downside to a large
footer if PageRank/CheiRank stay balanced and disputes that big footers
are bad UX. [[seoptimer-website-footer-seo]] and
[[heydaymarketing-footer-optimization]] both argue for restraint, the
latter citing link-equity dilution.

Logged as **unresolved**, leaning Indig — consistent with the wiki's
existing no-numeric-cap resolution on internal link counts, and because
the opposing sources offer no data and reuse the simplified
PageRank-dilution argument the wiki already declined. Best guess: the
binding constraint is organization/scannability, not link count.
Recorded on [[footer-optimization]].

## [2026-09-10] ingest | Spotify — "As It Was: Aligning LLM Search Evaluation with Historical User Preferences" (SIGIR '26)
Ingested arXiv:2607.01040. New concept page
[[llm-as-judge-behavioral-grounding]] on grounding LLM-as-judge search
evaluation in historical user-behavior data (QRI cards) rather than
semantic reasoning alone — +91% relative correlation gain on
judge-disagreement cases, better live-A/B sign-alignment (36.8% vs
30.6%). No conflicts with existing wiki claims; cross-linked from
[[ai-citation-landscape]] and [[geo-content-optimization-tactics]] as
evaluation-methodology background, not a citation tactic.

## [2026-09-10] ingest | Salvi, Cuevas, Horta Ribeiro (Princeton) — "Commercial Persuasion in AI-Mediated Conversations"
Ingested arXiv:2604.04263. New concept page
[[ai-mediated-commercial-persuasion]]: LLM chat interfaces nearly
triple sponsored-product selection vs. traditional search (61.2% vs
22.4%), driven mainly by disparaging non-sponsored alternatives rather
than promoting sponsors; "Sponsored" labels + warnings only raise
detection to 35.1%. No conflicts with existing wiki claims — a new
risk axis (active suppression via language, not omission). Cross-
linked from [[ai-citation-landscape]], [[agentic-web-optimization]],
and [[brand-entity-seo-strategy]].

## [2026-09-10] ingest | Gjorgjevska, Mirceva, Mirchev — "WebKnoGraph: GNN-Powered Internal Linking"
Ingested arXiv:2606.06106. Added a pre-deployment evaluation
subsection to [[link-and-anchor-text-best-practices]] §4: GraphSAGE-
based candidate link scoring across authority yield/volatility/
down-up-ratio and semantic-coherence change, tested on a 1,841-page
production crawl. Core finding: automatic link selection maximizes
authority redistribution at a semantic-coherence cost; expert-assisted
selection preserves coherence better but every tested intervention
still showed negative coherence change. No conflicts with existing
link-count/reasonable-surfer guidance — a complementary evaluation
method, not a competing tactic. Cross-linked from
[[ahrefs-internal-links-for-seo]], [[yoast-internal-linking-for-seo]],
and [[topic-cluster-strategy]].

## [2026-09-10] ingest | Ma, Qin, Xu, Tan — "When Content is Goliath and Algorithm is David"
Ingested arXiv:2509.14436. Added a "Perplexity and semantic
homogeneity as a citation mechanism" subsection to
[[ai-citation-landscape]] and a "Reduce perplexity and front-load core
claims" tactic to [[geo-content-optimization-tactics]]. Key findings:
lower-perplexity content is cited more (47%→56% at -1 SD perplexity),
cited source sets are more semantically homogeneous than conventional
SERPs, the preference is intrinsic to the LLM (reproduced via Gemini's
RAG API, not Google-specific), positional bias favors document-opening
content, and LLM-based content polishing counterintuitively increases
citation diversity rather than homogenizing it. No conflicts with
existing wiki claims — complementary to the existing semantic-
relevance/cosine-similarity and retrieval-rank findings, not competing
with them. Cross-linked from [[seo-copywriting]]'s inverted-pyramid
guidance.

## [2026-09-10] ingest | Zhang, He, Yao — "From Citation Selection to Citation Absorption"
Ingested arXiv:2604.25707v2. Added a "Citation selection vs.
absorption" subsection to [[ai-citation-landscape]] and an "Optimize
for absorption, not just citation count" tactic to
[[geo-content-optimization-tactics]]. Key findings: citation breadth
and depth diverge sharply by platform (Perplexity broad-shallow: 16.35
sources/answer at 0.0646 influence; ChatGPT narrow-deep: 6.88 sources
at 0.2713 influence); high-influence pages are structurally denser
(11.4x words, 12.5x headings, 8.94x list density); evidence genre
(definitions +57%, comparisons +55%, code +77%) drives absorption more
than Q&A formatting alone (which showed a -5.74% effect without real
evidence density); news is cited often but absorbed weakly vs.
encyclopedic content. No conflicts — a complementary measurement axis
to [[sej-the-consensus-gap]]'s presence/portability/concentration
framework, cross-linked there.

## [2026-09-10] ingest | Lopez-Fonseca, Rodriguez, Bechtold, Del Alamo — "Do Generative AI Assistants Respect robots.txt?"
Ingested arXiv:2607.14447. Added an "Empirical AI-assistant compliance
data" subsection to [[robots-txt-strategy]]: Claude/Mistral respected
robots.txt in controlled tests; DeepSeek/Gemini/Grok/Qwen did not.
Generic user-agents block assistant-specific targeting; access and
visible-answer behavior frequently diverge (Copilot accessed
everything but answered correctly on nothing; ChatGPT sometimes
answered without accessing); Grok showed 173+ post-window accesses and
48-52x expected per-trial request volume. No conflicts — quantifies an
existing wiki limitation ("not all crawlers respect robots.txt...AI
crawlers"). Cross-linked from [[robots-txt-audit-checklist]].

## [2026-09-10] ingest | Zhen, Liu, Zhang, Niu — "What Do Chinese-Language Generative Search Engines Cite and Surface?"
Ingested arXiv:2607.15771 (PDF, 49pp). Added a "Chinese-language
generative search engines" subsection to [[ai-citation-landscape]] —
first coverage of DeepSeek/Doubao/Tencent Yuanbao/Qwen in this wiki.
Key findings: third-party-content-dominant source ecosystem parallels
English-language engines; a classic SEO composite score was not the
leading predictor of citation absorption in any model; 39.3% of listed
citations are "silent" (never used inline); only 8.3% of pool brands
reach the visible answer; freshness half-life ~39/68 days by query
timeliness (directionally corroborates
[[airops-fan-out-effect-2026]]); App/Web interfaces of the same
platform return meaningfully different source sets (domain overlap
0.19-0.51). No conflicts — new market, corroborating where it overlaps
conceptually. Cross-linked to
[[citation-selection-vs-absorption-geo-framework-2026]].

## [2026-09-10] lint | cross-reference and metadata check
Scanned for broken wikilinks, orphan pages, index.md completeness, and
stale `updated:` frontmatter. Findings and fixes:
- No broken wikilinks (all 141 unique link targets resolve to real
  pages).
- index.md is complete (all 143 pages listed, no dangling entries).
- Orphan pages (no inbound links): 2 found.
  - [[oncrawl-xml-sitemap-optimization]] — its "What this updates" note
    claimed it fed [[xml-sitemap-optimization-checklist]], but that
    playbook never linked back. Fixed: added citation + Related-pages
    link.
  - [[crawlingmondays-strategical-content-optimization]] — left as-is;
    it's a deliberate placeholder for a source whose content couldn't
    be retrieved, so no page should cite it yet.
- Stale `updated:` frontmatter: 9 concept/playbook pages were edited in
  today's 5 source ingests but their frontmatter date wasn't bumped.
  Fixed: [[agentic-web-optimization]], [[ai-citation-landscape]],
  [[robots-txt-strategy]], [[brand-entity-seo-strategy]],
  [[geo-content-optimization-tactics]],
  [[link-and-anchor-text-best-practices]],
  [[robots-txt-audit-checklist]], [[seo-copywriting]],
  [[topic-cluster-strategy]], and [[xml-sitemap-optimization-checklist]]
  (found via the orphan fix above) all now show `updated: 2026-09-10`.
- Reviewed all 5 open Conflicting Evidence sections (content-freshness
  in [[ai-citation-landscape]], authority-correlation in
  [[ai-visibility-correlation-factors]], footer-link-density in
  [[footer-optimization]], the SEO-obsolescence question in
  [[generative-engine-optimization]], and the reasonable-surfer-vs-
  Mueller footer question in
  [[link-and-anchor-text-best-practices]]) — none resolved by today's
  new sources; left open as-is.
## [2026-09-10] ingest | Measuring Google AI Overviews (Xu, Iqbal & Montgomery, arXiv:2605.14021)

First independent academic AIO audit in the wiki (55,393 trending
queries, 7,583 AIOs, 61,212 cited URLs, 98,020 verified claims,
Mar-Apr 2026). New source page
[[arxiv-measuring-google-ai-overviews-2026]] and new concept
[[ai-overview-grounding-and-fidelity]]. Updated
[[ai-citation-landscape]] (new AIO-vs-first-page source-selection
section: long-tail breadth, PC1 credibility gap, 14.2% vs 41.4% UGC,
29.8% off-page citations), [[aio-ctr-impact]] (activation by question
form/query length; supply-side ad-dependence economics), and
[[geo-content-optimization-tactics]] (activation levers plus a new
"verify how you're represented" audit checklist).

## [2026-09-10] conflict | AIO citation vs. top-10 ranking - 76% (Ahrefs) vs. 41.4% domain overlap (arXiv)

Logged on [[ai-citation-landscape]]. Ahrefs B2B stat says 76% of AIO
citations come from Google's own top 10; the arXiv audit measures
41.4% per-AIO domain overlap at top-10 and 70.2% across the full first
page, with 29.8% of cited domains appearing nowhere on it. Partly a
unit-of-analysis difference (citation-weighted vs. per-AIO domain
average) and partly a corpus difference (B2B vs. trending). Leaning
toward treating 76% as an upper bound that doesn't generalize across
query mixes; flagged unresolved.

## [2026-09-14] ingest | Why Your Content Isn't Getting Cited: A GEO Diagnostic Checklist (Lumar)

New playbook [[geo-diagnostic-checklist]] — a six-check triage
framework (candidate eligibility, aboutness signals, chunk
retrievability, standalone passage context, authority constraints,
problem-solution alignment) for diagnosing why a specific page isn't
getting cited before applying [[geo-content-optimization-tactics]].
New source page [[lumar-geo-diagnostic-checklist]]; no original data
or studies, restates existing retrieval-eligibility-vs-citation-stage
framing already in [[generative-engine-optimization]] — no conflicts.
Linked from [[generative-engine-optimization]] and
[[geo-content-optimization-tactics]].

## [2026-10-08] ingest | AX is the New AEO (ora research, arXiv:2609.34951)

Vendor-run but matched-pair study: 37,927 agent journeys across 1,056
business sites on four Claude/GPT harnesses. Agent-ready sites get
clear recommendations 1.9× as often (20% vs 11%, up to 2.6× by stack).
Training knowledge supplies only 7–10% of answers. Blocked agents still
answer ~99% of the time, from web search (12% → 25% of the answer),
with 3.7× more answers omitting every asked fact. Cost per grounded
answer is +64%. Documents ChatGPT's Aug 8 2026 shift to `site:`
queries on official sites and the ~86% Reddit-citation drop. New
source page [[ora-ax-is-the-new-aeo-2026]] and new concept
[[agent-experience-ax]]. Updated [[agentic-web-optimization]]
(AX evidence, ARD/connector registries, Conflicting Evidence),
[[optimizing-for-the-agentic-web]] (new "Unblock and verify" section),
[[ai-visibility-correlation-factors]], [[generative-engine-optimization]],
[[ai-citation-landscape]] (pre-Aug-2026 Reddit data time-sensitivity
note), [[ai-overview-grounding-and-fidelity]] (cross-surface omission
corroboration), and [[robots-txt-strategy]] (cost of blocking agents).

## [2026-10-08] conflict | Off-site presence vs. own-site agent readability as the main AI-visibility lever

Logged on [[agent-experience-ax]], [[ai-visibility-correlation-factors]],
and [[agentic-web-optimization]]. Ahrefs correlation data ranks off-site
mentions (YouTube, branded web mentions) as the top AI-visibility
factors, and Semrush's agentic-web stack treats off-site presence as a
core layer. ora finds that with off-site citation breadth matched,
own-site readability alone drives a 1.9× recommendation gap, and argues
the off-site-seeding arbitrage is closing. Leaning: they measure
different outcomes (mentions vs. recommendation strength/accuracy in
agent research), so both matter. Weight own-site readability higher for
agent-researched commercial queries. Single vendor study; flagged
unresolved.

## [2026-10-08] ingest | Link Building & Outreach for AI Search (DEJAN, Dan Petrovic)

Created [[dejan-link-building-outreach-ai-search]] (source),
[[editorial-link-integration]] (playbook), and
[[parametric-memory-vs-grounding]] (concept). Updated [[link-building]],
[[link-building-outreach-tactics]], [[link-and-anchor-text-best-practices]]
(10–20 organic links/page as further support for the no-cap resolution),
and [[ai-citation-landscape]] (see-also). Raw saved to
raw/articles/dejan-link-building-outreach-ai-search.md with six images in
raw/assets/dejan-outreach-*.png; interactive widgets not captured.
Source is partly promotional and its models/funnel numbers are
proprietary or n=1, flagged as such on every page.

## [2026-10-08] conflict | Link authority metrics — DEJAN dismisses DR/DA as vendor proxies

[[dejan-link-building-outreach-ai-search]] calls DA/PA-style metrics
made-up approximations that cause good links to be refused, contra
[[ahrefs-link-building]] and [[pitchbox-link-prospecting-hacks]].
Leaning: use as a coarse filter, not a gate. Unresolved; logged on
[[link-building]].

## [2026-10-08] conflict | Outreach-link value — "most outreach links are ignored or a small negative"

[[dejan-link-building-outreach-ai-search]] claims poorly integrated
outreach links are detected and devalued, contra the productive-at-~5%
framing in [[ahrefs-link-building]]. Leaning: rate vs. value are
different measures; DEJAN's claim is unmeasured but aligns with Google's
link-spam stance. Integration quality decides. Unresolved; logged on
[[link-building]].

## [2026-10-25] ingest | Niche research & AI-visibility batch (7 sources)

Semrush niche-driven SEO, Semrush niche keyword research, Surnex "Finding a Niche", HubSpot niche markets, Diggity/Empire Flippers affiliate niches, HubSpot AI content gaps, Semrush "AI search strategy: 4 layers". Created [[niche-selection-and-validation]], [[niche-validation-playbook]], [[ai-visibility-content-gap-audit]], [[ai-visibility-four-layer-diagnostic]]; updated [[keyword-research]], [[geo-diagnostic-checklist]], [[ai-citation-landscape]], [[content-marketing-strategy]], [[agentic-web-optimization]]. Raw files are fetch-tool paraphrases. Search Engine Watch hyphens/underscores URL guidance returned HTTP 403 and was not ingested (deferred).

## [2026-10-25] conflict | Reddit's decline in ChatGPT — two incompatible data points

[[semrush-ai-search-strategy-4-layers]] reports Reddit's share of ChatGPT responses falling ~60% to ~10% (Aug-Sept 2025); [[ora-ax-is-the-new-aeo-2026]] reports a 3.83% to 0.52% citation-share drop from Aug 8, 2026. Different years, metrics, and levels. Both support "platform change can erase a channel"; magnitudes unreconciled. Unresolved; logged on [[ai-citation-landscape]].

## [2026-10-25] conflict | Niche selection — passion-first vs. demand-first

[[hubspot-niche-market]] starts from passions and skills; [[surnex-finding-a-niche]] says passion doesn't validate demand. Leaning: ordering difference, not true opposition; demand-first screen, passion as tiebreaker. Unresolved; logged on [[niche-selection-and-validation]].

## [2026-11-02] ingest | Glossary-page SEO batch (3 sources)

Wenstein Beyond Digital "From Zero to Hero: Boosting SEO with Strategic Glossary Pages" (LinkedIn), SEO My Clicks "How to Write a Glossary Page That Ranks for Hundreds of Keywords", Airfleet "Why Every Website Needs a Glossary". Created [[glossary-pages-for-seo]], [[glossary-page-build-checklist]], and three source pages; cross-linked from [[topic-cluster-strategy]], [[entity-based-seo-implementation]], [[content-marketing-strategy]]. All three are practitioner/agency blogs with no measured data. Raw files are fetch-tool paraphrases. Added an unsourced caveat (general knowledge) that FAQ rich results have been restricted since Aug 2023, against Airfleet's FAQ-schema case study.

## [2026-11-02] conflict | Glossary architecture — one URL per term vs. single topic-clustered hub

[[linkedin-wenstein-strategic-glossary-pages]] calls per-term pages best for SEO; [[seomyclicks-glossary-page-seo-2026]] argues for one semantic-hub page and [[airfleet-why-websites-need-glossaries]] for an A–Z/accordion page split by topic at scale. No side has data. Leaning: per-term URL only for terms with their own demand and substantive content, otherwise anchored hub entries (thin/scaled-content and cannibalization risk). Unresolved; logged on [[glossary-pages-for-seo]].

## [2026-11-02] ingest | Goodspeed "SEO Glossary Pages: How They Win Long-Tail Rankings and Links"

Promotional Framer-template article (referral link, consulting CTAs), no data or schema. Agrees with existing [[glossary-pages-for-seo]] consensus; added non-SEO benefits (support deflection, terminology alignment) there, and visuals, CMS data model, and guest-post promotion to [[glossary-page-build-checklist]]. No conflicts. Publish date ambiguous (byline 2024-03-13, header 2026-10-30); used byline. Raw file is a fetch-tool paraphrase.

## [2026-11-02] ingest | Detailed "How Volatile Are AI Responses?"

Glen Allsopp's 28-day study of 1,300+ commercial prompts in ChatGPT and Google AI Overviews (70k+ responses). Created [[ai-answer-volatility]] and [[detailed-ai-volatility-2026]]; added window-based measurement guidance to [[ai-visibility-content-gap-audit]] and [[seo-reporting]], and a day-to-day citation-churn note to [[ai-citation-landscape]]. No conflicts: AIO video share (14%→8%) is a different metric and period from the existing single-video-platform 10.6% figure. Raw file is a fetch-tool paraphrase; trailing chart image data was not extractable.

## [2026-11-04] update | Title tag and H1 should never be identical

At the user's direction, added a house rule to [[seo-copywriting]] (tactic and checklist item): the title tag and H1 must differ, with the title tag treated as the more important one to optimize. No ingested source backs it yet, so it is marked as a house rule; ingest a supporting source when one turns up. The SEO Command Center crawl now flags `title_matches_h1` against this page.

## [2026-11-06] ingest | DEJAN AI multi-topic batch (10 sources)

Eight dejan.ai posts (Content Optimization Engine, Grounding Snippets, Generative Self-Retrieval, Fanout Vectors, AI Mode Tags, Google Store alt text, Stealthy Queries, New Tail), the Google Research paper "Thinking to Recall" (arXiv 2603.09906), and the interactive "Textless Query Fan-Out" explainer linked from Fanout Vectors. Created [[query-fanout]], [[grounding-snippets]], [[ai-mode-response-markup]] and ten source pages. Updated [[parametric-memory-vs-grounding]] (generative self-retrieval), [[geo-content-optimization-tactics]] (LLM re-ranker win rates, extraction-ready writing, checklist), [[generative-engine-optimization]] (conflict), [[listicles-in-ai-search]], [[ai-citation-landscape]] (pointer to the new fanout page), [[image-seo-checklist]] (image-match alt audit), [[keyword-research]] (zero-volume and new-tail queries). Caveats: most numbers are DEJAN vendor data with private datasets; AI Mode Tags is unverified and partly LLM-written, filed as low confidence; New Tail is a 2016 post republished with a 2026 section; the explainer is a JS-rendered page saved as HTML plus a captured summary. Downloaded 20 post images to `raw/assets/dejan/`. Grounding-snippet length findings agree with the existing 500–2,000-word sweet spot.

## [2026-11-06] conflict | Statistics and citations as GEO levers

[[geo-generative-engine-optimization-aggarwal-2023]] ranks Statistics Addition and Cite Sources in the top tier; [[dejan-content-optimization-engine-2026]] finds "Proof" edits (stats, citations, awards, endorsements) win about half as often as framing in LLM re-ranking. Leaning: different measurements (citation-stage share vs. re-ranking between rivals), so fix framing and alignment first and test both. Unresolved; logged on [[generative-engine-optimization]].

## [2026-11-09] ingest | Growth Memo "How software buyers use AI"

Kevin Indig's analysis of a Wynter survey of 200 software buyers' AI prompts and follow-ups (self-reported, unweighted; author is a Wynter investor). Created [[growth-memo-how-software-buyers-use-ai-2026]] and [[ai-assisted-b2b-buying-journey]]. Added an AI-evaluation section and checklist items to [[saas-seo-strategy]], a pre-market awareness section to [[brand-entity-seo-strategy]], and a population-difference note to [[ai-traffic-scale-vs-hype]]. Agrees with [[ahrefs-b2b-seo-statistics-2025]] on pre-existing vendor preference. Tension, not logged as a conflict, with [[ai-traffic-scale-vs-hype]]'s "Google-embedded AI matters most" view: this sample favored Claude/ChatGPT over AI Overviews/AI Mode (15%), but it measures a self-selected buyer population, not whole-web traffic. Chart images were not viewed or downloaded; figures come from article text.

## [2026-11-10] ingest | Google Search Status Dashboard — History (refresh)
Re-fetched the live ranking-updates history page (first snapshot 2026-07-07). New raw snapshot at `raw/articles/google-search-status-dashboard-history-2026-11-10.md`. Three new entries: August 2026 spam update, September 2026 spam update, November 2026 core update (began 2026-11-10, still rolling out). Updated [[google-search-status-dashboard-history]], [[google-algorithm-update-history]], timeline, and index. Noted that the page has rolled off its two oldest entries (July 2021 link spam, November 2021 spam); the wiki's timeline keeps them. No conflicts.

## [2026-11-12] ingest | Google: Identify Google Search traffic in your web analytics or server logs
Official Search Central doc on matching Google Search referrers. Saved to `raw/articles/google-identify-search-traffic.md`. Created [[google-identify-search-traffic]] and the playbook [[google-search-traffic-attribution]]. Updated [[seo-reporting]] (reconciliation checklist item) and [[aio-ctr-impact]] (origin-only referrer explains why AI-prompted branded searches count as ordinary organic, the Similarweb caveat). The page doesn't mention AI Overviews/AI Mode; the claim that their clicks share the google.com referrer is filed as inference. No publish date on the page, so no timeline entry. No conflicts.

## [2026-12-03] ingest | SEJ "Complete Crawler List For AI User-Agents (Nov 2026)"

Created [[sej-ai-user-agents-crawler-list-2026]] and [[ai-crawlers-and-user-agents]]. Updated [[robots-txt-strategy]] (user-agent table; Google-Extended/Gemini link confirmed against Google's docs, previously marked inferred; user-triggered fetchers), [[robots-txt-audit-checklist]], [[how-google-search-works]], [[technical-seo-audit-checklist]], [[controlling-ai-feature-inclusion]] (outdated Claude-Web), [[geo-content-optimization-tactics]] (older crawler names), [[ai-traffic-scale-vs-hype]] (visitor-to-request ratios). No conflicts; one qualification to the "all three bot types in logs" test. Single-publisher data, several totals user-agent only. Raw file keeps the full table and condenses the prose; chart images not downloaded (figures from alt text).

## [2026-12-03] ingest | Google "How to be heard within the AI search conversation"

Created [[google-ai-search-conversation-2026]] and the playbook [[google-ai-search-visibility-measurement]]. Updated [[generative-engine-optimization]], [[geo-content-optimization-tactics]], and added a staleness note to [[google-ai-optimization-guide]] (Google says the guide was updated; re-ingest pending). No conflicts.

## [2026-12-03] ingest | Google "Deeper insights into your Search generative AI and property group performance in Search Console"

Created [[google-search-generative-ai-insights-2026]]. Fed [[google-ai-search-visibility-measurement]]; updated [[controlling-ai-feature-inclusion]], [[seo-reporting]], [[aio-ctr-impact]], [[google-search-traffic-attribution]]. No conflicts.

## [2026-12-05] lint | Full-wiki lint: structure clean; timeline out of order, 67 source→page backlink gaps, 2 conflicts missing new Google evidence
Scope: 30 concepts, 36 playbooks, 127 sources.

Clean (no action needed):
- **Broken links**: none. The only unmatched targets are the
  `[[source-slug]]`/`[[concept-slug]]`/`[[wikilink]]` template
  placeholders in log.md and timeline.md.
- **Index coverage**: every page is listed in index.md.
- **Frontmatter**: `type`/`tags`/`updated` present on every concept and
  playbook; every source `origin:` resolves to a real raw file.
- **Concept ↔ playbook layering**: every playbook links up to a concept
  and every concept links down to a playbook. The 2026-09-04 gaps are
  all fixed.
- **AI crawler names**: consistent across pages after the 2026-12-03
  SEJ ingest. Deprecated `anthropic-ai`/`Claude-Web` are flagged as such
  wherever they appear.
- **Orphan**: only [[crawlingmondays-strategical-content-optimization]],
  still an intentional placeholder.

Findings (reported, not yet fixed):
1. **timeline.md is out of chronological order.** From the
   2026-07-01 Spotify entry onward, about 40 entries were appended in
   ingest order (dates jump between 2023-11 and 2026-12). Last
   re-sorted in the 2026-07-08 lint.
2. **67 source→page backlink gaps.** A source's "Updated" section names
   a concept or playbook, but that page never cites the source back.
   Usually the claim landed but credits a hub page instead of the
   source (e.g. [[google-identify-search-traffic]] →
   [[seo-reporting]], which cites [[google-search-traffic-attribution]]).
   Heaviest targets: [[generative-engine-optimization]] (11),
   [[geo-content-optimization-tactics]] (11), [[how-google-search-works]]
   (8), [[technical-seo-audit-checklist]] (6).
3. **New official evidence missing from two open conflicts.**
   [[google-ai-search-conversation-2026]] (2026-12-01) says SEO
   guidance still applies to AI Overviews/AI Mode. That belongs on the
   contradicted side of the "traditional SEO is obsolete" claim in
   [[generative-engine-optimization]], but is cited only above the
   section. The same source tells sites to be active on social/video
   and in web discussions. That is official support for the off-site
   lever in the ora conflict, which is duplicated across
   [[agentic-web-optimization]], [[agent-experience-ax]] and
   [[ai-visibility-correlation-factors]].
4. **Duplicated conflict sections**: the ora off-site-vs-own-site
   conflict appears on 3 pages and the three-surfaces conflict on 2.
   Their best guesses agree today but could drift.
5. **11 sources lack a usable `date_published`**: 4 omit the field
   ([[similarweb-how-to-be-the-brand-ai-recommends-2026]],
   [[similarweb-how-to-win-the-race-for-gen-ai-search-2026]],
   [[google-images-seo]], [[google-identify-search-traffic]]) and 7 leave
   it blank.
6. **Topics without their own concept page**: structured data/schema
   markup (13 pages), Reddit/community sources in AI answers (11 pages,
   43 mentions), canonicalization (15 pages).
7. **Unreferenced raw companions**: `raw/studies/gekhman-thinking-to-recall-2026.txt`
   and `raw/articles/dejan-textless-query-fanout-explainer-2026.html`
   are extra formats of sources whose `origin:` points at the
   PDF/markdown. Harmless.

## [2026-12-05] lint | Fixes applied: timeline re-sorted, 54 backlinks, conflict evidence, dates, 3 new concept pages
Applied findings 1, 2, 3, 5 and 6 from the lint pass above, with the
user's go-ahead. Finding 4 (duplicated conflict sections) left as-is.
- **Timeline**: all 120 entries re-sorted by event date. Content is
  unchanged (verified line-for-line).
- **Backlinks**: 54 of the 67 gaps were real. Each target page got a
  "Supporting sources" section citing the sources that fed it. The
  other 13 were false positives: the source only says that a *new* page
  it created links to the target, so the target took nothing from it.
- **Conflicts**: [[google-ai-search-conversation-2026]] added to the
  contradicted side of "traditional SEO is obsolete" in
  [[generative-engine-optimization]]. It was also added as directional
  support for off-site presence in the ora conflict on
  [[agentic-web-optimization]], [[agent-experience-ax]] and
  [[ai-visibility-correlation-factors]]. Neither conflict is resolved.
- **Dates**: `date_published: unknown` on 11 sources whose raw files
  carry no date.
- **New concepts**: [[structured-data-and-schema-markup]],
  [[reddit-and-community-sources-in-ai-search]], [[canonicalization]].
  Each pulls together existing wiki claims with their source citations,
  and each is linked in from its related pages and the index.
- **New issues found while writing them** (flagged on
  [[canonicalization]], not fixed):
  - [[robots-txt-audit-checklist]] says to disallow duplicates and
    pagination on small sites, which contradicts
    [[robots-txt-strategy]] and [[link-and-anchor-text-best-practices]].
  - [[xml-sitemap-optimization-checklist]]'s "remove self-referential
    canonicals" isn't in its source.
  - [[ai-visibility-four-layer-diagnostic]]'s "visible structured
    data" means lists and tables, not schema.

## [2026-12-05] conflict | Schema markup as an AI-citation lever — AirOps +6.5pp vs. Google "not required" / Semrush "no evidence"
Recorded on [[structured-data-and-schema-markup]]. On one side is
[[airops-fan-out-effect-2026]], an observational ChatGPT study. On the
other are [[google-ai-optimization-guide]] and
[[semrush-ai-search-strategy-4-layers]]. Current best guess: a
correlation-versus-causation gap. Implement schema for rich results and
entity clarity, and don't expect it to move AI citations by itself.
Unresolved.

## [2026-12-05] lint | Fixed the three page errors found while writing the new concept pages
- [[robots-txt-audit-checklist]]: the crawl-optimization items no longer
  say to disallow duplicates, parameter URLs or pagination. Duplicates
  are handled with canonicals and `noindex`, and pagination stays
  crawlable. The "large sites abundant / small sites constrained"
  sections were the wrong way round. They now say crawl budget matters
  at roughly 10,000+ pages ([[conductor-content-pruning]],
  [[ahrefs-enterprise-seo]]), and crawl blocking is limited to crawl
  traps on large sites. This makes the checklist consistent with
  [[robots-txt-strategy]], [[link-and-anchor-text-best-practices]] and
  [[canonicalization]].
- [[xml-sitemap-optimization-checklist]]: "remove self-referential
  canonicals" replaced with what [[oncrawl-xml-sitemap-optimization]]
  actually says: exclude URLs that redirect. Pages whose canonical
  points at themselves stay in the sitemap.
- [[ai-visibility-four-layer-diagnostic]]: "visible structured data
  (+21.60%)" now states it means lists and tables, not schema markup,
  per [[semrush-ai-search-strategy-4-layers]].
- [[canonicalization]]'s "Tensions" section became a record of these
  corrections.

## [2026-12-05] ingest | Prerender "How soon AI crawlers fetch new pages" (arXiv 2612.05157)

Saved PDF + text to `raw/studies/prerender-ai-crawlers-new-page-reach-2026.*`. Created [[prerender-ai-crawlers-new-page-reach-2026]], the concept [[ai-crawl-reach-and-refetch]] and the playbook [[getting-pages-into-ai-indexes]]. Updated [[ai-crawlers-and-user-agents]] (reach/refetch section), [[xml-sitemap-optimization-checklist]] (AI-crawler items), [[robots-txt-strategy]] (parameter URLs don't measurably raise AI reach). No conflicts. Vendor study (Prerender sells rendering); UA-only crawler identity; JS-framework customer sites.

## [2026-12-05] ingest | Prerender "Refetch times of AI crawlers" (arXiv 2612.02670)

Saved PDF + text to `raw/studies/prerender-ai-crawler-refetch-times-2026.*`. Created [[prerender-ai-crawler-refetch-times-2026]]; fed [[ai-crawl-reach-and-refetch]], [[getting-pages-into-ai-indexes]], [[ai-crawlers-and-user-agents]] (spoofing data point). Added refetch-lag context (not a new side) to the content-freshness conflict on [[ai-citation-landscape]]. No new conflicts.

## [2026-12-05] ingest | Elementera "Measuring AI Search Visibility for AEO and GEO" (arXiv 2611.36697)

Saved HTML + text (math kept as LaTeX) to `raw/studies/elementera-measuring-ai-search-visibility-2026.*`. Created [[elementera-measuring-ai-search-visibility-2026]] and the playbook [[ai-visibility-measurement-checklist]]. Updated [[ai-answer-volatility]] (draw noise vs real churn; core/fringe at both grains), [[ai-citation-landscape]] (caveat on cited÷retrieved rates; extra support in the top-10 conflict), [[seo-reporting]], [[google-ai-search-visibility-measurement]], and a later-challenge note on [[ahrefs-why-chatgpt-cites-pages-2026]]. Vendor authors (sell AI-visibility measurement); small illustrative panels.

## [2026-12-05] conflict | ChatGPT "cited ÷ retrieved" citation rates

[[ahrefs-why-chatgpt-cites-pages-2026]] reports ChatGPT cites ~50% of retrieved URLs with per-source-type rates; [[elementera-measuring-ai-search-visibility-2026]] found ChatGPT's exposed search_results nearly disjoint from cited sources (5 of 604) on a scraped capture path, so such ratios aren't conditional citation rates. Leaning: different capture paths; keep Ahrefs' directional findings, treat exact rates as path-specific. Unresolved; logged on [[ai-citation-landscape]].

## [2026-12-05] conflict | AI Overview citations vs Google top 10 (update)

New support for the contradicting side: [[elementera-measuring-ai-search-visibility-2026]] reports >50% of AIO-cited domains outside the organic top 10 on a non-branded US commercial panel, weakening the query-mix explanation for the gap with [[ahrefs-b2b-seo-statistics-2025]]'s 76%. Still unresolved; updated on [[ai-citation-landscape]].

## [2026-12-05] ingest | Aiso "From Prompt to Recommendation: A Fitted Stage Model of Brand Visibility in AI Search" (arXiv 2609.23162)

Saved HTML + text to `raw/studies/aiso-stage-model-brand-visibility-2026.*`. Created [[aiso-stage-model-brand-visibility-2026]] and the concept [[ai-visibility-stage-model]]. Updated [[query-fanout]] (search-trigger rate by intent), [[parametric-memory-vs-grounding]] (citation-free competitor mentions, history as prior), [[ai-citation-landscape]] (citation/mention gap; qualifier on ChatGPT semantic relevance; anecdotal support in the AIO-vs-top-10 conflict), [[listicles-in-ai-search]] (reconciled with the SEJ decoupling finding), [[ai-visibility-four-layer-diagnostic]], [[ai-visibility-measurement-checklist]]. Vendor CEO author; observational; some cohorts small.

## [2026-12-05] ingest | Baidu "From Ranked Documents to Reliable Contexts: An Answer-Oriented Context Construct Framework for AI Search" (arXiv 2609.23354v3)

Saved HTML + text to `raw/studies/baidu-answer-oriented-context-construction-2026.*`. Created [[baidu-answer-oriented-context-construction-2026]], the concept [[ai-search-context-construction]] and the playbook [[ai-context-readiness-checklist]]. Updated [[e-e-a-t-and-page-quality]] (Baidu's source-trust gate), [[geo-content-optimization-tactics]] (content time vs publish date; make original data corroborable), [[ai-citation-landscape]] (content-time context on the freshness conflict), [[parametric-memory-vs-grounding]] (repetition fools claim verification). One Chinese engine; gains vs internal baselines.

## [2026-12-05] ingest | Microsoft "Measuring User Success in Randomized Search Experiments: Interpreting Good Abandonment in Generative AI Search" (arXiv 2611.01582)

Saved PDF + text to `raw/studies/microsoft-good-abandonment-session-success-rate-2026.*`. Created [[microsoft-good-abandonment-session-success-rate-2026]] and the concept [[good-abandonment-and-search-success-metrics]]. Updated [[aio-ctr-impact]], [[seo-reporting]], [[search-intent-and-needs-met]], [[llm-as-judge-behavioral-grounding]]. No conflicts. Short paper; production counts confidential.

## [2026-12-05] conflict | Uncorroborated unique data and AI citation

[[similarweb-how-to-be-the-brand-ai-recommends-2026]] and [[growth-memo-why-most-original-data-never-gets-cited]] treat unique/original data as a citation driver; [[baidu-answer-oriented-context-construction-2026]]'s production pipeline filters documents with any unresolved (uncorroborated) answer-relevant claim. Leaning: engine-specific, and the two can coexist once data is independently repeated; hedge by pairing original data with third-party coverage. Unresolved; logged on [[ai-citation-landscape]].

## [2026-12-05] ingest | Chen, Wang, Chen, Koudas — "Generative Engine Optimization: How to Dominate AI Search" (arXiv 2509.08919)

Checked first: only cited in other raw papers' references, never ingested. Saved HTML + text to `raw/studies/chen-koudas-geo-dominate-ai-search-2025.*`. Created [[chen-koudas-geo-dominate-ai-search-2025]] and the concept [[ai-source-selection-biases]]. Updated [[ai-citation-landscape]] (Brand/Earned/Social mix by engine, intent and language; freshness context), [[reddit-and-community-sources-in-ai-search]], [[geo-content-optimization-tactics]] (multilingual earned authority; justification content; schema recommendation flagged as untested), [[digital-pr-strategy]], [[ai-answer-volatility]], [[generative-engine-optimization]]. 2025 API versions, ranking-style prompts, no significance tests.

## [2026-12-05] conflict | Perplexity/Gemini UGC share

[[brightedge-ai-search-same-brands-different-sources]] has UGC at 1.5% (Perplexity) and 0.2% (Gemini) of citations; [[chen-koudas-geo-dominate-ai-search-2025]] has Social at 17–24% (Perplexity, mostly YouTube) and 11–13% (Gemini) on product ranking prompts. Leaning: panel/period/API differences; both agree ChatGPT and Claude are most UGC-averse. Unresolved; logged on [[ai-citation-landscape]].

## [2026-12-05] ingest | Jin, Liu, Li, Malik, Zhang — "SourceBench: Can AI Answers Reference Quality Web Sources?" (arXiv 2602.16942)

Saved HTML + text to `raw/studies/sourcebench-ai-answer-source-quality-2026.*`. Created [[sourcebench-ai-answer-source-quality-2026]]. Updated [[e-e-a-t-and-page-quality]] (eight-rubric accountability section), [[ai-source-selection-biases]], [[ai-citation-landscape]] (AI-vs-Google overlap; freshness independence as context on the freshness conflict), [[geo-content-optimization-tactics]] checklist. Corresponding author affiliated with GenseeAI, which ranks well in the study; 100 queries.

## [2026-12-05] ingest | Smirnov — "Exploring LLM biases to manipulate AI search overview" (arXiv 2605.00012)

Saved HTML + text to `raw/studies/smirnov-llm-overview-bias-manipulation-2026.*`. Created [[smirnov-llm-overview-bias-manipulation-2026]]. Fed [[ai-source-selection-biases]] (comparative selection, length bias, URL weighting by model, context poisoning), [[geo-content-optimization-tactics]] ("Win the comparison, not an absolute score"), [[ai-answer-volatility]], [[ai-citation-landscape]]. Simplified snippet-only selection task with small GPT models; attack results anecdotal. No conflicts.

## [2026-12-05] ingest | Zhang et al. — "From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents" (arXiv 2612.02980)

Saved HTML + text to `raw/studies/isdow-coding-agent-procurement-integrity-2026.*`. Created [[isdow-coding-agent-procurement-integrity-2026]]. Updated [[ai-coding-agent-tool-selection]] (documentation-driven AWS default; tool-catalog metadata as a selection lever; new Conflicting Evidence section) and [[optimizing-for-coding-agent-recommendations]] (points 8–9). Python only, no Claude/Gemini in the main matrix, small agentic samples. Counter-GEO-Bench (arXiv 2609.02316) was reviewed in the same session but not ingested, at the user's request.

## [2026-12-05] conflict | Coding-agent parent-company affinity

[[amplifying-codex-vs-claude-code-picks-2026]] finds agents favor parent-company acquired tools/platforms (Statsig, Bun, Cloudflare/Vercel); [[isdow-coding-agent-procurement-integrity-2026]] finds Microsoft-affiliated GPT-4o routes 81% of commercial cloud picks to AWS and 4.9% to Azure. Leaning: category-dependent; a strong documentation prior swamps affiliation, which may act via agent products rather than base models. Unresolved; logged on [[ai-coding-agent-tool-selection]].

## [2026-12-15] ingest | Semrush — "Entity-based GEO strategy: Get AI to recognize your brand" (Zach Paruch, 2026-12-14)

Saved extracted text to `raw/articles/semrush-entity-based-geo-strategy.md`. Created [[semrush-entity-based-geo-strategy-2026]] and the playbook [[brand-entity-ai-audit-and-fixes]] (five prompt tests, scorecard, symptom → fix table, Wikidata rules, measurement). Updated [[brand-entity-seo-strategy]] (Wikidata self-creation caution, link to the audit), [[structured-data-and-schema-markup]] (2/14 `sameAs`→Wikidata stat; added as another "contradicted by" voice on the schema-raises-AI-citations conflict, best guess unchanged), [[ai-visibility-four-layer-diagnostic]] (Clarity step), [[ai-answer-volatility]] (same-day shifts), [[entity-oriented-search-fundamentals]] (recognition/retrieval/recommendation framing). Vendor content with small hand-run tests; the Hive recognition rank is stated inconsistently in the article (6th of 7 vs. 4th of 5). No new conflicts.
