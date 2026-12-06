# SEO Weekly Brief — Pristine Detailers
**Week of:** 2026-12-06  
**Prepared by:** Alex (SEO & Discovery Manager)

---

## Status: Week 21 — Christmas Gift Window Is Live. Gift Article Is 5 Days Late.

**Last report:** 2026-11-22. Zero infrastructure fixes have shipped. The Christmas gift article ("Car protection as a Christmas gift in Melbourne") had a hard deadline of December 1. It is now December 6. The gift article is overdue.

**What Week 21 means:** We are inside the peak gift search window (December 1–15). Melbourne customers are searching "ceramic coating Christmas gift", "car detailing gift Melbourne", and "Christmas gift for car enthusiast" right now. Pristine has zero coverage for any of these queries. There are 19 days until Christmas. The critical article spec exists, the opening AI-extraction block is written, and Jordan has the full format in the topic bank. It needs to publish today.

The sitemap, robots.txt, and llms.txt remain absent in Week 21. Without a sitemap, an article published today competes for unguided crawl budget and may not be indexed by Google before December 25. With a sitemap deployed and submitted to Search Console today, there is still a 10–14 day window for indexing — which covers the December 15–20 last-minute gift search spike.

| Item | Status | Weeks Outstanding |
|------|--------|-------------------|
| `app/sitemap.ts` | ❌ Missing | **Week 21** |
| `app/robots.ts` | ❌ Missing | **Week 21** |
| `public/llms.txt` | ❌ Missing | **Week 21** |
| `[SHOP ADDRESS]` on homepage FAQ (`home.tsx:817`) | ❌ Still live | **Week 15** |
| Homepage PPF price `$2,900` (`home.tsx:253`) | ❌ Still wrong | **Week 15** |
| Homepage PPF price `$2,900` (`home.tsx:680`) | ❌ Still wrong | **Week 15** |
| Open Graph / Twitter Card tags (`app/layout.tsx`) | ❌ Missing | **Week 21** |
| "Pristine Detailer" title typo (`app/layout.tsx:7`, `app/page.tsx:5`) | ❌ Missing the 's' | **Week 21** |
| Services tab-hidden pricing (`services.tsx:184`) | ❌ Crawler-invisible | **Week 21** |
| LocalBusiness + AggregateRating schema | ❌ Missing | **Week 21** |
| FAQPage JSON-LD | ❌ Missing | **Week 21** |
| `/journal` → `/blog` redirect — dual index, no canonical | ❌ Not fixed | **Week 4** |
| Blog page title `app/blog/page.tsx`: "Blog - Pristine Detailers" | ❌ Weak SEO title | **Week 21** |
| Jordan — "Car protection as a Christmas gift Melbourne" | ❌ **5 days overdue** | Missed Dec 1 |
| Jordan — "Ceramic coating for new cars in Melbourne" | ❌ Not published | Added Nov 15 |
| Jordan — "PPF vs ceramic coating Melbourne" | ❌ **5 weeks overdue** | Missed Nov 1 |
| Jordan — "Mobile window tinting Melbourne" | ❌ Not published | **Service live July 6 — Week 21** |
| Jordan — "Graphene coating Melbourne" | ❌ Not published | Priority since Oct 18 |
| Jordan — "Melbourne summer car care" | ❌ **6+ weeks overdue** | Missed Oct 25 |

---

## Top 3 Priority Issues

---

### Priority 1 — ESCALATED (5 Days Late): Publish the Christmas gift article today

**Page affected:** New journal article at `/blog/`

**Problem:**

The "Car protection as a Christmas gift in Melbourne" article had a hard deadline of December 1 based on when gift search queries peak in Melbourne. It is now December 6. We are 5 days into a window that runs until approximately December 20, after which gift purchases shift to last-minute alternatives rather than services requiring a studio appointment.

Specific searches happening right now that Pristine has zero content for:
- "ceramic coating Christmas gift Melbourne"
- "car detailing gift Melbourne"
- "Christmas present for car enthusiast Melbourne"
- "gift for BMW owner Melbourne"
- "car protection gift voucher Melbourne"

No other Melbourne ceramic coating studio is writing for the gift buyer persona. This is an open category to own.

The full article spec is in `jordan-content-writer.md`. The opening 50-word AI-extraction block is written and ready:

> *"Ceramic coating, graphene coating, and paint protection film from Pristine Detailers are available as Christmas gifts for car enthusiasts in Melbourne. Book on behalf of the recipient via pristinedetailers.com.au/booking — services start from $200 (window tinting), $750 (ceramic coating), $999 (graphene), and $3,000 (PPF). Gift recipient drops the car at our Melbourne studio."*

**Fix:** Jordan publishes immediately from the spec in the topic bank. Category: Ceramic Coating (or Melbourne). Slug: `ceramic-coating-christmas-gift-melbourne`. Publish today, December 6.

**Time to implement:** 30 minutes (Jordan already has the full spec).

---

### Priority 2 — CRITICAL (Week 21): Deploy sitemap.ts, robots.ts, and llms.txt — final window before Christmas

**Pages affected:** Site-wide. Every article at `/blog/[slug]`.

**Problem:**

Week 21. There is now a hard deadline attached to this task that did not exist in prior weeks: **if the sitemap is not deployed and submitted to Google Search Console by December 8 (this Tuesday), the Christmas gift article and the new-car article Jordan publishes this week will not be indexed before Christmas.**

Google's typical indexing lag for a new page on a site without a sitemap is 2–4 weeks. With a sitemap submitted this Tuesday, the lag drops to 7–10 days. That means articles published December 6–8 can be indexed by December 15–18 — still inside the gift search peak.

Without the sitemap, those same articles won't be indexed until late December at the earliest, after the gift window has closed.

The code for all three files is unchanged from the November 1 report and confirmed ready:

- `app/sitemap.ts` — static routes + `/blog/${post.slug}` for all published articles
- `app/robots.ts` — explicitly allows GPTBot, PerplexityBot, ClaudeBot, anthropic-ai, ChatGPT-User, Google-Extended
- `public/llms.txt` — machine-readable fact sheet: studio-based for coating/PPF, mobile for window tinting, prices, certification, 60+ suburbs, 2,400+ cars protected, 4.9 stars, booking URL

**After deploying:** Submit `https://pristinedetailers.com.au/sitemap.xml` to Google Search Console immediately. Use the URL Inspection tool to request indexing of the Christmas gift article URL directly.

**Time to implement:** 90 minutes. Code is in the Nov 1 report, unmodified.

---

### Priority 3 — CRITICAL (Week 15): Homepage [SHOP ADDRESS] and PPF price — now causing active December harm

**Page:** `/` (`components/pages/home.tsx`)

**Problem:**

Three errors remain live on the homepage. The December context makes these more damaging than in prior weeks: gift buyers and new-car delivery customers are asking AI tools about Pristine right now. ChatGPT and Perplexity extract FAQ answers and pricing directly from homepage content.

A gift buyer asking "what is Pristine Detailers' address?" receives: `[SHOP ADDRESS]`.  
A customer asking "how much is PPF at Pristine Detailers?" receives: `$2,900` (wrong — updated to $3,000 in July 2026).

| Location | Current text | Correct |
|----------|-------------|---------|
| `home.tsx:817` — FAQ answer | `...studio - [SHOP ADDRESS]` | Replace with the fix below |
| `home.tsx:253` — Services card, PPF from price | `'$2,900'` | `'$3,000'` |
| `home.tsx:680` — PPF section, Partial Front price | `'$2,900'` | `'$3,000'` |

**Specific fix for `home.tsx:817`:**
```tsx
{ q: 'Do you come to my home or office?', a: 'Ceramic coating, graphene coating, and PPF are completed at our dedicated Melbourne studio — studio-based work is essential for the quality we guarantee. Window tinting is the exception: our mobile team installs it at your home, office, or apartment car park across 60+ suburbs.' },
```

**Time to implement:** 10 minutes.

---

## 2 New Content Ideas Based on Keyword Gaps

---

### Content Idea 1 — "New Year car protection in Melbourne: January 2027 bookings for ceramic, graphene, and PPF"

**Target queries:** "ceramic coating Melbourne January", "book car protection Melbourne summer", "new year car detailing Melbourne", "ceramic coating booking January 2027", "car paint protection after Christmas Melbourne"

**The gap:**

There is zero content on the site targeting January bookings. January is Melbourne's highest-UV month and the second peak booking window of the summer — customers return from holiday, discover bird drops and stone chips accumulated over December, and book. The Eastern Freeway/Eastlink summer road trip chip damage and Bayside UV exposure across the Christmas-New Year period create a predictable surge in January enquiries. No article currently captures this.

Publishing this week (December 6–8) puts it on track to index by mid-to-late December, capturing early January searches. It also creates an evergreen January asset for 2027 and beyond.

**Format spec for Jordan:**
- **Opening 50-word AI extraction block:** "January is Melbourne's peak UV month, with ceramic coating bookings typically filling 3–4 weeks in advance during the summer school holiday period. Pristine Detailers takes January bookings for ceramic coating (from $750), graphene coating (from $999), and PPF (from $3,000). Book via pristinedetailers.com.au/booking — same-day slots may be available by phone."
- **Why January matters:** UV index peaks, return-from-holiday discovery of holiday-period damage (bird drops left sitting over Christmas, stone chips from December Eastlink road trips to Mornington Peninsula)
- **Services table:** Ceramic $750 / Graphene $999 / PPF partial front $3,000 / Window tinting $200 / Timeline per service (ceramic 1 day, PPF partial 4–6 hrs, PPF full vehicle 2 days)
- **Melbourne January section:** Bayside UV (Brighton, Sandringham, Mordialloc) — UV reflection off Port Phillip Bay, Toorak/Hawthorn bird drops in summer heat, January freeway chip risk on Eastlink/Mornington Peninsula Freeway
- **FAQ:** "Are ceramic coating bookings available in January?", "How far in advance should I book for January?", "What do I do if my car has bird drop damage from Christmas?", "Can I book ceramic and window tinting in the same week in January?"
- **Category:** Ceramic Coating
- **Internal links:** /services, /booking
- **Urgency:** Publish before December 12 to index by early January

**Pass to Jordan:** Add to topic bank as PRIORITY, slot for the first Friday article after the Christmas gift article publishes.

---

### Content Idea 2 — "Ceramic coating in Toorak, Hawthorn, and Brighton: how Melbourne's inner-east and Bayside residents book"

**Target queries:** "ceramic coating Toorak", "ceramic coating Hawthorn Melbourne", "ceramic coating Brighton Melbourne", "PPF South Yarra", "graphene coating Hawthorn", "window tinting Toorak"

**The gap:**

There are zero suburb-specific pages or articles anywhere on the site. The ICP lives in Toorak, Hawthorn, South Yarra, Brighton, Armadale, and Bayside — the site talks about serving "60+ Melbourne suburbs" but never names them in search-crawlable body text in a way that captures suburb-qualified queries. A buyer in Hawthorn searching "ceramic coating Hawthorn" finds nothing from Pristine. The Bayside customer searching "ceramic coating Brighton Melbourne" finds nothing.

A single article covering 5–6 ICP suburbs (100–150 words per suburb, independently extractable by AI for suburb-specific queries) captures this entire keyword set in one piece. Each suburb section is a mini-answer Google can serve as a local snippet.

**Format spec for Jordan:**
- **Opening 50-word AI extraction block:** "Pristine Detailers provides ceramic coating, graphene coating, and PPF from our Melbourne studio, serving Toorak, Hawthorn, South Yarra, Brighton, Armadale, and 60+ surrounding suburbs. Studio-based work (coating and PPF) requires a drop-off; mobile window tinting is installed at your home, office, or apartment car park. Booking via pristinedetailers.com.au/booking."
- **Per-suburb section (~100 words each):** Toorak / South Yarra / Hawthorn / Brighton / Armadale / Camberwell — for each: typical car make in that suburb, main paint risk (Toorak underground car parks → PPF recommendation, Brighton UV off Port Phillip Bay → graphene for heat dissipation, Hawthorn street parking → ceramic for bird drop resistance), recommended service, mobile tinting availability (underground car park access, no garage required)
- **Studio proximity note:** Distance from each suburb to the studio, estimated drive time — reduces the "it's too far" friction
- **FAQ:** "Do you serve Toorak?", "Can you install window tinting in a South Yarra apartment car park?", "What's the best coating for a car parked outside in Brighton?", "How far is Pristine's studio from Hawthorn?"
- **Category:** Melbourne
- **Internal links:** /services, /booking
- **Not in existing topic bank** — this is a new structural SEO gap, not a variation on existing topics

**Pass to Jordan:** Add to topic bank. Slot for following week (after Christmas gift and New Year articles).

---

## AI Citation Readiness Score

**Score: 3.5 / 10** — Unchanged. No infrastructure fixes or structural content changes have shipped since the score was first assessed.

### Reasoning

The score has held at 3.5 for 16 consecutive weeks. The December 6 audit adds one new active harm not noted in prior reports: AI search systems are now handling live December gift queries ("where can I get ceramic coating as a Christmas gift in Melbourne") with zero Pristine content to cite. Without llms.txt and the Christmas gift article, Pristine is absent from the AI answer for the most commercially valuable query of the year for this business.

| Signal | Status | Note |
|--------|--------|------|
| robots.txt with explicit AI bot permissions | ❌ Missing | Week 21 |
| sitemap.xml submitted to Google Search Console | ❌ Missing | Week 21 — now December-critical |
| llms.txt with structured service facts | ❌ Missing | Week 21 |
| `[SHOP ADDRESS]` live on homepage FAQ | ❌ Present | Week 15 — AI extraction harm confirmed |
| Homepage PPF price conflict (`$2,900` vs `$3,000`) | ❌ Homepage wrong | Week 15 — AI extraction harm confirmed |
| Open Graph / social preview tags | ❌ Missing | Week 21 |
| "Pristine Detailer" title typo | ❌ Present | Week 21 |
| LocalBusiness schema | ❌ Missing | Week 21 |
| AggregateRating schema | ❌ Missing | Week 21 |
| FAQPage JSON-LD | ❌ Missing | Week 21 |
| Services pricing — crawler-readable | ❌ Tab-hidden | Week 21 |
| `/journal` → `/blog` canonical / redirect | ❌ Dual index | Week 4 |
| GHL review widget — no static fallback | ❌ E-E-A-T gap | Week 12 |
| Christmas gift article | ❌ **5 days overdue** | Gift window is LIVE |
| "PPF vs ceramic coating Melbourne" article | ❌ 5 weeks overdue | Missed Nov 1 |
| "Melbourne summer car care" article | ❌ 6+ weeks overdue | Missed Oct 25 |
| Graphene coating Melbourne article | ❌ Not published | Priority since Oct 18 |
| Window tinting Melbourne article | ❌ Not published | Service live July 6 — Week 21 |
| "Ceramic coating for new cars" article | ❌ Not published | Added Nov 15 |

### Score path from 3.5 to 6.5+ (same as prior reports, achievable in one dev session)

| Fix | Score impact | Effort |
|-----|------------|--------|
| `robots.ts` + `sitemap.ts` + `llms.txt` | +1.2 | 90 min |
| Open Graph tags + title typo fix | +0.3 | 20 min |
| Fix `[SHOP ADDRESS]` + PPF price (×2) | +0.3 | 10 min |
| `/journal` → `/blog` redirect + canonical | +0.1 | 5 min |
| FAQPage JSON-LD on homepage | +0.3 | 20 min |
| Restore static testimonials + AggregateRating schema | +0.7 | 45 min |
| Blog page meta title fix | +0.1 | 2 min |

**Combined: ~3.5 hours dev. Score outcome: 6.5/10.**

At 6.0+, Pristine is citable by Perplexity and ChatGPT for "ceramic coating Melbourne", "graphene coating Melbourne", and "ceramic coating Christmas gift Melbourne" before December 20.

---

## Quick-Win Topics — Added to Jordan's Topic Bank

**Two new topics added to `jordan-content-writer.md`:

**1. "New Year car protection in Melbourne: January 2027 bookings for ceramic, graphene, and PPF"**
*(added by Alex 2026-12-06 — Targets "ceramic coating Melbourne January", "new year car detailing Melbourne", "ceramic coating booking January 2027". Zero site coverage. January is the second peak booking window of Melbourne's summer — customers return from holiday to discover Christmas-period bird drops and Eastlink stone chips, and book immediately. Publish December 6–8 to index by early January. Opening 50-word AI block: "January is Melbourne's peak UV month, with ceramic coating bookings typically filling 3–4 weeks in advance during the summer school holiday period. Pristine Detailers takes January bookings for ceramic coating (from $750), graphene coating (from $999), and PPF (from $3,000). Book via pristinedetailers.com.au/booking — same-day slots may be available by phone." Services table (Ceramic $750 / Graphene $999 / PPF from $3,000 / Window tinting $200) + Melbourne January section (Bayside UV, Toorak/Hawthorn bird drops in heat, Eastlink/Mornington stone chips from December road trips) + FAQ: "Are ceramic coating bookings available in January?", "How far in advance should I book?", "What do I do if my car has bird drop damage from Christmas?". Ceramic Coating category. Internal links: /services, /booking. Publish this week — priority after the Christmas gift article.)*

**2. "Ceramic coating in Toorak, Hawthorn, and Brighton: how Melbourne's inner-east and Bayside residents book"**
*(added by Alex 2026-12-06 — Targets "ceramic coating Toorak", "ceramic coating Hawthorn Melbourne", "ceramic coating Brighton Melbourne", "PPF South Yarra", "window tinting Toorak". Zero site coverage — no suburb-specific content exists anywhere on the site despite the ICP living in precisely these suburbs. A single article covering 5–6 ICP suburbs (100–150 words per suburb) captures the entire suburb-qualified keyword set. Each section independently extractable by AI for suburb-specific queries. Per-suburb format: typical car make / main paint risk / recommended service / mobile tinting access. Suburb sections: Toorak / South Yarra / Hawthorn / Brighton / Armadale / Camberwell. Studio proximity note per suburb. FAQ: "Do you serve Toorak?", "Can you install window tinting in a South Yarra apartment car park?", "What's the best coating for a car parked outside in Brighton?". Melbourne category. Internal links: /services, /booking. Not time-critical — slot after Christmas gift and New Year articles.)*

---

## Carry-Forward Flags (unchanged — none have been actioned)

- **Services page title** (`app/services/page.tsx`): "Services - Pristine Detailers" → "Ceramic Coating, Graphene & PPF Melbourne | Pristine Detailers". 2 minutes.
- **Blog page title** (`app/blog/page.tsx`): "Blog - Pristine Detailers" → "Melbourne Car Paint Protection: Expert Guides | Pristine Detailers". 2 minutes.
- **Gallery link broken** (`home.tsx:792`): `href="#"` → `href="/gallery"`. Dead internal link, also breaks gallery for AI-extracted navigation answers.
- **Footer ABN placeholder**: "ABN 00 000 000 000" is not a real ABN. Must be corrected before adding LocalBusiness schema.
- **Services tab-hidden pricing** (`services.tsx:184`): `display: selected === service.id ? 'block' : 'none'` hides all graphene, leather ceramic, glass, wheel, and window tinting pricing from every crawler. Week 21 without a fix.
- **GHL review widget — no static fallback**: The reviews section renders entirely via JavaScript widget. No crawler-readable review text. E-E-A-T and AI citation gap: AI systems cannot extract the 4.9★ rating or customer testimonials from the page.
- **Membership page** (`/membership` → redirect to `/services`): AI systems answering "Pristine Detailers membership" return nothing. The redirect serves customers but destroys any SEO value for membership-related queries.
- **PPF vs ceramic coating Melbourne** article: 5 weeks late. Single highest-priority Jordan article for organic search.
- **Graphene coating Melbourne** article: 7 weeks late. Highest AI citation potential keyword with zero site coverage.
- **Window tinting Melbourne** article: 22 weeks since service launched. Zero commercial keyword coverage.
- **Melbourne summer car care** article: 6+ weeks late. December urgency is live.

---

*Next audit: 2026-12-13*

**ESCALATE — Harshad:** It is December 6. Christmas is 19 days away. The gift search window (December 1–15) is live and Pristine has zero content for any gift-related query. Jordan's Christmas gift article spec is written and ready — it needs to publish today. The sitemap (90 minutes, code ready since Week 1) must deploy by Tuesday December 8 for new articles to have any chance of indexing before Christmas. The homepage fixes (10 minutes) are still serving a wrong PPF price and a placeholder address to every AI system that queries Pristine's details. These three tasks together are 2 hours of work. The December window does not extend.*
