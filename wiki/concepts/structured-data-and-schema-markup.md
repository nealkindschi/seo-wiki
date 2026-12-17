---
type: concept
tags: [seo, aeo]
updated: 2026-12-15
---

# Structured Data and Schema Markup

Structured data is machine-readable markup, usually schema.org
vocabulary in JSON-LD, that states what a page is and which entities it
covers. In this wiki it serves three purposes that are easy to confuse:

1. **Rich-result eligibility in Google Search.** This is the established,
   official use.
2. **Entity clarity.** `Organization`, `about`, and `sameAs` tie a page or
   brand to a known entity in the Knowledge Graph.
3. **AI-answer and agent visibility.** This is the contested one; see
   Conflicting Evidence below.

This page pulls together guidance that was spread across 13 pages. The
how-to steps stay in the playbooks linked below.

## What the wiki's sources agree on

- **Classic ranking: weak correlation.** Schema correlates very little
  with rankings, and markup used to manipulate rankings risks a penalty
  ([[semrush-ranking-factors-study-2024]], via
  [[traditional-seo-ranking-factors]] and [[classic-seo-ranking-factors]]).
  Author/Person schema is weak on its own; the experience behind it is
  what quality raters assess ([[e-e-a-t-and-page-quality]]).
- **Rich results and appearance: real value.** Google frames schema as
  not required for ranking but useful for rich results, cards and CTR
  ([[google-search-fundamentals-get-started]], in
  [[technical-seo-audit-checklist]] section 4). Type-specific markup
  (recipe, product, article) can make images eligible for Google
  Images badges, and `primaryImageOfPage` or `og:image` declares a
  page's preferred image ([[google-images-seo]], in
  [[image-seo-checklist]]).
- **FAQ rich results are restricted.** Google limited them to
  authoritative government and health sites in August 2023 (general
  knowledge recorded in [[glossary-pages-for-seo]], not from an
  ingested source). FAQPage markup can still describe content, but
  don't build a page around earning the rich result.
- **Entity markup does entity work.** `about` with `sameAs` links to
  Wikipedia/Wikidata states which entities a page covers
  ([[inlinks-entity-based-seo-guide]], in
  [[entity-based-seo-implementation]]). `Organization` JSON-LD with `@id`,
  `logo` and a complete `sameAs` list consolidates a brand into one
  recognized entity ([[sel-brand-entity-seo-5-step-framework]] and
  [[iloveseo-brand-seo-and-ai]], in [[brand-entity-seo-strategy]]). See
  [[entity-oriented-search-fundamentals]] for why this matters to
  retrieval.
- **The Wikidata `sameAs` link is the most-skipped piece.** In a
  14-brand project-management audit, 10 had homepage `Organization`
  schema and 11 had a Wikidata item, but only 2 linked the item from
  `sameAs`; one still linked to Google+
  ([[semrush-entity-based-geo-strategy-2026]], in
  [[brand-entity-ai-audit-and-fixes]]).
- **Mark up what the page already says.** Footer contact data
  ([[footer-optimization]]), glossary terms as `DefinedTerm`
  ([[glossary-page-build-checklist]]), and product price/availability for
  agents ([[semrush-optimize-for-agentic-web]], in
  [[optimizing-for-the-agentic-web]]) all repeat visible content in
  machine-readable form. None of them add claims the page doesn't make.

## A naming trap: "visible structured data"

[[ai-visibility-four-layer-diagnostic]] reports that cited pages beat
top-20 pages on "visible structured data (+21.60%)". The underlying
source, [[semrush-ai-search-strategy-4-layers]], specifies this means
lists and tables, **not schema**. Don't cite that figure as evidence for
JSON-LD. (The diagnostic page was reworded on 2026-12-05 to
say so.)

## Conflicting Evidence

- **Claim**: JSON-LD schema markup raises the chance of being cited in
  AI answers.
  - Supported by: [[airops-fan-out-effect-2026]] (2026-04-13). Across
    16,851 queries and 353,799 pages in ChatGPT, pages with schema were
    cited 6.5 percentage points more often. MedicalWebPage (47%),
    BreadcrumbList (46.2%) and FAQPage (45.6%) were the strongest types.
    This is recorded in [[geo-content-optimization-tactics]] as "Add
    JSON-LD schema markup".
  - Contradicted by: [[google-ai-optimization-guide]] (2026-06-29).
    Google's official position is that structured data is "not
    required" for AI Overviews or AI Mode, and it lists obsessing over
    structured data among things not to do for AI. It still recommends
    schema for general SEO.
  - Contradicted by: [[semrush-ai-search-strategy-4-layers]]
    (2026-10-23). It names "treating schema or llms.txt as citation
    switches" as a mistake and says there is no published evidence they
    raise citations.
  - Contradicted by: [[semrush-entity-based-geo-strategy-2026]]
    (2026-12-14), same vendor and the same kind of assertion: schema
    removes ambiguity about who a brand is, but "won't get you into
    ChatGPT's answers"; recommendations depend more on consistent
    third-party sources. No counter-data; it doesn't change the leaning
    below.
- **Current best guess**: mostly a correlation-versus-causation gap, not
  a direct clash. AirOps reports an observational difference. Sites that
  add schema tend to be better maintained in other ways, and AirOps
  doesn't control for that. Google speaks only for its own surfaces, and
  Semrush asserts an absence of causal evidence rather than presenting
  counter-data. Neither side has run a controlled test. Practical
  leaning: implement schema that is accurate and justified by rich
  results and entity clarity, and don't expect it to move AI citations
  by itself. Flagged as **unresolved** until someone publishes a
  controlled before/after test.

## Inferences not yet tested

[[ai-mode-response-markup]] infers that AI Mode's rich cards depend on
the engine being able to type an entity and read its attributes, which
clean structured data and product feeds would support
([[dejan-ai-mode-tags-2026]]). This is unverified.

## See also

- [[technical-seo-audit-checklist]]: schema audit, common types, the
  Rich Results Test.
- [[entity-based-seo-implementation]]: `about`/`sameAs` JSON-LD examples.
- [[brand-entity-seo-strategy]]: `Organization` schema checklist.
- [[controlling-ai-feature-inclusion]]: the opt-out side of AI features.
- [[canonicalization]]: the other signal that decides which URL
  represents an entity or page.
