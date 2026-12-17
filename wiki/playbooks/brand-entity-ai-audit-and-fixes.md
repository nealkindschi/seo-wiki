---
type: playbook
tags: [aeo, seo]
updated: 2026-12-15
---

# Brand Entity AI Audit and Fixes

**Why / when to use this:** when you need to know what ChatGPT, Gemini
and Google AI Mode believe about your brand, and fix the parts they get
wrong or leave out. Use it especially when the brand name is a common
word or is shared with other entities, after a rebrand or repositioning,
or when branded answers look fine but you never appear in "best
[category]" answers. Source: [[semrush-entity-based-geo-strategy-2026]]
(vendor content; small hand-run tests, so treat it as a method rather
than evidence). This is the AI-answer audit that sits alongside the
Knowledge Graph build in [[brand-entity-seo-strategy]]. It is the
Clarity layer of [[ai-visibility-four-layer-diagnostic]].

## The three stages to diagnose

| Stage | Question | Fails when |
|---|---|---|
| Recognition | Does AI pick your brand out from same-name entities? | Common-word or shared names; weak identity signals |
| Retrieval | Does it pull the right facts? | Stale or conflicting facts on your site or third-party pages |
| Recommendation | Does it include you in unbranded category answers? | Too few independent sources tie you to the category |

The stage that breaks tells you which fix to start with. For the
underlying mechanics of recognition, see entity linking and
disambiguation in [[entity-oriented-search-fundamentals]].

## Step 1: Run five prompt tests

Run them on the platforms your buyers use; ChatGPT, Gemini and Google AI
Mode are a reasonable base.

| # | Test | Template |
|---|---|---|
| 1 | Brand recognition | "What is [Brand]?" |
| 2 | Disambiguation | "What does [Brand], the [category] company, do, and how is it different from other companies called [Brand]?" |
| 3 | Factual accuracy | "Who founded [Brand] ([domain]), where is it headquartered, and how much does it cost?" |
| 4 | Entity relationships | "What does [Brand] integrate with, who are its main competitors, and which companies or investors is it connected to?" |
| 5 | Category inclusion | "What are the best [category] tools for [audience]?" |

- Use a **fresh session** for every prompt (e.g. a temporary chat) so
  memory and earlier turns don't skew answers.
- Run **several audience variants of test 5**; category answers vary
  more than branded ones.
- Rerun on a schedule. Answers shift even within a day (see
  [[ai-answer-volatility]] for noise-floor guidance: run each prompt at
  least twice).

## Step 2: Score the answers

Score each answer as **correct / partially correct / wrong / missing**,
per platform. Keep two extra columns:

- **What was wrong**: the specific fact (old product name, missing
  co-founder, no current pricing, wrong rank among same-name entities).
- **Sources cited**: the domains each platform cited. This tells you
  which page to fix or pitch.

Don't stop at branded tests. In the source's example, Hive's branded
answers were mostly correct while all three platforms left it out of the
category answer.

At scale, a prompt-tracking tool tells a one-off error from a pattern.
The source maps Semrush reports to the stages: category associations →
recognition/recommendation, AI feature descriptions → retrieval, cited
domains for branded prompts → which sources drive the narrative.

## Step 3: Match the symptom to a fix

| What the audit found | Likely cause | Start with |
|---|---|---|
| AI confuses you with another entity | Weak identity signals | Structured data (B), Wikidata (C) |
| AI repeats old or conflicting facts | Descriptions differ across site and profiles | Entity fact sheet (A), third-party profiles (D) |
| AI gets contact details wrong | Conflicting listings | NAP consistency (E) |
| One source keeps feeding wrong details | An outdated third-party page | Third-party mentions/corrections (F) |
| AI leaves you out of category answers | Too few trusted sources tie you to the category | Third-party mentions (F), category content (G) |

### A. Write one entity fact sheet and reuse it everywhere

Fields: name and variants, one-sentence description, category, founding
year and place, founders and key people, products. Check the homepage,
about page, product pages and every external profile against it.
This is the same idea as the "source of truth" in
[[ai-visibility-four-layer-diagnostic]] and the semantic-triple bio in
[[brand-entity-seo-strategy]].

- **Repositioning causes drift.** When the product or category label
  changes, third-party descriptions don't change with it. In the
  source's 14-brand audit, Teamwork.com's homepage said "AI-powered PSA
  software" while its Wikidata item still said "project management
  software".
- **Find leftovers with search operators**:
  `"[old description]" -site:yourdomain.com` for third-party pages,
  `site:yourdomain.com "[old description]"` for your own.

### B. Structured data with `sameAs`

- `Organization` on the homepage, `Product` or `SoftwareApplication` on
  product pages, `Person` on leadership bios. Connect them with `@id`
  references (`founder`, `worksFor`, `publisher`).
- `sameAs` lists the profiles that refer to the same entity: LinkedIn,
  social, review-site listings and **your Wikidata item**. In the
  source's audit, 11 of 14 brands had a Wikidata item but only 2 linked
  it from `sameAs`.
- Remove dead `sameAs` targets (one audited brand still linked to
  Google+, shut down in 2019) and validate the markup.
- Keep expectations bounded: schema reduces ambiguity, but it does not
  by itself earn AI recommendations. See the open conflict on
  [[structured-data-and-schema-markup]].

### C. Wikidata (and when Wikipedia is realistic)

- Search for your item **and for duplicates** (Notion has two items with
  different official websites).
- **Don't create an item for your own brand.** Wikidata discourages it
  and self-created items tend to be deleted; wait for independent
  recognition.
- Disclose your affiliation on your user page. Paid editors (agencies,
  contractors) are required to disclose.
- Fix clear errors in properties such as official website (P856),
  inception (P571) and headquarters (P159), **citing independent
  references** (news, industry databases), not your own site. Raise
  debatable changes on the item's discussion page.
- Wikipedia needs significant coverage in multiple independent, reliable
  sources, and its conflict-of-interest rules discourage employees from
  editing. Until you have that coverage, put the time into D and F.

### D. Align third-party profiles

These can carry more weight than your own site because they read as
independent. Priority order: profiles that already show up in the cited
sources from Step 2, then LinkedIn (description, industry, HQ),
Crunchbase and company databases (founders, founding date, funding), G2
/ Capterra (category, description, pricing), directories and
marketplaces (category, integrations), social bios. Claim profiles you
don't control; use publisher correction processes where you can't edit
directly.

### E. NAP consistency

Use the identical name, address and phone everywhere (website, Google
Business Profile, directories). Small variants ("Suite 400" vs. "Ste.
400") create competing records. For multi-location businesses, give each
location its own page with `LocalBusiness` schema, keep one master
record per location, and remove duplicate listings after moves or
rebrands. Online-only businesses still need consistent company name, HQ
city and contact details. Footer NAP guidance:
[[footer-optimization]].

### F. Earn (or correct) mentions on pages AI already cites

- Track "best [category] for [audience]" prompts and list the pages
  cited across many prompts that mention competitors but not you. Those
  are your outreach targets.
- Match the tactic to the page type: pitch listicles for inclusion (see
  [[listicles-in-ai-search]]), ask customers for reviews on the cited
  review sites, contribute genuinely to cited forum threads (see
  [[reddit-and-community-sources-in-ai-search]]).
- For pages that publish outdated facts, send the publisher your fact
  sheet and ask for an update.
- Fixing your own site improves branded answers; category inclusion
  takes consistent mentions on the third-party pages AI already cites.
  This matches [[ai-visibility-correlation-factors]] and the
  distribution point in [[ai-visibility-stage-model]].

### G. Category content that names the entity

Build a topic cluster ([[topic-cluster-strategy]]) that repeatedly ties
the brand to the category:

- Name the entity explicitly ("Hive's proofing feature lets marketing
  teams approve creative assets", not "our tool helps you approve
  assets").
- Use the fact sheet's category language consistently; don't call
  yourself a "work OS" on one page and a "collaboration hub" on the next.
- Link product, use-case and comparison pages to each other so the
  relationships show in site structure (see
  [[entity-based-seo-implementation]]).

## Step 4: Measure

Rerun the same prompts on a fixed schedule (monthly is the source's
suggestion) and track:

- **Descriptions**: do answers now match the fact sheet?
- **Sentiment**: is favorable sentiment rising?
- **Category inclusion**: do you appear in more unbranded prompts?

Expect **weeks to months**. Platforms that retrieve live web results
can reflect changes faster than facts held in training data (see
[[parametric-memory-vs-grounding]]). The source's case studies
(vendor-reported, no methodology): rtCamp's favorable sentiment went
from 73% to 100% within a month after a Trust Center, publicized
certifications and more reviews. WorkLounge's sentiment score went from
67 to 82 over five months after rewriting 90 pages, adding schema and
updating its GBP, and its AIO visibility roughly doubled. For broader
measurement design, see [[ai-visibility-measurement-checklist]].

## Common mistakes

- Different descriptions on different pages and profiles, which splits
  category signals.
- Old addresses and phone numbers left live.
- Invalid schema or dead `sameAs` links.
- Chasing a Wikipedia article before independent coverage exists.
- Testing only branded prompts.

## Checklist

- [ ] Five tests run on each target platform, fresh session per prompt, several test-5 audience variants
- [ ] Scorecard with "what was wrong" and "sources cited" columns
- [ ] Failing stage identified (recognition / retrieval / recommendation)
- [ ] Entity fact sheet written; site and profiles checked against it
- [ ] Old taglines/category labels found with search operators and updated
- [ ] `Organization`/`Product`/`Person` schema with `@id` links and a live `sameAs` list including Wikidata
- [ ] Wikidata item (if one exists) checked for errors and duplicates, edited with disclosure and independent references
- [ ] Third-party profiles aligned, starting with those already cited
- [ ] NAP identical everywhere; duplicate listings removed
- [ ] Outreach list of cited category pages that mention competitors but not you
- [ ] Category cluster uses explicit entity names and consistent category language
- [ ] Same prompts re-run on a schedule; descriptions, sentiment and category inclusion tracked

## See also

- [[brand-entity-seo-strategy]], [[ai-visibility-four-layer-diagnostic]],
  [[structured-data-and-schema-markup]],
  [[entity-oriented-search-fundamentals]],
  [[generative-engine-optimization]].
