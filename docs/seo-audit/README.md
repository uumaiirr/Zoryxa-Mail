# SEO Audit — mapleleafwindowfilm.com

**Client:** Maple Leaf Window Film Inc.
**Market:** London, Ontario, Canada (+ Southwestern Ontario)
**Audit date:** 15 August 2026
**Scope:** Keyword research · On-page SEO · Technical SEO · Local SEO (primary focus) · Off-page SEO

---

## Contents

| # | Document | What it covers |
|---|---|---|
| 1 | [01-keyword-research.md](./01-keyword-research.md) | 10 keyword clusters, intent/priority scoring, keyword→page map, gap analysis |
| 2 | [02-on-page-seo.md](./02-on-page-seo.md) | Title/meta rewrites for every live page, heading structure, content depth, internal linking, site architecture |
| 3 | [03-technical-seo.md](./03-technical-seo.md) | Crawl, index, speed, mobile, schema, and the checks to run |
| 4 | [04-local-seo.md](./04-local-seo.md) | **Primary focus.** GBP, NAP, reviews, citations, local landing pages, local schema, map-pack strategy |
| 5 | [05-off-page-seo.md](./05-off-page-seo.md) | Link acquisition plan, industry/trade opportunities, social, competitor link gap |
| 6 | [06-action-plan.md](./06-action-plan.md) | Prioritised 90-day roadmap, effort/impact scoring, KPIs |
| 7 | [07-verification-checklist.md](./07-verification-checklist.md) | Items requiring direct site/GBP access, with exact pass/fail criteria |

---

## Important note on methodology and data confidence

The audit environment could **not fetch mapleleafwindowfilm.com directly** — outbound requests to the domain were refused by the network egress policy in use for this session (HTTP 403 at the proxy, for both the HTTP client and the page-fetch tool). The same applies to `reviews.birdeye.com`.

Everything in this audit is therefore derived from:

- **Search-engine index data** — indexed URLs, live title tags, and content snippets served in search results
- **SERP analysis** — who actually ranks for the target terms in this market, and where Maple Leaf does or does not appear
- **Third-party business data** — NAP, review counts, and category assignments as they appear off-site
- **Competitor research** — the London, ON window film landscape

Findings are labelled throughout:

| Label | Meaning |
|---|---|
| **[VERIFIED]** | Confirmed from live index/SERP data. Act on it. |
| **[INFERRED]** | Strong signal from indirect evidence. Confirm, then act. |
| **[CHECK]** | Cannot be determined without direct access. Doc 07 gives exact pass/fail criteria. |

The keyword research, local SEO strategy, off-page plan, and action plan are unaffected by this limitation — they depend on market and business context, both of which were fully recoverable. The sections most affected are page speed, Core Web Vitals, image optimisation, schema presence, and internal link counts. Those are consolidated into **doc 07** so they can be cleared in a single 30-minute pass once someone has browser or Search Console access.

---

## Business profile (as it appears publicly)

| Field | Value | Source |
|---|---|---|
| Legal name | Maple Leaf Window Film Inc. | Site title tags **[VERIFIED]** |
| Address | 754 Kipps Ln, Unit 805, London, ON N5Y 4V3, Canada | Third-party listings **[VERIFIED]** |
| Phone | 226-503-6102 | Site + third-party listings **[VERIFIED]** |
| Instagram | [@maple_leaf_window_film](https://www.instagram.com/maple_leaf_window_film/) | **[VERIFIED]** |
| Reviews (Birdeye) | 15 | **[VERIFIED]** |
| Positioning copy | "Canada's premier window film business" / "leading provider of window film solutions based in London, Ontario" | Indexed page content **[VERIFIED]** |

**Live pages discovered in the index [VERIFIED]:**

```
/                              Home - Maple Leaf Window Film Inc.
/about/                        About - Maple Leaf Window Film Inc.
/services/                     Services - Maple Leaf Window Film Inc.
/anti-graffiti-window-films/   Anti-Graffiti Window Films - Maple Leaf Window Film Inc.
/custom-printed-plotted-film/  Custom Printed & Plotted Film - Maple Leaf Window Film Inc.
/blinds/                       Blinds - Maple Leaf Window Film Inc.
```

**Services offered [VERIFIED]:** energy-saving film · security & safety film · solar/heat-control film · privacy film · decorative film · anti-graffiti film · custom printed & plotted film · window blinds

---

## Executive summary

Maple Leaf Window Film has the two things that are hardest to manufacture: a **real physical location in the target market** and a **genuinely broad, high-margin service mix** that spans commercial and residential film. What it does not have is a website that tells a search engine either of those things.

The single defining problem is this: **the site is written as if it serves Canada, and it is indexed as if it serves nowhere in particular.** The homepage positions the company as "Canada's premier window film business." The title tags are the CMS defaults — `Home - `, `About - `, `Services - `. Not one indexed page title contains the words "London" or "Ontario". As a result, the business is effectively invisible for the commercial-intent local searches that should be its entire pipeline.

This is not a theory. It was tested directly:

> Searching **"commercial window film installation London Ontario frosted privacy office glass"** returns **zero** Maple Leaf results. The page-one results are dominated by `londonwindowfilm.co.uk` — a **London, United Kingdom** company — plus Toronto/GTA firms 190 km away. **[VERIFIED]**
>
> Searching **"anti-graffiti window film London Ontario storefront protection"** also returns **zero** Maple Leaf results, despite the company operating a dedicated `/anti-graffiti-window-films/` page. Page one is again UK and GTA companies. **[VERIFIED]**

A business with a physical address on Kipps Lane is losing its own city's search results to a company in a different country, on a different continent, because nothing on the page disambiguates *which London*. That is the whole audit in one sentence, and it is also the good news: the fix is cheap, fast, and almost entirely within the client's control.

### Overall scoring

| Area | Score | Assessment |
|---|---|---|
| Keyword targeting | **2 / 10** | No geo-modified targeting anywhere. Service pages exist but target generic head terms they cannot win. |
| On-page SEO | **3 / 10** | Clean URLs and a sensible page set, undermined by default title tags and a single bundled `/services/` page. |
| Technical SEO | **[CHECK]** | HTTPS and indexability confirmed. Speed, schema, and CWV need direct access — see doc 07. |
| **Local SEO** | **2.5 / 10** | The critical gap. No geo signals on-site, no city pages, no confirmed local schema, thin citation profile, low review volume, and a likely category misclassification. |
| Off-page SEO | **3 / 10** | Instagram is active. No evidence of manufacturer, trade-association, or local-business links — all of which are available and largely free. |
| Content depth | **2 / 10** | Roughly six pages, no blog, no case studies, no project gallery pages, no FAQ. Nothing to rank for research-stage queries or to earn links. |

**Composite: 2.6 / 10** — early-stage. Low current visibility, but an unusually high ceiling because none of the blockers are structural or expensive.

### The ten highest-impact actions, in order

Each is expanded in [06-action-plan.md](./06-action-plan.md).

| # | Action | Effort | Impact | Doc |
|---|---|---|---|---|
| 1 | Rewrite all title tags and meta descriptions with London/Ontario geo modifiers | 2 h | **Very high** | [02](./02-on-page-seo.md) |
| 2 | Claim, verify and fully optimise the Google Business Profile — **confirm the primary category first** | 4 h | **Very high** | [04](./04-local-seo.md) |
| 3 | Add `LocalBusiness` JSON-LD with real NAP, geo, hours and `areaServed` | 2 h | **Very high** | [04](./04-local-seo.md) |
| 4 | Split `/services/` into one page per service — 5 new pages | 12 h | **Very high** | [02](./02-on-page-seo.md) |
| 5 | Launch a structured review-generation programme (target: 15 → 50 Google reviews) | Ongoing | **Very high** | [04](./04-local-seo.md) |
| 6 | Build the core Canadian citation set with exact-match NAP | 6 h | High | [04](./04-local-seo.md) |
| 7 | Add NAP + embedded map + service-area copy to the footer sitewide | 1 h | High | [04](./04-local-seo.md) |
| 8 | Build 6–8 city landing pages (St. Thomas, Woodstock, Sarnia, Strathroy…) | 16 h | High | [04](./04-local-seo.md) |
| 9 | Claim manufacturer dealer-locator and IWFA trade listings | 4 h | High | [05](./05-off-page-seo.md) |
| 10 | Publish a commercial project gallery / case studies with named local clients | 10 h | Medium-high | [05](./05-off-page-seo.md) |

**Items 1, 3 and 7 total roughly five hours of work and address the largest share of the local visibility gap.** They should be done first, and they can be done in a single afternoon.

### One strategic decision is required before execution

Maple Leaf's own site markets **architectural** film — residential and commercial. But its Birdeye listing classifies the business under **"Automotive"** **[VERIFIED]**. Those are two different markets, with different keywords, different competitors, different customers, and different Google Business Profile categories.

If the GBP primary category is also set to something automotive, the business is competing against Tint Factory London and other car-tint shops for automotive searches, while ranking for none of the architectural film searches its website is actually about — the worst of both.

**This must be resolved before any of the local SEO work below is executed**, because the answer determines the primary GBP category, the keyword set, and the city page copy. See [04-local-seo.md § 2.2](./04-local-seo.md) for the decision framework.

### What realistic success looks like

Assuming items 1–7 are completed and the review programme runs consistently:

| Horizon | Expected outcome |
|---|---|
| 30 days | Geo-modified terms begin to surface. GBP impressions rise sharply once the profile is complete and categories are correct. |
| 60–90 days | Map-pack presence for mid-tail commercial terms (`commercial window tinting London Ontario` and variants). First city pages start indexing. |
| 6 months | Competitive for the majority of the Cluster A/C/D commercial terms in doc 01. Review count competitive with local rivals. |
| 12 months | Realistic contention for the London map pack on primary money terms, provided review velocity and content cadence are sustained. |

The main dependency is not technical. It is **review velocity** — the single hardest local ranking factor to fake and the one where the incumbent, Tint Factory London (trading since 1988 and publicly claiming to be London's highest-rated tint shop **[VERIFIED]**), currently has the strongest lead.
