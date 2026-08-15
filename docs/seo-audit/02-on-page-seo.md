# 02 — On-Page SEO

---

## 1. Title tags — the most valuable two hours of work available

### 1.1 What is live right now [VERIFIED]

These are the **actual title tags** currently serving in search results:

| URL | Live title tag | Chars | Verdict |
|---|---|---|---|
| `/` | `Home - Maple Leaf Window Film Inc.` | 34 | 🔴 Critical |
| `/about/` | `About - Maple Leaf Window Film Inc.` | 35 | 🔴 Critical |
| `/services/` | `Services - Maple Leaf Window Film Inc.` | 38 | 🔴 Critical |
| `/anti-graffiti-window-films/` | `Anti-Graffiti Window Films - Maple Leaf Window Film Inc.` | 56 | 🟠 Poor |
| `/custom-printed-plotted-film/` | `Custom Printed & Plotted Film - Maple Leaf Window Film Inc.` | 59 | 🟠 Poor |
| `/blinds/` | `Blinds - Maple Leaf Window Film Inc.` | 36 | 🔴 Critical |

### 1.2 What is wrong

**Not one title tag contains "London", "Ontario", or "ON".** For a business whose entire revenue comes from a single metropolitan area, this is the single largest on-page defect in the audit.

Four compounding problems:

1. **Zero geographic signal.** Google has no on-page confirmation that this business serves London, Ontario. It must infer location entirely from off-site signals — which, as [04-local-seo.md](./04-local-seo.md) shows, are also thin.
2. **Wasted character budget.** Titles average 43 characters against a ~60-character display limit. Roughly 30% of the most heavily weighted on-page element is simply unused on every page.
3. **CMS-default page names.** `Home`, `About`, `Services`, `Blinds` are navigation labels, not search targets. `Home - Maple Leaf Window Film Inc.` targets the brand name and nothing else — meaning the homepage, normally the strongest page on any site, currently competes for zero commercial keywords.
4. **Brand-first, keyword-last ordering.** The brand suffix is fine; leading with an empty word is not. Front-load the keyword.

### 1.3 Rewrites — deploy these

Each is under 60 characters, geo-qualified, and targets the primary keyword from [01-keyword-research.md](./01-keyword-research.md).

| URL | New title tag | Chars |
|---|---|---|
| `/` | `Window Film & Tinting London, Ontario \| Maple Leaf` | 50 |
| `/about/` | `About Us \| Window Film Experts in London, Ontario` | 49 |
| `/services/` | `Window Film Services London, Ontario \| Maple Leaf` | 49 |
| `/anti-graffiti-window-films/` | `Anti-Graffiti Window Film \| London, Ontario` | 43 |
| `/custom-printed-plotted-film/` | `Custom Printed Window Film & Graphics \| London ON` | 49 |
| `/blinds/` | `Commercial & Motorized Blinds \| London, Ontario` | 47 |

**New pages (from the doc 01 architecture):**

| URL | Title tag | Chars |
|---|---|---|
| `/commercial-window-film/` | `Commercial Window Tinting London, Ontario \| Offices` | 51 |
| `/residential-window-film/` | `Residential Window Tinting London, Ontario \| Homes` | 50 |
| `/security-window-film/` | `Security & Safety Window Film \| London, Ontario` | 47 |
| `/privacy-decorative-film/` | `Frosted & Privacy Window Film \| London, Ontario` | 47 |
| `/solar-energy-window-film/` | `Solar & Energy-Saving Window Film \| London ON` | 45 |
| `/service-areas/` | `Service Areas \| Window Film Across SW Ontario` | 45 |
| `/contact/` | `Contact Us \| Free Window Film Quote, London ON` | 46 |
| `/projects/` | `Our Projects \| Window Film Installations, London ON` | 52 |

**Rules for anything written later:**
- Primary keyword in the first 30 characters
- `London` **always** immediately followed by `Ontario` or `ON` — never alone (see doc 01 §1.3)
- 50–60 characters; never exceed 60
- Pipe `|` as separator; brand last and only where it fits
- No title duplicated across two pages

---

## 2. Meta descriptions

**[CHECK]** — the live meta descriptions could not be read directly. Search-result snippets appeared to be pulled from body copy, which usually indicates descriptions are missing, too short, or duplicated. Confirm via doc 07.

Meta descriptions are not a ranking factor, but they materially affect click-through rate — and CTR from the local pack and organic results is where the revenue actually comes from.

**Write to this spec:** 140–155 characters · primary keyword included naturally · location named · a concrete benefit or proof point · an explicit call to action · phone number where it fits.

| Page | Recommended meta description |
|---|---|
| `/` | `Professional window film & tinting in London, Ontario. Security, privacy, solar & decorative film for homes and businesses. Free quote — call 226-503-6102.` |
| `/commercial-window-film/` | `Commercial window film for offices, storefronts & buildings across London, Ontario. Cut glare, heat and energy costs. Free on-site assessment — 226-503-6102.` |
| `/residential-window-film/` | `Home window tinting in London, Ontario. Reduce heat, block UV, add privacy and protect your furnishings. Free in-home quote from Maple Leaf Window Film.` |
| `/security-window-film/` | `Security & safety window film in London, Ontario. Holds shattered glass together to deter break-ins and prevent injury. Book a free site assessment today.` |
| `/privacy-decorative-film/` | `Frosted, privacy & decorative window film in London, Ontario. Etched-glass looks for offices, clinics and homes — privacy without losing natural light.` |
| `/solar-energy-window-film/` | `Solar and energy-saving window film in London, Ontario. Cut heat, glare and energy use by up to 30%. Free assessment for homes and commercial buildings.` |
| `/anti-graffiti-window-films/` | `Anti-graffiti window film in London, Ontario. A sacrificial layer that protects storefront glass from paint, scratches and etching — replace film, not glass.` |
| `/custom-printed-plotted-film/` | `Custom printed and plotted window film in London, Ontario. Logos, graphics, frosted branding and vinyl lettering for storefronts and offices.` |
| `/blinds/` | `Commercial and motorized blinds in London, Ontario. Light control, privacy and energy efficiency for offices and homes. Free measure and quote.` |
| `/about/` | `Maple Leaf Window Film Inc. serves London, Ontario and Southwestern Ontario with expert window film installation for homes and businesses since [YEAR].` |

Replace `[YEAR]` with the actual founding year — see §5.

---

## 3. Heading structure

**[CHECK]** — live H1–H6 markup could not be inspected. Confirm via doc 07.

**Spec for every page:**

- **Exactly one H1**, containing the primary keyword and the geographic modifier
- H2s covering the buyer's real questions: benefits, applications, process, film types, pricing, service area, FAQ
- H3s for sub-points within each H2
- No heading levels skipped (never H2 → H4)
- Headings used for structure, never for styling

**Worked example — `/commercial-window-film/`:**

```
H1  Commercial Window Film & Tinting in London, Ontario

H2  Why London Businesses Choose Window Film
    H3  Lower cooling and heating costs
    H3  Reduce glare on screens and displays
    H3  Protect merchandise and interiors from UV fading

H2  Commercial Window Film Types We Install
    H3  Solar control film
    H3  Security and safety film
    H3  Frosted and privacy film
    H3  Anti-graffiti film
    H3  Custom printed and branded film

H2  Buildings We Work With Across London and Southwestern Ontario
    H3  Offices and professional buildings
    H3  Retail storefronts and restaurants
    H3  Schools, clinics and healthcare facilities
    H3  Warehouses and industrial facilities

H2  Our Installation Process
    H3  1. Free on-site assessment
    H3  2. Film selection and written quote
    H3  3. Professional installation, minimal disruption
    H3  4. Warranty and aftercare

H2  Recent Commercial Projects in London, Ontario

H2  Commercial Window Film Pricing

H2  Frequently Asked Questions

H2  Get a Free Commercial Window Film Quote
```

That single outline is roughly 1,500–2,000 words of genuinely useful content, and it covers every question a commercial buyer asks before requesting a quote.

---

## 4. Site architecture — the `/services/` problem

### 4.1 Current structure

```
/
├── /about/
├── /services/     ← energy · security · solar · privacy · decorative  ALL ON ONE PAGE
├── /anti-graffiti-window-films/
├── /custom-printed-plotted-film/
└── /blinds/
```

### 4.2 Why this is holding the site back

Five distinct services with five distinct keyword sets, five distinct buyer intents and five distinct competitor sets are compressed into one URL. **[VERIFIED]** from indexed content.

A single page cannot rank for `security window film London Ontario`, `solar window film London Ontario`, `frosted window film London Ontario`, `energy saving window film Canada` *and* `decorative window film London Ontario` simultaneously. It will rank weakly for all of them and strongly for none — which is exactly what the SERP tests confirm.

The structure is also **internally inconsistent**: anti-graffiti, custom-printed and blinds each got their own page, while five arguably more valuable services share one. There is no principle behind the split.

### 4.3 Target structure

```
/
├── /about/
├── /services/                          ← becomes a HUB page linking to all children
│   ├── /commercial-window-film/        🆕
│   ├── /residential-window-film/       🆕
│   ├── /security-window-film/          🆕
│   ├── /privacy-decorative-film/       🆕
│   ├── /solar-energy-window-film/      🆕
│   ├── /anti-graffiti-window-films/    ✓ exists
│   ├── /custom-printed-plotted-film/   ✓ exists
│   └── /blinds/                        ✓ exists
├── /service-areas/                     🆕  hub
│   ├── /window-film-st-thomas/         🆕
│   ├── /window-film-woodstock/         🆕
│   ├── /window-film-sarnia/            🆕
│   └── … (see doc 04)
├── /projects/                          🆕
├── /blog/                              🆕
└── /contact/                           [CHECK — confirm exists]
```

**Migration notes:**
- Keep `/services/` live as a hub with a short intro and cards linking to each child page. Do not redirect it — it has existing equity and serves a real navigational purpose.
- Keep the existing URL slugs for the three pages that already exist. They are clean and descriptive; changing them would forfeit equity for no gain.
- New pages should be built with substantially expanded content, not copy-pasted from the `/services/` sections. Thin child pages are worse than the bundled page.

### 4.4 URL structure — currently good ✅

`/anti-graffiti-window-films/` and `/custom-printed-plotted-film/` are exactly right: lowercase, hyphenated, descriptive, no parameters, no dates, consistent trailing slash. **Keep this convention for all new pages.**

---

## 5. Content quality and E-E-A-T

### 5.1 Depth [VERIFIED — deficient]

Roughly six pages total, with what appears from indexed snippets to be brief, generic marketing copy. No blog, no case studies, no project gallery, no FAQ, no pricing guidance.

For comparison, Window Film Systems — the strongest local commercial competitor — publishes product-level pages for individual film categories. Competing on depth against that with six pages is not possible.

**Minimum content targets:**

| Page type | Word count |
|---|---|
| Homepage | 800–1,200 |
| Service page | 1,200–2,000 |
| City page | 600–900 |
| Blog article | 1,200–2,500 |
| About | 600–1,000 |

### 5.2 The "Canada's premier window film business" problem [VERIFIED]

The site describes the company as **"Canada's premier window film business."**

This is the wrong claim on three counts:

1. **It dilutes local relevance.** A national claim tells Google the page is about Canada, not London. Local relevance is the strongest lever a single-location business has, and this actively works against it.
2. **It is unverifiable and reads as inflated** to a commercial buyer evaluating vendors — the exact audience with the highest job values.
3. **It targets a keyword the business cannot win.** National head terms are contested by companies with vastly greater authority.

**Replace with a specific, defensible, geo-anchored claim:**

> ❌ "Canada's premier window film business"
> ✅ "London, Ontario's window film specialists — trusted by homeowners and businesses across Southwestern Ontario since [YEAR]."

Specific and local beats grand and vague, for both users and search engines.

### 5.3 E-E-A-T signals to add

The `/about/` page is the natural home for most of these, with the trust badges repeated sitewide in the footer.

| Signal | Present? | Action |
|---|---|---|
| Founding year / years in business | **[CHECK]** — not found | Add prominently. Competitors lead with "since 1988" and "45+ years". |
| Named team members with photos and bios | **[CHECK]** | Add. Installers with named credentials are a strong trust signal for in-home work. |
| Manufacturer certifications (3M, LLumar, Solar Gard, Madico, Hanita, XPEL) | **[CHECK]** — not found | Add logos + certification numbers. Also unlocks dealer-locator backlinks — see [05](./05-off-page-seo.md). |
| IWFA (International Window Film Association) membership | **[CHECK]** | Join and display. Trade credibility plus a directory link. |
| Insurance and WSIB coverage | **[CHECK]** | State explicitly. Mandatory reassurance for commercial procurement. |
| Warranty terms | **[CHECK]** | Publish in full. Warranty length is a primary purchase criterion in this category. |
| Real project photography | **[CHECK]** | Highest-value addition after the title tags. Stock imagery actively harms trust here. |
| Named client references / logos | Not found | Add with permission. Decisive for B2B. |
| Physical address and map | **[CHECK]** | Must appear sitewide in the footer — see doc 04. |

### 5.4 Substantiate the energy claim [VERIFIED — unsourced]

The site claims energy-saving film can reduce energy consumption **"by up to 30%"**.

This is a strong, useful hook — but published without a source it is a liability with commercial buyers and a missed opportunity with search engines. Attribute it (manufacturer test data, IWFA published figures, or NRCan/Ontario energy-efficiency data), link the source, and state the conditions under which it applies. A cited claim is more persuasive, more linkable, and more likely to be quoted by other sites.

---

## 6. Internal linking

**[CHECK]** — current internal link structure could not be crawled. Given a six-page site, it is almost certainly navigation-only.

**Rules to implement:**

1. **Every service page links to every sibling service page** via a "Related services" block. Cross-selling is real here: a privacy-film buyer frequently also needs solar film.
2. **Descriptive anchor text.** Use `commercial window film in London` — never `click here`, `read more`, or a bare URL.
3. **Blog articles link up to money pages.** Every Cluster I article must link to the relevant service page with keyword-rich anchor text. This is the entire point of publishing them.
4. **City pages link to service pages, and service pages link to `/service-areas/`.**
5. **Homepage links directly to all eight service pages** — not only to the `/services/` hub. Keeps every money page within one click of the strongest page on the site.
6. **`/projects/` case studies link to the service used and the city served.** Highest-value internal links on the site: relevant, contextual, and naturally anchored.

**Target:** every money page reachable within two clicks of the homepage, with at least three internal links pointing to it from contextually relevant body copy.

---

## 7. Images

**[CHECK]** — image files could not be inspected. Verify via doc 07.

Window film is a **visual purchase**. Buyers want before/after. Images are both a conversion lever and, via image search, a genuine traffic source for this category.

| Item | Spec |
|---|---|
| Alt text | Descriptive + geo-relevant: `Frosted privacy film installed on a conference room glass wall in London, Ontario`. Never `IMG_4821.jpg` or keyword stuffing. |
| Filenames | `commercial-security-window-film-london-ontario.jpg`, not `DSC00123.jpg` |
| Format | WebP with JPEG fallback |
| Compression | Under 200 KB for full-width images; under 100 KB elsewhere |
| Dimensions | `width` and `height` attributes on every image, to prevent layout shift (CLS) |
| Lazy loading | `loading="lazy"` on everything below the fold |
| Before/after | Build a comparison gallery per service — highest-converting asset type in this industry |
| Originality | **Use real job photos.** Stock window-film imagery is instantly recognisable and undermines the local, real-business signal that this entire strategy depends on. |

---

## 8. Conversion elements

SEO delivers the visit; these convert it. Ranking without converting is a cost centre.

| Element | Status | Recommendation |
|---|---|---|
| Click-to-call phone | **[CHECK]** | `tel:` link in a sticky mobile header. Most local searches are mobile and calls are the primary conversion. |
| Quote request form | **[CHECK]** | Short form — name, phone, email, property type, service. Every extra field costs conversions. |
| Free-assessment CTA | **[CHECK]** | Repeat above the fold, mid-page, and at the foot of every service page. |
| Trust badges | Not found | Certifications, insurance, warranty, years in business — above the fold. |
| Review snippets | Not found | Pull live Google reviews onto service pages. |
| Live chat / WhatsApp | **[CHECK]** | Worth testing for commercial enquiries. |
| Business hours | **[CHECK]** | Must appear on-site and match GBP exactly — see doc 04. |
| Service-area statement | Not found | "Serving London, St. Thomas, Woodstock, Strathroy, Sarnia and Southwestern Ontario" in the footer sitewide. |

---

## 9. On-page priority order

| Priority | Task | Effort | Impact |
|---|---|---|---|
| 🔴 1 | Rewrite all six title tags | 1 h | **Very high** |
| 🔴 2 | Write meta descriptions for all pages | 1 h | High |
| 🔴 3 | Add NAP + service areas to the sitewide footer | 1 h | **Very high** |
| 🔴 4 | Fix H1s to include geo modifiers | 2 h | High |
| 🔴 5 | Replace "Canada's premier" with local positioning | 30 m | High |
| 🟠 6 | Build the five new service pages | 12 h | **Very high** |
| 🟠 7 | Add E-E-A-T signals to `/about/` | 3 h | High |
| 🟠 8 | Fix image alt text and filenames sitewide | 3 h | Medium |
| 🟠 9 | Implement the internal linking rules | 3 h | Medium-high |
| 🟡 10 | Build `/projects/` with real photography | 10 h | Medium-high |
| 🟡 11 | Launch `/blog/` with the first four Cluster I articles | 16 h | Medium |

**Items 1–5 total roughly 5.5 hours and represent the highest return-per-hour work in this entire audit.**
