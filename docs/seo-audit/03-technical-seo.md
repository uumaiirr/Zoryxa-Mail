# 03 — Technical SEO

> **Scope note.** Direct crawling of `mapleleafwindowfilm.com` was blocked by this session's network egress policy. This document therefore separates what *was* confirmed from index data from what *must* be verified with direct access. Every unverified item carries an exact pass/fail criterion and the tool to use, so the whole set can be cleared in roughly 30–45 minutes. [07-verification-checklist.md](./07-verification-checklist.md) is the printable version.

---

## 1. Confirmed from index data

| Check | Status | Notes |
|---|---|---|
| Site is indexed | ✅ Pass | Multiple pages serving in search results **[VERIFIED]** |
| HTTPS in use | ✅ Pass | All indexed URLs are `https://` **[VERIFIED]** |
| URL structure | ✅ Pass | Lowercase, hyphenated, descriptive, consistent trailing slash **[VERIFIED]** |
| No URL parameters / session IDs in indexed URLs | ✅ Pass | Clean throughout **[VERIFIED]** |
| Titles unique per page | ✅ Pass | Unique — though all are poor. See [02](./02-on-page-seo.md) **[VERIFIED]** |
| Indexed page count | ⚠️ ~6 | Very small footprint. Content depth is the constraint, not crawlability. **[INFERRED]** |
| Apex domain resolves | ✅ Pass | `mapleleafwindowfilm.com` is the canonical host in the index **[VERIFIED]** |

**Read:** there is no evidence of a crawling or indexing *problem*. The problem is that there is very little to crawl, and what exists is not geo-targeted. Technical SEO is not this site's bottleneck — content and local signals are. Do not let a technical audit consume budget that belongs in [04-local-seo.md](./04-local-seo.md).

---

## 2. Crawl and indexation — to verify

| # | Check | Pass criterion | How |
|---|---|---|---|
| 2.1 | `robots.txt` exists and is permissive | Reachable at `/robots.txt`; no `Disallow: /`; references the sitemap | Visit directly |
| 2.2 | XML sitemap exists | `/sitemap.xml` or `/sitemap_index.xml` returns valid XML listing all live pages | Visit directly |
| 2.3 | Sitemap submitted to Search Console | Listed and processed with 0 errors | GSC → Sitemaps |
| 2.4 | Sitemap submitted to Bing | Same | Bing Webmaster Tools |
| 2.5 | No unintended `noindex` | No page returns `noindex` in meta or `X-Robots-Tag` | `curl -I` per URL |
| 2.6 | Canonical tags present and self-referencing | Every page has `<link rel="canonical">` pointing to its own https, trailing-slash URL | View source |
| 2.7 | www / non-www consolidated | One resolves, the other 301s to it | Test both |
| 2.8 | HTTP → HTTPS redirect | `http://` 301s to `https://` | Test |
| 2.9 | Trailing-slash consistency | One form 301s to the other; no soft duplicates | Test `/about` vs `/about/` |
| 2.10 | Custom 404 page | Returns a real HTTP 404 with useful navigation — not a soft 200 | Visit a nonsense URL |
| 2.11 | No redirect chains | Max one hop to final destination | Screaming Frog / Redirect Path |
| 2.12 | No orphan pages | Every page linked from at least one other page | Screaming Frog crawl vs. sitemap |

**Set up Google Search Console and Bing Webmaster Tools first if they are not already running.** Without GSC there is no way to measure any of the work in this audit, and it is free. This is a prerequisite, not a recommendation.

---

## 3. Performance and Core Web Vitals — to verify

Run **PageSpeed Insights** on the homepage and at least two service pages. Record **mobile** scores — mobile-first indexing means the mobile experience is the one that is evaluated, and most local-intent searches are mobile.

| Metric | Target | Notes |
|---|---|---|
| LCP (Largest Contentful Paint) | **< 2.5 s** | Usually the hero image on a site like this. Compress and preload it. |
| INP (Interaction to Next Paint) | **< 200 ms** | Typically hurt by heavy third-party scripts and bloated theme JS. |
| CLS (Cumulative Layout Shift) | **< 0.1** | Almost always fixed by setting `width`/`height` on images and reserving space for embeds. |
| TTFB | **< 800 ms** | If high, the host is the cause. Canadian or CDN-backed hosting matters for a Canadian audience. |
| Mobile PSI score | **> 70** | Field data (CrUX) matters more than lab score if available. |

**Likely wins for a small marketing site in this category:**

1. **Image compression** — nearly always the top LCP offender. A window film site is image-heavy by nature.
2. **Serve WebP** with fallbacks.
3. **Lazy-load below-the-fold images** (`loading="lazy"`).
4. **Defer non-critical JS**; remove unused plugin scripts.
5. **Enable caching + a CDN** (Cloudflare's free tier is sufficient at this scale).
6. **Self-host or `font-display: swap`** on web fonts.
7. **Audit third-party scripts.** Chat widgets, review widgets and tracking pixels are the usual INP culprits. Load them asynchronously.
8. **Defer the embedded Google Map** until interaction — map iframes are heavy and this site should have one (doc 04). Use a static image placeholder that loads the live map on click.

---

## 4. Mobile — to verify

| Check | Pass criterion |
|---|---|
| Responsive across breakpoints | 360 px, 768 px, 1024 px, 1440 px — no horizontal scroll |
| Tap targets | ≥ 48 × 48 px with adequate spacing |
| Font size | ≥ 16 px body text |
| Phone number is a `tel:` link | Tappable, ideally in a sticky mobile header |
| Forms usable on mobile | Correct `inputmode` / `type` on phone and email fields |
| No intrusive interstitials | Popups must not cover content on mobile load — this is an explicit Google penalty condition |
| Map embed responsive | Scales without breaking layout |

Test on a real device as well as in emulation. For a local trade business the mobile call path — *land on page → see phone number → tap → call* — is the primary conversion funnel and deserves direct manual testing.

---

## 5. Structured data

**[CHECK]** — no schema markup was detectable from index data, which suggests either none is implemented or it is not being surfaced.

Structured data is unusually important for this business because `LocalBusiness` schema is a **direct local ranking and rich-result input**. The full recommended implementation — including the complete JSON-LD block with real NAP data — is in **[04-local-seo.md § 5](./04-local-seo.md)**, since it belongs to the local strategy.

Schema types to implement:

| Type | Where | Priority |
|---|---|---|
| `LocalBusiness` / `HomeAndConstructionBusiness` | Sitewide (homepage or footer include) | 🔴 Critical |
| `Service` | Each service page | 🟠 High |
| `BreadcrumbList` | All pages below top level | 🟠 High |
| `FAQPage` | Service pages with FAQ sections | 🟠 High |
| `AggregateRating` | Only where genuine reviews are displayed on-page | 🟡 Medium |
| `ImageObject` | Project gallery | 🟢 Low |
| `Organization` + `sameAs` | Sitewide, linking social profiles | 🟠 High |
| `WebSite` | Homepage | 🟢 Low |

**Validate everything** with the [Rich Results Test](https://search.google.com/test/rich-results) and [Schema Markup Validator](https://validator.schema.org/) after deployment. Invalid schema is worse than no schema.

⚠️ **Do not mark up `AggregateRating` for reviews that are not visibly displayed on the page.** That violates Google's structured data guidelines and can trigger a manual action.

---

## 6. Security and infrastructure

| Check | Pass criterion |
|---|---|
| Valid TLS certificate | Not expiring within 30 days; auto-renewal configured |
| No mixed content | No `http://` assets on `https://` pages |
| HSTS header | Recommended |
| Security headers | `X-Content-Type-Options: nosniff`, `X-Frame-Options`, sensible `Referrer-Policy` |
| CMS and plugins current | **[CHECK]** — a compromised small-business site is a common cause of sudden ranking loss |
| Automated backups | Configured and tested |
| Uptime monitoring | Free tier is fine; downtime during a crawl is costly |

---

## 7. Analytics and measurement — prerequisites

None of the work in this audit is measurable without these. Set them up before, not after.

| Tool | Status | Purpose |
|---|---|---|
| Google Search Console | **[CHECK]** | Non-negotiable. Queries, impressions, position, indexing, manual actions. |
| Google Analytics 4 | **[CHECK]** | Sessions, conversions, channel attribution. |
| GA4 conversion events | **[CHECK]** | Track `phone_call_click`, `form_submit`, `quote_request`, `directions_click`. Without these there is no ROI figure. |
| Bing Webmaster Tools | **[CHECK]** | Free, meaningful share of Canadian desktop search. |
| Google Business Profile Insights | **[CHECK]** | Calls, direction requests, website clicks from the map pack. See doc 04. |
| Call tracking | Not configured | See the DNI caution in [04-local-seo.md § 3.4](./04-local-seo.md) — implement carefully or it will damage NAP consistency. |
| Rank tracking | Not configured | Local Falcon or BrightLocal, grid-based, geo-set to London ON. |

---

## 8. Technical priority order

| Priority | Task | Effort |
|---|---|---|
| 🔴 1 | Set up Google Search Console + GA4 with conversion events | 2 h |
| 🔴 2 | Implement `LocalBusiness` JSON-LD (see doc 04 §5) | 2 h |
| 🔴 3 | Verify robots.txt, sitemap, canonicals; submit sitemap | 1 h |
| 🟠 4 | Run PageSpeed Insights; fix image compression and LCP | 4 h |
| 🟠 5 | Add `Service` + `FAQPage` schema to service pages | 3 h |
| 🟠 6 | Full mobile usability pass on a real device | 2 h |
| 🟡 7 | Add `BreadcrumbList` schema and visible breadcrumbs | 2 h |
| 🟡 8 | Security headers, CMS updates, backups, uptime monitoring | 2 h |

**Overall technical assessment: likely adequate, and not where the opportunity is.** The evidence points to a small, clean, technically unremarkable site. Clear the checklist, fix whatever PageSpeed surfaces, ship the schema — then put the remaining budget into [04-local-seo.md](./04-local-seo.md), which is where this business actually wins or loses.
