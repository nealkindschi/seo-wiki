---
type: playbook
tags: [seo, aeo]
updated: 2026-12-05
---

# Measuring Visibility in Google's AI Search Features (Search Console)

**Why/when to use this:** use when you want first-party numbers on how
your site and social channels show up in AI Overviews, AI Mode and
Discover's AI features, and to pick what to write or fix next. Based on
[[google-search-generative-ai-insights-2026]] and
[[google-ai-search-conversation-2026]] (both 2026-12-01). Some of this
is still rolling out.

## What Search Console reports

| Report | What you get |
|---|---|
| Generative AI performance (Search results; Discover) | Clicks, impressions, average CTR, sliceable by dimension |
| Insights → "Generative AI features" card | Top, trending-up and trending-down query groups; impressions and impression share per group |
| Platform properties (YouTube, Instagram, TikTok, X) | The same generative AI reports for linked accounts; query groups follow with the Insights rollout |
| Property groups | One overview across a brand's web and platform properties: total clicks and impressions (Search, Discover, News) plus a generative AI breakdown by property |
| Multimodal reporting (September 2026) | Which pages benefit from image, voice and video searches ([announcement](https://developers.google.com/search/blog/2026/09/web-multimodal-in-sc), not ingested) |

**Impression share** is the percentage of generative AI responses for a
query group that included at least one link to your property. It
appears in five bands (0-20% up to 80-100%) and only for groups with
more than 100 impressions. Individual queries are not shown.

## Checklist

- [ ] Record a baseline: AI clicks, impressions and CTR by page.
- [ ] List query groups where you already earn impressions and share;
      protect those pages.
- [ ] Find important groups with a low share band, and expected topics
      that are missing from the groups.
- [ ] Fill gaps with non-commodity content showing first-hand expertise
      or testing (Google's example: a shoe retailer's own tests on
      concrete, dirt and clay).
- [ ] Add original images and video where a searcher might photograph or
      film the problem.
- [ ] Link social and video accounts as platform properties
      ([setup guide](https://developers.google.com/search/docs/monitor-debug/analyze-social-video-content)),
      then check the property group.
- [ ] Compare AI CTR with your own history before using third-party
      benchmarks ([[aio-ctr-impact]]).
- [ ] Report trends over a window, not single snapshots
      ([[ai-answer-volatility]]).

## Audience-loyalty features

- **Favorites** merges Preferred Sources and Discover Follows. For
  people who favorited you, your content is more likely to appear as a
  supporting link with a "Favorite" badge in AI Mode and AI Overviews.
  Add a Favorite button
  ([docs](https://developers.google.com/search/docs/appearance/favorites)).
- **Search profile**: claim and customize it to gather your accounts,
  videos, sites and posts
  ([help](https://support.google.com/websearch/answer/16904498)).
- **Connected Apps Platform**: if you have an app, look at making it
  connectable.

## Limits of these numbers

(Wiki inferences, not source claims.)

- Google surfaces only. They say nothing about ChatGPT, Claude or
  Perplexity.
- Impression share counts responses with a **link** to you; an unlinked
  brand mention wouldn't count. Don't equate it with third-party
  "share of voice".
- Analytics referrers still can't tell AI-feature clicks from other
  Google clicks ([[google-search-traffic-attribution]]).

## See also

- [[generative-engine-optimization]] — the parent concept.
- [[geo-content-optimization-tactics]] — what to change once you find a
  gap.
- [[controlling-ai-feature-inclusion]] — the opposite goal.
- [[seo-reporting]] — where these metrics get reported.
- [[ai-visibility-measurement-checklist]] — for third-party citation
  tracking outside Search Console (runs per check, noise floor,
  reporting fields).
