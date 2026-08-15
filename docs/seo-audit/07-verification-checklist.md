# 07 — Verification Checklist

> **Why this document exists.** Direct crawling of `mapleleafwindowfilm.com` was blocked by this session's network egress policy (HTTP 403 at the proxy), so a set of checks that normally require loading the site could not be completed. Rather than guess at them, they are collected here with exact pass/fail criteria.
>
> **This is a ~45-minute pass** for anyone with a browser and access to Google Search Console and the Google Business Profile. Work top to bottom, record the result, and feed any failures into the relevant phase of [06-action-plan.md](./06-action-plan.md).

**How to record:** ✅ Pass · ❌ Fail · ⚠️ Partial · N/A

---

## A. Access and accounts (5 min)

| # | Check | Pass criterion | Result |
|---|---|---|---|
| A1 | Google Search Console access | Property verified, data flowing | ☐ |
| A2 | Google Analytics 4 access | Property live, receiving sessions | ☐ |
| A3 | Google Business Profile access | Owner or manager access confirmed | ☐ |
| A4 | CMS / hosting admin access | Can edit templates and page content | ☐ |
| A5 | Domain registrar access | Available if DNS changes are needed | ☐ |
| A6 | Bing Webmaster Tools | Verified | ☐ |

---

## B. Crawl and indexation (10 min)

| # | Check | How | Pass criterion | Result |
|---|---|---|---|---|
| B1 | `robots.txt` exists | Visit `/robots.txt` | Loads; no `Disallow: /`; sitemap referenced | ☐ |
| B2 | XML sitemap exists | Visit `/sitemap.xml` and `/sitemap_index.xml` | Valid XML listing all live pages | ☐ |
| B3 | Sitemap submitted to GSC | GSC → Sitemaps | Submitted, processed, 0 errors | ☐ |
| B4 | Full page inventory | Crawl with Screaming Frog (free tier covers 500 URLs) | Complete list of live URLs captured | ☐ |
| B5 | `/contact/` page exists | Visit | Exists with a form and NAP | ☐ |
| B6 | Indexed page count | GSC → Pages, and `site:mapleleafwindowfilm.com` | Matches the sitemap; no unexpected exclusions | ☐ |
| B7 | No unintended `noindex` | Screaming Frog → Directives | No live page carries `noindex` | ☐ |
| B8 | Canonicals present | View source on each page | Self-referencing canonical on every page | ☐ |
| B9 | www / non-www | Load both | One 301s to the other | ☐ |
| B10 | HTTP → HTTPS | Load `http://` | 301s to `https://` | ☐ |
| B11 | Trailing slash consistent | Test `/about` and `/about/` | One 301s to the other | ☐ |
| B12 | Custom 404 | Visit a nonsense URL | Real HTTP 404, useful page, not a soft 200 | ☐ |
| B13 | No redirect chains | Screaming Frog → Redirects | Max one hop | ☐ |
| B14 | No orphan pages | Compare crawl vs. sitemap | Every page internally linked | ☐ |
| B15 | Manual actions | GSC → Security & Manual Actions | **Zero** | ☐ |

---

## C. On-page elements (10 min)

Do this per page. Reference: [02-on-page-seo.md](./02-on-page-seo.md).

| # | Check | Pass criterion | Result |
|---|---|---|---|
| C1 | Meta descriptions present | Every page has one, 140–155 chars | ☐ |
| C2 | Meta descriptions unique | No duplicates across pages | ☐ |
| C3 | Exactly one H1 per page | No page with zero or multiple H1s | ☐ |
| C4 | H1 contains the primary keyword | Per the doc 01 keyword map | ☐ |
| C5 | H1 contains a geo modifier | "London" + "Ontario"/"ON" | ☐ |
| C6 | Heading hierarchy intact | No skipped levels (H2 → H4) | ☐ |
| C7 | Word count per page | Service pages ≥1,200 words | ☐ |
| C8 | Sitewide footer NAP | Full NAP as crawlable HTML text | ☐ |
| C9 | Phone is a `tel:` link | Tappable on mobile | ☐ |
| C10 | Business hours displayed on-site | Present and matching GBP | ☐ |
| C11 | Service-area statement | Present sitewide | ☐ |
| C12 | Embedded map on `/contact/` | Present, pointing at the verified GBP listing | ☐ |
| C13 | No duplicate title tags | All unique | ☐ |
| C14 | Internal links use descriptive anchors | No "click here" / bare URLs | ☐ |
| C15 | Every money page ≤2 clicks from home | Verified in the crawl | ☐ |
| C16 | Canadian spelling used | colour, centre, metre | ☐ |

---

## D. Images (5 min)

| # | Check | Pass criterion | Result |
|---|---|---|---|
| D1 | All images have alt text | No empty or missing `alt` on content images | ☐ |
| D2 | Alt text is descriptive | Not filenames, not keyword-stuffed | ☐ |
| D3 | Descriptive filenames | `commercial-window-film-london-ontario.jpg`, not `IMG_1234.jpg` | ☐ |
| D4 | File sizes reasonable | Full-width <200 KB, others <100 KB | ☐ |
| D5 | Modern format | WebP served where supported | ☐ |
| D6 | `width`/`height` set | On every image, to prevent CLS | ☐ |
| D7 | Lazy loading | `loading="lazy"` below the fold | ☐ |
| D8 | Real project photography | Not stock imagery | ☐ |

---

## E. Structured data (5 min)

Reference: [04-local-seo.md § 5](./04-local-seo.md).

| # | Check | How | Pass criterion | Result |
|---|---|---|---|---|
| E1 | Any schema present | View source; search for `application/ld+json` | Present | ☐ |
| E2 | `LocalBusiness` / `HomeAndConstructionBusiness` | Rich Results Test | Present sitewide, valid | ☐ |
| E3 | NAP in schema matches canonical NAP | Compare to [04 §3.1](./04-local-seo.md) | Exact match | ☐ |
| E4 | `geo` coordinates present and correct | Compare to the GBP pin | Exact match | ☐ |
| E5 | `openingHoursSpecification` matches GBP | Compare | Identical | ☐ |
| E6 | `areaServed` populated | — | Cities listed | ☐ |
| E7 | `sameAs` includes all social profiles | — | Complete | ☐ |
| E8 | `Service` schema on service pages | Rich Results Test | Present | ☐ |
| E9 | `FAQPage` where FAQs exist | Rich Results Test | Present and valid | ☐ |
| E10 | `BreadcrumbList` present | Rich Results Test | Present | ☐ |
| E11 | No `aggregateRating` without visible reviews | Manual | Compliant | ☐ |
| E12 | All schema validates | [validator.schema.org](https://validator.schema.org/) | Zero errors | ☐ |

---

## F. Performance (5 min)

Run [PageSpeed Insights](https://pagespeed.web.dev/) on the homepage plus two service pages. Record **mobile**.

| # | Metric | Target | Home | Svc 1 | Svc 2 |
|---|---|---|---|---|---|
| F1 | Mobile performance score | >70 | ☐ | ☐ | ☐ |
| F2 | LCP | <2.5 s | ☐ | ☐ | ☐ |
| F3 | INP | <200 ms | ☐ | ☐ | ☐ |
| F4 | CLS | <0.1 | ☐ | ☐ | ☐ |
| F5 | TTFB | <800 ms | ☐ | ☐ | ☐ |
| F6 | Core Web Vitals in GSC | All URLs "Good" | ☐ | | |

---

## G. Mobile usability (5 min)

Test on a **real phone**, not only emulation.

| # | Check | Pass criterion | Result |
|---|---|---|---|
| G1 | No horizontal scroll | At 360 px width | ☐ |
| G2 | Tap targets ≥48×48 px | Adequately spaced | ☐ |
| G3 | Body text ≥16 px | Readable without zoom | ☐ |
| G4 | Phone number tappable | Opens the dialler | ☐ |
| G5 | Forms usable | Correct keyboard per field type | ☐ |
| G6 | No intrusive interstitials | Nothing covering content on load | ☐ |
| G7 | Map embed responsive | Scales correctly | ☐ |
| G8 | Full call path works | Land → find number → tap → call | ☐ |

---

## H. Google Business Profile (10 min) ⭐

Reference: [04-local-seo.md § 2](./04-local-seo.md). **The most important section here.**

| # | Check | Pass criterion | Result |
|---|---|---|---|
| H1 | Profile claimed and verified | Verified badge present | ☐ |
| H2 | **No duplicate listings** | Search Maps for the name and address | ☐ |
| H3 | **Primary category** | Record the current value — **this is the key finding to establish** | ☐ |
| H4 | Secondary categories | Record all | ☐ |
| H5 | Business name exact | `Maple Leaf Window Film Inc.` — no keyword stuffing | ☐ |
| H6 | Address matches canonical NAP | Character-for-character | ☐ |
| H7 | Phone matches canonical | `(226) 503-6102` | ☐ |
| H8 | Website URL correct + UTM tagged | — | ☐ |
| H9 | Hours set and accurate | Including holiday hours | ☐ |
| H10 | Description present, 750 chars | Local, keyword-relevant, natural | ☐ |
| H11 | Services listed individually | All 10 from [04 §2.6](./04-local-seo.md) | ☐ |
| H12 | Products added | Film types with images | ☐ |
| H13 | Attributes set | Free estimates, on-site services, etc. | ☐ |
| H14 | Opening date set | Real founding date | ☐ |
| H15 | Photo count | Record. Target 50+ | ☐ |
| H16 | Most recent photo upload | Record date. Should be within 7 days | ☐ |
| H17 | **Google review count** | Record — key baseline metric | ☐ |
| H18 | **Average rating** | Record | ☐ |
| H19 | Review response rate | Record %. Target 100% | ☐ |
| H20 | Date of most recent review | Record — indicates current velocity | ☐ |
| H21 | Q&A section | Count questions; check for unanswered | ☐ |
| H22 | Google Posts | Any in the last 7 days? | ☐ |
| H23 | Messaging enabled | Only if it will be answered promptly | ☐ |
| H24 | Service areas listed | ≤20, geographically plausible | ☐ |
| H25 | Storefront vs. SAB | Record which model is in use | ☐ |

---

## I. Business facts to confirm with the client (5 min)

These feed directly into content, schema and E-E-A-T. Reference: [02 §5.3](./02-on-page-seo.md).

| # | Question | Answer |
|---|---|---|
| I1 | **What % of revenue is automotive tint?** ⭐ Blocking — see [01 §4](./01-keyword-research.md) | |
| I2 | Founding year | |
| I3 | Number of employees / installers | |
| I4 | Which manufacturer certifications are held? (3M, LLumar, Solar Gard, Madico, Hanita, XPEL, Avery Dennison) | |
| I5 | IWFA member? | |
| I6 | Chamber of Commerce / BIA / BOMA member? | |
| I7 | Liability insurance + WSIB coverage — details | |
| I8 | Warranty terms offered | |
| I9 | How far will crews travel? | |
| I10 | Named commercial clients willing to be referenced | |
| I11 | Real business email for schema | |
| I12 | Exact business hours, including Saturday | |
| I13 | Is `/blinds/` a meaningful revenue line? | |
| I14 | Source for the "up to 30% energy reduction" claim | |
| I15 | Existing photo library — how many real job photos? | |

---

## J. Off-page baseline (5 min)

Requires Ahrefs, Semrush or Moz. Reference: [05-off-page-seo.md](./05-off-page-seo.md).

| # | Metric | Value |
|---|---|---|
| J1 | Referring domains | |
| J2 | Total backlinks | |
| J3 | Domain Rating / Authority | |
| J4 | Top 5 referring domains | |
| J5 | Toxic / spam links present? | |
| J6 | Facebook page exists? | |
| J7 | LinkedIn page exists? | |
| J8 | Manufacturer dealer-locator listings held | |
| J9 | Citation count (BrightLocal audit) | |
| J10 | NAP inconsistencies found | |

---

## K. Baseline metrics to record ⭐

Capture before any changes ship. Without this, progress cannot be demonstrated.

| Metric | Value | Date |
|---|---|---|
| Organic sessions (last 30 days) | | |
| Organic conversions (last 30 days) | | |
| GSC total impressions (last 28 days) | | |
| GSC total clicks (last 28 days) | | |
| GSC average position | | |
| Indexed pages | | |
| Google review count | | |
| Google average rating | | |
| GBP profile views (last 30 days) | | |
| GBP calls (last 30 days) | | |
| GBP direction requests (last 30 days) | | |
| GBP website clicks (last 30 days) | | |
| Referring domains | | |
| Rankings for the 10 primary keywords ([01 §6](./01-keyword-research.md)) | | |

---

## Findings summary

Complete after the pass, and route each failure into the right phase of [06-action-plan.md](./06-action-plan.md).

| Severity | Count | Notes |
|---|---|---|
| 🔴 Critical | | |
| 🟠 High | | |
| 🟡 Medium | | |
| 🟢 Low | | |

**The three answers that matter most:**

1. **H3 — the GBP primary category.** Determines whether the business is currently competing in the automotive market or the architectural one, and gates the whole keyword strategy.
2. **H17/H18 — Google review count and rating.** The rate limiter on local rankings and the hardest gap to close.
3. **I1 — the automotive revenue percentage.** Resolves the strategic contradiction between the website and the Birdeye listing.

Everything else in this checklist is confirmatory. Those three change what gets built.
