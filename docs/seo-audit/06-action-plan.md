# 06 — Prioritised Action Plan

---

## How this plan is ordered

Sequenced by **return per hour of work**, not by category. The consistent finding across this audit is that a small number of cheap, fast fixes address most of the visibility gap, while the expensive work (content, links, reviews) compounds slowly and should start early but is not where the first wins come from.

**Three things gate everything else and must happen first:**

1. **The automotive vs. architectural decision** ([01 §4](./01-keyword-research.md), [04 §2.2](./04-local-seo.md)) — determines the GBP primary category and the entire keyword set. 30 minutes with the client.
2. **Google Business Profile claimed and verified** ([04 §2.1](./04-local-seo.md)) — verification can take days. Start immediately even if nothing else does.
3. **Google Search Console + GA4** ([03 §7](./03-technical-seo.md)) — without these, none of the work below is measurable.

---

## Phase 0 — Prerequisites (Week 1, ~5 hours)

| # | Task | Owner | Hours | Doc |
|---|---|---|---|---|
| 0.1 | **Decide: automotive, architectural, or both?** | Client | 0.5 | [01 §4](./01-keyword-research.md) |
| 0.2 | Claim and verify Google Business Profile; check for duplicates | SEO | 2 | [04 §2.1](./04-local-seo.md) |
| 0.3 | Set up Google Search Console; verify domain; submit sitemap | SEO | 1 | [03 §7](./03-technical-seo.md) |
| 0.4 | Set up GA4 with `phone_call_click`, `form_submit`, `quote_request` events | SEO | 1.5 | [03 §7](./03-technical-seo.md) |
| 0.5 | Run [07-verification-checklist.md](./07-verification-checklist.md) end to end | SEO | 0.75 | [07](./07-verification-checklist.md) |
| 0.6 | Confirm founding year, certifications, insurance, warranty terms | Client | 0.5 | [02 §5.3](./02-on-page-seo.md) |
| 0.7 | Pull a baseline: current rankings, reviews, backlinks, traffic | SEO | 1 | — |

**Do not skip 0.7.** Without a baseline there is no way to demonstrate progress, and this plan takes months to fully pay out.

---

## Phase 1 — The quick wins (Weeks 1–2, ~12 hours)

> **This phase delivers the largest share of the achievable gain for the least work.** If budget only covers one phase, make it this one.

| # | Task | Hours | Impact | Doc |
|---|---|---|---|---|
| 1.1 | Rewrite all 6 title tags with London/Ontario modifiers | 1 | **Very high** | [02 §1.3](./02-on-page-seo.md) |
| 1.2 | Write meta descriptions for all pages | 1 | High | [02 §2](./02-on-page-seo.md) |
| 1.3 | Add sitewide footer: NAP, `tel:` link, hours, service-area line | 1 | **Very high** | [04 §3.3](./04-local-seo.md) |
| 1.4 | Deploy `LocalBusiness` JSON-LD schema | 2 | **Very high** | [04 §5](./04-local-seo.md) |
| 1.5 | Set GBP primary + secondary categories | 0.5 | **Very high** | [04 §2.3](./04-local-seo.md) |
| 1.6 | Complete every GBP field: description, services, attributes, hours, opening date | 3 | **Very high** | [04 §2.5–2.6](./04-local-seo.md) |
| 1.7 | Add geo modifiers to all H1s | 1 | High | [02 §3](./02-on-page-seo.md) |
| 1.8 | Replace "Canada's premier window film business" with local positioning | 0.5 | High | [02 §5.2](./02-on-page-seo.md) |
| 1.9 | Add UTM tags to the GBP website link | 0.25 | Measurement | [04 §2.10](./04-local-seo.md) |
| 1.10 | Add "London, Ontario" naturally into existing body copy on all 6 pages | 1.5 | High | [04 §6](./04-local-seo.md) |

**Expected result:** geo-modified terms begin surfacing within 2–4 weeks. GBP impressions typically rise sharply once the profile is complete — this is normally the first visible movement.

---

## Phase 2 — Foundations (Weeks 3–6, ~30 hours)

| # | Task | Hours | Impact | Doc |
|---|---|---|---|---|
| 2.1 | **Launch the review request process** — SMS/email templates, job-workflow step, logging | 2 setup + ongoing | **Very high** | [04 §4.3](./04-local-seo.md) |
| 2.2 | Respond to every existing review | 1 | Medium-high | [04 §4.5](./04-local-seo.md) |
| 2.3 | Upload 30+ real project photos to GBP | 3 | High | [04 §2.7](./04-local-seo.md) |
| 2.4 | Claim the Birdeye listing; fix the name and the Automotive category | 1 | Medium-high | [04 §3.2](./04-local-seo.md) |
| 2.5 | Audit manufacturer certifications; claim all dealer-locator listings | 4 | **Very high** | [05 §2.1](./05-off-page-seo.md) |
| 2.6 | Build Tier 1 citations — 10 core listings | 6 | High | [04 §8.1](./04-local-seo.md) |
| 2.7 | Create Facebook Business Page + LinkedIn Company Page | 2 | High | [05 §4](./05-off-page-seo.md) |
| 2.8 | Seed GBP Q&A with 12 questions and official answers | 2 | Medium-high | [04 §2.9](./04-local-seo.md) |
| 2.9 | Add embedded map + driving directions to `/contact/` | 1 | Medium | [04 §3.3](./04-local-seo.md) |
| 2.10 | Add E-E-A-T signals to `/about/`: founding year, team, certifications, insurance, warranty | 3 | High | [02 §5.3](./02-on-page-seo.md) |
| 2.11 | Fix image alt text and filenames sitewide | 3 | Medium | [02 §7](./02-on-page-seo.md) |
| 2.12 | Run PageSpeed Insights; compress images; fix LCP | 4 | Medium | [03 §3](./03-technical-seo.md) |
| 2.13 | **Start weekly Google Posts** | 0.5/week | Medium-high | [04 §2.8](./04-local-seo.md) |

---

## Phase 3 — Content build-out (Weeks 7–16, ~60 hours)

| # | Task | Hours | Impact | Doc |
|---|---|---|---|---|
| 3.1 | Build `/commercial-window-film/` | 3 | **Very high** | [02 §4.3](./02-on-page-seo.md) |
| 3.2 | Build `/security-window-film/` | 3 | **Very high** | [01 Cluster C](./01-keyword-research.md) |
| 3.3 | Build `/privacy-decorative-film/` | 3 | High | [01 Cluster D](./01-keyword-research.md) |
| 3.4 | Build `/residential-window-film/` | 3 | High | [01 Cluster B](./01-keyword-research.md) |
| 3.5 | Build `/solar-energy-window-film/` | 3 | High | [01 Cluster E](./01-keyword-research.md) |
| 3.6 | Convert `/services/` into a hub page linking to all children | 2 | Medium | [02 §4.3](./02-on-page-seo.md) |
| 3.7 | Rewrite `/anti-graffiti-window-films/` with geo targeting + cost comparison | 3 | High ⭐ | [01 Cluster F](./01-keyword-research.md) |
| 3.8 | Rewrite `/custom-printed-plotted-film/` with geo targeting | 2 | Medium | [01 Cluster G](./01-keyword-research.md) |
| 3.9 | Narrow `/blinds/` to low-competition modifiers | 1.5 | Low | [01 Cluster H](./01-keyword-research.md) |
| 3.10 | Build `/service-areas/` hub | 4 | Medium-high | [04 §7.1](./04-local-seo.md) |
| 3.11 | Build `/projects/` with real photography and 3–5 case studies | 10 | High | [05 §3.2](./05-off-page-seo.md) |
| 3.12 | Add `Service` + `FAQPage` schema to all service pages | 3 | Medium-high | [03 §5](./03-technical-seo.md) |
| 3.13 | Implement the internal linking rules | 3 | Medium-high | [02 §6](./02-on-page-seo.md) |
| 3.14 | Launch `/blog/`; publish the first 4 Cluster I articles | 16 | Medium | [01 Cluster I](./01-keyword-research.md) |

⭐ **3.7 is the highest return in this phase** — the page already exists, the competition is near zero, and it needs only geo-targeting plus a cost table.

---

## Phase 4 — Expansion and authority (Months 5–12, ongoing)

| # | Task | Cadence | Impact | Doc |
|---|---|---|---|---|
| 4.1 | Build Tier 1 city pages — **only as real projects are completed there** | 1/month | High (cumulative) | [04 §7](./04-local-seo.md) |
| 4.2 | Sustain review generation at 10+/month | Ongoing | **Very high** | [04 §4](./04-local-seo.md) |
| 4.3 | Publish 2 blog articles per month | Ongoing | Medium | [01 Cluster I](./01-keyword-research.md) |
| 4.4 | Publish the two flagship link-magnet guides | Months 5–6 | Medium-high | [05 §3.1](./05-off-page-seo.md) |
| 4.5 | Join IWFA, Chamber of Commerce, BOMA, BIAs | Months 5–7 | High | [05 §2.2–2.3](./05-off-page-seo.md) |
| 4.6 | Run the competitor backlink gap analysis; pursue replicable links | Month 5, then quarterly | High | [05 §5](./05-off-page-seo.md) |
| 4.7 | Local media outreach; anti-graffiti expert pitch | Opportunistic | Medium | [05 §3.3](./05-off-page-seo.md) |
| 4.8 | Add 1 case study per month | Ongoing | Medium-high | [05 §3.2](./05-off-page-seo.md) |
| 4.9 | Launch YouTube; publish install videos | Ongoing | Medium | [05 §4](./05-off-page-seo.md) |
| 4.10 | Weekly Google Posts | Ongoing | Medium | [04 §2.8](./04-local-seo.md) |
| 4.11 | Quarterly citation audit | Quarterly | Medium | [04 §8.4](./04-local-seo.md) |
| 4.12 | Monthly grid-based rank scan | Monthly | Measurement | [04 §9.1](./04-local-seo.md) |

---

## Effort and impact summary

| Phase | Hours | Timeline | Share of expected gain |
|---|---|---|---|
| Phase 0 — Prerequisites | 5 | Week 1 | Enabling |
| **Phase 1 — Quick wins** | **12** | **Weeks 1–2** | **Largest single block** |
| Phase 2 — Foundations | 30 | Weeks 3–6 | Substantial |
| Phase 3 — Content | 60 | Weeks 7–16 | Substantial |
| Phase 4 — Expansion | Ongoing | Months 5–12 | Compounding |

**Total to end of Phase 3: roughly 107 hours.**

The distribution is the important part: **Phase 1 is 11% of the hours and delivers the largest share of the near-term gain**, because the site's core problem is missing geographic signals rather than missing content or missing links. Fixing the signals is cheap. Everything after that is competitive positioning.

---

## KPIs

Baseline everything in Phase 0.7, then report monthly.

### Primary

| KPI | Baseline | 90 days | 6 months | 12 months |
|---|---|---|---|---|
| Quote requests from organic + GBP | **[CHECK]** | +50% | +150% | +300% |
| Calls from GBP | **[CHECK]** | +100% | +250% | +500% |
| Google reviews | **[CHECK]** (15 on Birdeye) | 40+ | 75+ | 120+ |
| Average rating | **[CHECK]** | 4.7+ | 4.7+ | 4.7+ |
| Map-pack top-3 for primary keywords | ~0 | 2–3 terms | 5–7 terms | 8–10 terms |

### Secondary

| KPI | 90 days | 6 months | 12 months |
|---|---|---|---|
| Indexed pages | 12+ | 20+ | 30+ |
| Organic sessions | +40% | +120% | +250% |
| Referring domains | 15+ | 30+ | 50+ |
| Keywords ranking top 10 | 10+ | 25+ | 50+ |
| GBP profile views | +100% | +250% | +400% |
| Direction requests | +80% | +200% | +350% |

### Health checks

Monitor monthly; investigate immediately if any of these move the wrong way:

- Google Search Console manual actions — must remain **zero**
- Crawl errors and coverage issues — trending down
- Core Web Vitals — all URLs passing
- NAP consistency across the top 20 citations — 100%
- Review response rate — 100%
- Average review response time — under 48 hours

---

## Budget considerations

Hard costs, separate from labour:

| Item | Approx. annual cost (CAD) |
|---|---|
| IWFA membership | $400–1,200 |
| London Chamber of Commerce | $400–900 |
| BOMA membership | $500–1,500 |
| BIA membership | Varies; often included in commercial property levies |
| BBB accreditation | $500–1,000 |
| Rank tracking (Local Falcon / BrightLocal) | $300–900 |
| Backlink tool (Ahrefs / Semrush) | $1,400–3,000 |
| Professional photography (one strong session) | $500–1,500 |

**If budget is tight, prioritise in this order:** professional photography → rank tracking → Chamber of Commerce → IWFA. Photography first, because it improves GBP engagement, on-site conversion, social content and case studies simultaneously — it is the only line item that pays into every other channel at once.

Manufacturer dealer-locator listings ([05 §2.1](./05-off-page-seo.md)) are typically **free** if the certifications are already held. Check those before spending anything.

---

## The one-sentence version

**Tell Google the business is in London, Ontario — in the title tags, the footer, the schema and the Google Business Profile — then build reviews relentlessly; everything else is optimisation on top of that.**
