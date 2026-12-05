---
type: concept
tags: [seo]
updated: 2026-12-05
---

# Canonicalization

Canonicalization is how a search engine picks one representative URL
from a cluster of duplicate or near-duplicate pages, and how a site
tells it which one to pick. It happens at Google's indexing stage, which
groups duplicates, chooses a canonical, and collects signals for that
version ([[how-google-search-works]]). The wiki mentions canonicals on
15 pages, and this page brings those mentions together.

## How Google chooses

- **It's a decision from several signals, not a command.** Google
  weighs canonical tags, internal links, redirects and sitemap inclusion
  together. Use the URL Inspection tool to see which URL it actually
  chose ([[ahrefs-beginner-guide-technical-seo]]).
- **Canonicalize to prevent problems, not only to fix them.** Add
  canonical tags where duplicates arise naturally: session IDs, filter
  parameters, syndication ([[google-search-fundamentals-get-started]],
  in [[technical-seo-audit-checklist]]).
- **Consolidate protocol and host variants.** 301-redirect http/https
  and www/non-www to one preferred HTTPS version
  ([[technical-seo-audit-checklist]]).

## Keep the signals agreeing

The practical rule behind most of the playbook advice is to make every
signal point at the same URL:

- **Sitemaps list canonical URLs only.** Leave out URLs that redirect or
  canonicalize elsewhere ([[oncrawl-xml-sitemap-optimization]], in
  [[xml-sitemap-optimization-checklist]]).
- **Internal links point at the canonical.** Send every internal link
  for an entity, including links from synonyms and aliases, to one
  canonical page. Resolve cannibalizing pages by merging, adding a
  canonical tag, or 301-redirecting ([[inlinks-entity-based-seo-guide]],
  in [[entity-based-seo-implementation]];
  [[keyword-mapping-and-cannibalization]]).
- **Paginated pages self-canonicalize.** Never point page 2 at page 1,
  because their content differs ([[ahrefs-internal-links-for-seo]], in
  [[link-and-anchor-text-best-practices]]).
- **Don't block the canonical in robots.txt.** If duplicates differ only
  by a trailing slash, the canonical version must stay crawlable
  ([[robots-txt-audit-checklist]]).
- **Duplicate formats point at their parent.** Canonicalize duplicate
  PDFs to their parent HTML page so the two don't compete
  ([[conductor-content-pruning]], in [[content-pruning-playbook]]).

## Robots.txt and canonicals interact

A URL blocked in robots.txt is never fetched, so Google can't see its
canonical tag or `noindex` ([[google-robots-txt-intro]],
[[ahrefs-robots-txt-guide]], in [[robots-txt-strategy]]). Blocking a
duplicate therefore removes the signal that would have consolidated it
into the canonical. Use robots.txt to manage crawling, and canonicals or
`noindex` to manage indexing.

## AI search

Canonicals are one of the discoverability checks in
[[ai-visibility-four-layer-diagnostic]]. [[geo-content-optimization-tactics]]
asks whether a clear canonical exists so Google doesn't pick the wrong
page or split signals across duplicates. No ingested source measures
canonicalization's effect on AI citation directly.

## Corrections made in the 2026-12-05 lint

Two pages had contradicted this guidance. Both were fixed on 2026-12-05:

- [[robots-txt-audit-checklist]] used to say "block all duplicates,
  parameter pages" and pagination, and treated *small* sites as the
  crawl-budget-constrained case. It now handles duplicates with
  canonicals and `noindex`, keeps pagination crawlable, and limits crawl
  blocking to crawl traps on large sites. Crawl budget matters at
  roughly 10,000+ pages ([[conductor-content-pruning]],
  [[ahrefs-enterprise-seo]]).
- [[xml-sitemap-optimization-checklist]] used to say "remove
  self-referential canonicals", which its source never said. It now
  matches [[oncrawl-xml-sitemap-optimization]]: exclude URLs that
  redirect or canonicalize elsewhere, and keep pages whose canonical
  points at themselves.

## See also

- [[how-google-search-works]]: where canonicalization sits in indexing.
- [[technical-seo-audit-checklist]]: canonical and redirect audit items.
- [[structured-data-and-schema-markup]]: the other signal that states
  which entity a page represents.
- [[keyword-mapping-and-cannibalization]]: deciding which page should
  own a query before canonicalizing.
