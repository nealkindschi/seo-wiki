---
type: playbook
tags: [aeo, seo]
updated: 2026-12-05
---

# AI Context Readiness Checklist

**Why / when to use this:** when a page gets retrieved by AI search but
doesn't seem to shape the answer, or before publishing a page meant
to be used as AI evidence. Each item maps to a check in Baidu's
published AI Search pipeline
([[baidu-answer-oriented-context-construction-2026]], explained in
[[ai-search-context-construction]]). That is one engine. Items marked
*(corroborated)* line up with findings on other engines elsewhere in
this wiki; the rest are reasoned from Baidu's design.

## 1. Answer Support: does the page contribute information?

- [ ] The page gives the **facts behind the conclusion** (numbers,
      conditions, steps, reasons), not just the conclusion.
- [ ] It supplies **premises a model needs to derive the answer**:
      definitions, conversion rules, eligibility conditions,
      calculation inputs. Ask which missing step a user's question
      needs and whether you provide it.
- [ ] Answer-bearing sentences make sense on their own when extracted
      *(corroborated: [[grounding-snippets]],
      [[geo-content-optimization-tactics]])*.

## 2. Source trust: is this source qualified for this query?

- [ ] The site or author is **visibly specialized in the query's
      domain**. A generalist individual blog is the weakest case.
- [ ] Author identity and credentials are verifiable, with a
      consistent publishing history on the topic.
- [ ] For official-information queries (rules, regulations, deadlines),
      link to or quote the official source, because some engines admit
      only official sources.
- [ ] Organization sites: keep entity information consistent so the
      site can be recognized as an enterprise source *(see
      [[entity-based-seo-implementation]])*.

## 3. Temporal trust: is the content still valid?

- [ ] State **when the information applies**: "effective from", "as
      of", version numbers, the policy year. A publish date alone is
      not enough.
- [ ] When a fact changes, **change the content**, not just the date.
      An engine that checks content time will see through date-bumping.
- [ ] Mark superseded information as superseded instead of leaving it
      unlabelled.
- [ ] An older page that is still accurate can stay; don't churn URLs
      to look fresh.

## 4. Information trust: can the claims be corroborated?

- [ ] Key factual claims are **checkable against independent sources**:
      cite them and link raw data.
- [ ] For original data, show the methodology, and **seek independent
      third-party coverage** so the claim can be verified elsewhere.
      Baidu's checker fails documents whose answer-relevant claims are
      unresolved. See the conflict on [[ai-citation-landscape]] about
      uncorroborated unique data.
- [ ] No claims that contradict authoritative sources unless the
      evidence for your position is explicit.

## 5. Context Organization: does the page survive extraction and merging?

- [ ] **Add something other retrieved pages don't.** Duplicate
      information gets merged away, while distinct conditions, edge
      cases and complementary facts stay separate *(corroborated:
      information-gain findings in [[ai-citation-landscape]])*.
- [ ] Keep entity, version, date and location qualifiers attached
      to the facts they qualify, so merging doesn't strip them.
- [ ] Simplify complex tables or add a prose summary of what they
      show.
- [ ] Group content by answer aspect with clear headings, so a
      partial extract stays usable.

## Related

- [[geo-diagnostic-checklist]]: page-level citation triage.
- [[ai-visibility-stage-model]]: whether exposure or selection is the
  bottleneck before you work on the page.
- [[e-e-a-t-and-page-quality]]
