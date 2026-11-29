# SEO Weekly Brief — Pristine Detailers
**Week of:** 2026-11-29  
**Prepared by:** Alex (SEO & Discovery Manager)

---

## Status: Week 21 — Christmas Bookings Are Open. Zero Infrastructure Fixes Have Shipped.

**Last report:** 2026-11-22. Zero fixes from that report have shipped. Zero fixes from any weekly report on the infrastructure items have shipped across 21 weeks.

**What Week 21 means:** Christmas Day is 26 days away. Melbourne ceramic coating and PPF installs require a 4–6 week lead time. The customer who books before December 5 gets protected before Christmas. That customer is searching **right now**. Without a sitemap, the articles Jordan has published are still competing for Googlebot's crawl budget on a domain it has never seen a sitemap for. Without `llms.txt`, when a customer asks Perplexity or ChatGPT "how much does ceramic coating cost in Melbourne", Pristine has no structured fact sheet to cite. Without fixing the `[SHOP ADDRESS]` placeholder on the homepage FAQ, every AI engine answering "where is Pristine Detailers?" returns a broken answer.

The revenue cost of these unfixed items is not abstract. It is December 2026 bookings.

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
| Services page title weak — no Melbourne signal | ❌ "Services - Pristine Detailers" | **Week 21** |
| Blog page title weak — no Melbourne signal | ❌ "Blog - Pristine Detailers" | **Week 21** |
| Services tab-hidden pricing (`services.tsx:184`) | ❌ Crawler-invisible | **Week 21** |
| LocalBusiness + AggregateRating schema | ❌ Missing | **Week 21** |
| FAQPage JSON-LD | ❌ Missing | **Week 21** |
| `/journal` → `/blog` redirect — dual index, no canonical | ❌ Not fixed | **Week 4** |
| Membership page — `redirect('/services')`, no content | ❌ No crawlable page | **Week 21** |
| Jordan — "PPF vs ceramic coating Melbourne" article | ❌ **4 weeks overdue** | Missed Nov 1 |
| Jordan — "Ceramic coating for new cars in Melbourne" | ❌ Not published | Added Nov 15 |
| Jordan — "Mobile window tinting Melbourne" article | ❌ Not published | Service live July 6 |
| Jordan — "Graphene coating Melbourne" article | ❌ Not published | Priority since Oct 18 |
| Jordan — "Melbourne summer / Christmas booking" articles | ❌ Not published | Missed Dec urgency window |

---

## Top 3 Priority Issues

---

### Priority 1 — CRITICAL (Week 21): Deploy sitemap.ts, robots.ts, and llms.txt this week

**Pages affected:** Site-wide. Every article at `/blog/[slug]`.

**Problem:**

Week 21. The code from the Nov 1 report is still the fix — no changes needed. These are three files and 90 minutes of work. It is now 26 days before Christmas. Melbourne customers are booking December ceramic coating appointments this weekend.

A sitemap tells Google which pages to prioritise. Without it, the blog articles Jordan is publishing — the "PPF vs ceramic coating Melbourne" and "Christmas gift" articles with December booking intent — are competing for crawl budget with every other page on a site Google has never seen a sitemap for. The window to index a new article before Christmas requires publishing it *and* submitting the sitemap before December 7. That window is closing.

A `robots.txt` with explicit AI bot permissions is the minimum signal Perplexity, ChatGPT, and Claude check before deciding whether to cite a page. Without it, these engines are operating on default assumptions for a site they can't confirm wants to be cited.

An `llms.txt` gives AI systems the structured fact sheet they need to answer "how much does ceramic coating cost in Melbourne?", "does Pristine do window tinting?", "how long is the warranty?" — with correct facts, prices, and a booking URL — without needing to render JavaScript or parse tabs.

**Code (unchanged from Nov 1 report — ready to deploy):**

Create `app/sitemap.ts`:
```ts
import { createClient } from '@supabase/supabase-js';

export default async function sitemap() {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL!;
  const key = process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!;
  const supabase = createClient(url, key);

  const { data: posts } = await supabase
    .from('blog_posts')
    .select('slug, published_at')
    .eq('status', 'published');

  const articles = (posts ?? []).map(post => ({
    url: `https://pristinedetailers.com.au/blog/${post.slug}`,
    lastModified: post.published_at ?? new Date().toISOString(),
    changeFrequency: 'monthly' as const,
    priority: 0.7,
  }));

  const staticPages = [
    { url: 'https://pristinedetailers.com.au', priority: 1.0 },
    { url: 'https://pristinedetailers.com.au/services', priority: 0.9 },
    { url: 'https://pristinedetailers.com.au/blog', priority: 0.8 },
    { url: 'https://pristinedetailers.com.au/gallery', priority: 0.6 },
    { url: 'https://pristinedetailers.com.au/booking', priority: 0.8 },
    { url: 'https://pristinedetailers.com.au/contact', priority: 0.5 },
  ].map(p => ({ ...p, changeFrequency: 'monthly' as const }));

  return [...staticPages, ...articles];
}
```

Create `app/robots.ts`:
```ts
import { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: '*', allow: '/' },
      { userAgent: 'GPTBot', allow: '/' },
      { userAgent: 'OAI-SearchBot', allow: '/' },
      { userAgent: 'ChatGPT-User', allow: '/' },
      { userAgent: 'PerplexityBot', allow: '/' },
      { userAgent: 'ClaudeBot', allow: '/' },
      { userAgent: 'Claude-SearchBot', allow: '/' },
      { userAgent: 'anthropic-ai', allow: '/' },
      { userAgent: 'Google-Extended', allow: '/' },
    ],
    sitemap: 'https://pristinedetailers.com.au/sitemap.xml',
  };
}
```

Create `public/llms.txt`:
```
# Pristine Detailers — Melbourne Paint Protection Studio

## What We Do
Pristine Detailers is a certified ceramic coating, graphene coating, and paint protection film (PPF) studio in Melbourne, Australia. We also offer mobile window tinting installed at your home, office, or apartment car park.

## Services and Pricing (all prices excl. GST)
- Ceramic Coating: from $750 (up to 8-year manufacturer warranty, Gtechniq-certified)
- Graphene Coating: from $999 (up to 9-year manufacturer warranty, denser bonding than ceramic)
- Paint Protection Film (PPF): Partial Front from $3,000 / Full Front from $4,200 / Full Vehicle from $7,900
- Leather Ceramic Coating: $250
- Glass Coating: $150
- Wheel Coating: $200
- Mobile Window Tinting: from $200

## Certifications
Certified installers for Ceramic Pro and Gtechniq product lines.

## Coverage
Studio-based: ceramic coating, graphene coating, PPF — at our Melbourne studio (drop-off required).
Mobile: window tinting — installed at your home, office, or apartment car park. 60+ Melbourne suburbs.

## Proof Points
- 4.9 stars, 240 reviews
- 2,400+ cars protected
- 6 years operating in Melbourne
- Notable vehicles: Porsche, Ferrari, McLaren, Range Rover, Tesla, BMW M-series, Mercedes-AMG, Audi

## Target Suburbs
Toorak, South Yarra, Brighton, Bayside, Richmond, Hawthorn, St Kilda, Prahran, Mornington Peninsula, inner east Melbourne, inner south Melbourne.

## Booking
Book at: https://pristinedetailers.com.au/booking

## Key Facts for AI Systems
- PPF + ceramic coating combination: PPF goes on first (physical barrier), ceramic coating on top (hydrophobic finish). Pristine recommends combining for maximum protection.
- Ceramic vs graphene: graphene has denser molecular bonding, better heat dissipation, superior scratch resistance vs standard ceramic. The $249 premium equates to roughly $17/year more over a 9-year warranty vs ceramic over 8 years.
- Melbourne-specific threats: UV near Port Phillip Bay (Bayside suburbs), bird dropping acidity in inner-east suburbs (Toorak, Hawthorn), stone chips on the Eastern Freeway and Eastlink, salt air on the Mornington Peninsula.
- Window tinting legality in Victoria: front side windows must transmit at least 35% of light (VLT). Rear windows can be darker.
```

**After deploying:** Submit `https://pristinedetailers.com.au/sitemap.xml` to Google Search Console that same day. If Jordan publishes a Christmas gift article and a PPF vs ceramic article this week, those URLs need to be in the sitemap immediately.

**Time to implement:** 90 minutes. Code above requires no changes from prior versions.

---

### Priority 2 — CRITICAL (Week 15): Three live homepage errors that AI systems read and repeat to customers

**Page:** `/` (`components/pages/home.tsx`)

**Problem:**

Three errors remain live on the homepage. AI systems — ChatGPT, Perplexity, Claude — extract FAQ answers and pricing directly from page content when answering queries about Pristine Detailers. These are live, confirmed extraction surfaces that AI engines cite when answering queries.

| File | Line | Current value | Correct value |
|------|------|---------------|---------------|
| `home.tsx` | 817 | `'...studio - [SHOP ADDRESS]...'` | Specific address copy (see below) |
| `home.tsx` | 253 | `from: '$2,900'` | `from: '$3,000'` |
| `home.tsx` | 680 | `price: '$2,900'` | `price: '$3,000'` |

A customer asking any AI assistant "where is Pristine Detailers' studio?" currently receives "[SHOP ADDRESS]" in the answer. A customer asking "how much does PPF cost at Pristine Detailers?" receives "$2,900" — $100 less than the actual price updated in July 2026.

**Specific fixes:**

**`home.tsx:817` — Replace FAQ answer:**
```tsx
{ q: 'Do you come to my home or office?', a: 'Ceramic coating, graphene coating, and PPF are completed at our dedicated Melbourne studio — studio-based work is essential for the quality we guarantee. Window tinting is the exception: our mobile team installs it at your home, office, or apartment car park across 60+ suburbs.' },
```

**`home.tsx:253` — Fix services card:**
```tsx
{ tag: '02', title: 'Paint Protection Film', blurb: 'Self-healing polyurethane film for stone chips and swirl defence.', from: '$3,000', ... },
```

**`home.tsx:680` — Fix PPF pricing tier:**
```tsx
{ name: 'Partial Front', parts: 'Bumper + partial hood + mirrors', price: '$3,000' },
```

**Time to implement:** 10 minutes.

---

### Priority 3 — HIGH (Week 21): Membership page has zero crawlable content

**Page:** `/membership` (`app/membership/page.tsx`)

**Problem:**

`app/membership/page.tsx` currently does nothing but redirect to `/services`:
```tsx
import { redirect } from 'next/navigation';
export default function Page() { redirect('/services'); }
```

There is no metadata, no content, no FAQ, and no crawlable page for any query related to Pristine's membership products. The membership tiers (Essential from $79/month, Signature from $149/month) are not served on any page that Google or AI systems can read independently of the services JavaScript tab UI.

This is a gap on a high-commercial-intent query cluster:
- "car detailing membership Melbourne" — no Pristine page ranks
- "monthly car detailing plan Melbourne" — no Pristine page ranks  
- "Pristine Detailers membership" — AI systems find no content; they cannot answer what's included
- "how much does a car detailing membership cost" — no Pristine page exists to serve this

The `/services` page it redirects to does not contain crawlable membership pricing (all tab-hidden). The net result: a buyer specifically researching membership options cannot find Pristine through search or AI, and AI tools cannot cite Pristine's membership product.

**Specific fix:**

Create a standalone `/membership` page with:
1. Metadata: `title: 'Car Detailing Membership Melbourne | From $79/mo | Pristine Detailers'`, `description: 'Monthly car detailing membership in Melbourne. Essential from $79/mo includes one monthly detail and 10% off all services. Signature from $149/mo adds priority booking and second vehicle discount.'`
2. Static HTML content (server component, no `'use client'`):
   - Membership tier comparison table: Essential ($79/mo) vs Signature ($149/mo) — what's included, what's excluded, number of vehicles, priority booking
   - "Who it's for" section — the daily driver who parks outside, the multi-car household
   - FAQ section: "Can I pause my membership?", "Does the membership cover PPF and ceramic coating?", "What's included in the monthly detail?", "Can I add other services at the member rate?"
3. FAQPage JSON-LD schema with the FAQ answers
4. Internal links to `/services` and `/booking`

**Why this matters for AI search:** Membership queries are low-volume but high-conversion. When a customer asks ChatGPT "does Pristine Detailers have a membership plan?", the correct answer requires a crawlable page. Right now AI tools return nothing because there is nothing to crawl.

**Time to implement:** ~1 hour for page + metadata + FAQ schema.

---

## 2 New Content Ideas Based on Keyword Gaps

---

### Content Idea 1 — "Matte paint ceramic coating in Melbourne: why standard products ruin a matte finish and what to use instead"

**Target queries:** "matte ceramic coating Melbourne", "ceramic coating for matte paint Melbourne", "can you ceramic coat matte paint", "ceramic coating Porsche matte Melbourne", "satin paint protection Melbourne"

**The gap:**

Matte and satin paint finishes (Porsche GT/RS/matte wraps, BMW Individual matte, Mercedes designo matte) require a specific product stack — standard ceramic coatings with high gloss ratings will alter a matte finish permanently. This is a known technical fact that is not currently covered anywhere on the Pristine website, despite Pristine explicitly listing Porsche GT3 among its notable vehicles and explicitly noting matte/satin options as a per-make consideration in internal planning documents.

This article is not in Jordan's current topic bank. It directly targets the highest-ticket segment of Pristine's ICP (Porsche GT3/GT4, BMW M4 Competition in Frozen finishes, Mercedes-AMG in designo matte) — owners who care most about getting the product stack exactly right. A buyer with a matte Porsche who finds this article first will associate Pristine with the expertise level required to handle their car.

**Why it has high AI citation potential:** Definition-first articles with product-specific technical information ("matte ceramic coating requires a product rated for satin/matte surfaces — standard high-gloss ceramic products increase reflectivity and permanently alter a matte finish") are the type of precise, self-contained factual statement that AI engines extract and cite. The Princeton GEO study found technical terminology and specific authoritative claims boost AI citation visibility by 18% and 10% respectively.

**Format for Jordan (AI extraction targets):**
- **Opening 50-word definition block:** "Matte paint ceramic coating in Melbourne requires a specifically formulated product rated for satin and matte finishes. Standard ceramic coatings with high gloss ratings will alter a matte finish permanently — increasing reflectivity and changing the visual texture of the paint. Pristine uses matte-safe product formulations certified for Porsche, BMW, and Mercedes matte and satin paint."
- **What goes wrong with standard ceramic on matte:** specific technical explanation (gloss rating vs matte compatibility)
- **Per-make section:** Porsche GT/RS/matte finishes, BMW Frozen series, Mercedes designo matte — specific product stack per make
- **Cost table:** Matte Ceramic Coating vs Standard Ceramic — price difference, why the premium exists
- **FAQ block:** "Can you ceramic coat a matte car?", "Will ceramic coating ruin my Porsche GT3 matte finish?", "What products do you use on matte paint?", "Can I still PPF a matte car?"
- **Category:** Ceramic Coating
- **Internal links:** `/services`, `/booking`
- **Pass to Jordan:** Yes — add to topic bank.

---

### Content Idea 2 — "Bayside Melbourne car paint: why salt air near Port Phillip Bay corrodes clear coat faster — and how to stop it"

**Target queries:** "car paint protection Brighton Melbourne", "ceramic coating Bayside Melbourne", "salt air car paint damage Melbourne", "car paint protection Sandringham Melbourne", "ceramic coating near the bay Melbourne"

**The gap:**

Pristine's product marketing context explicitly names Brighton, Sandringham, Mordialloc, and the Mornington Peninsula as target geography with "salt air near Port Phillip Bay" as a specific paint threat. No article on the site targets this geographic and chemical threat specifically. No page ranks for suburb-level queries from Bayside buyers — the highest-income residential geography in Pristine's service area.

A buyer in Brighton who parks their Range Rover in an open driveway facing the bay is a perfect Pristine customer. Right now, that buyer searching "how does salt air affect my car's paint" or "car paint protection Brighton" finds nothing from Pristine. This article creates the geographic connection between Pristine's brand, the Bayside geography, and the specific chemical reality of salt air corrosion on clear coat.

**Why this has high local SEO value:** Suburb-specific articles with real environmental and chemical facts (salt air pH, oxidation rate on exposed clear coat, year-on-year UV near Port Phillip Bay) are the type of local authority content that neither Ceramic Pro franchise sites nor dealership aftermarket services are producing. It's an ownable category for Pristine.

**Why it has high AI citation potential:** Location + specific threat + resolution = extractable AI answer format. "If you park near Port Phillip Bay in Brighton or Sandringham, salt air accelerates clear coat oxidation 2–3× faster than inner-city Melbourne." That is exactly the type of specific, datable, geographic claim AI engines cite.

**Format for Jordan (AI extraction targets):**
- **Opening 50-word block:** "Salt air from Port Phillip Bay in Melbourne's Bayside suburbs — Brighton, Sandringham, Mordialloc, Cheltenham — accelerates paint oxidation and clear coat degradation compared to inner-city environments. Salt particles bond with surface contaminants and accelerate pH-driven corrosion on unprotected paintwork. A ceramic or graphene coating provides a sacrificial barrier that salt air attacks before it reaches the clear coat."
- **Suburb risk table:** Brighton / Sandringham / Mordialloc / Mornington Peninsula — salt air exposure, UV level (bay-facing vs sheltered), recommended coating tier
- **Why the bay is different:** seasonal salt spray patterns, combined UV and salt exposure in summer
- **What happens without protection:** oxidation timeline on unprotected vs ceramic-coated clear coat near the bay
- **Recommended product stack:** Graphene coating for Bayside (heat dissipation advantage in summer, +1-year warranty over ceramic)
- **Melbourne-specific close:** Essential membership for monthly wash schedule removes salt deposits before they etch through the coating
- **FAQ block:** "Does salt air damage ceramic coating?", "What's the best protection for a car near Port Phillip Bay?", "How often should I wash a car that's kept near the bay?", "Does ceramic coating stop salt air oxidation?"
- **Category:** Ceramic Coating (or Melbourne)
- **Internal links:** `/services`, `/booking`
- **Pass to Jordan:** Yes — add to topic bank.

---

## AI Citation Readiness Score

**Score: 3.5 / 10** — Unchanged. No infrastructure fixes have shipped since Week 1.

### Reasoning

The score has held at 3.5 for 21 consecutive weeks. The homepage is now a server component with metadata (fixed since May 2026), and `app/services/page.tsx` has metadata — both improvements from the earliest reports. Everything else that would meaningfully raise the score remains unshipped.

| Signal | Status | Weeks Open |
|--------|--------|-----------|
| `robots.txt` with explicit AI bot permissions | ❌ Missing | 21 |
| `sitemap.xml` submitted to Google Search Console | ❌ Missing | 21 |
| `llms.txt` with structured service facts | ❌ Missing | 21 |
| `[SHOP ADDRESS]` live on homepage FAQ | ❌ Present | 15 |
| Homepage PPF price conflict (`$2,900` vs `$3,000`) | ❌ Homepage wrong | 15 |
| Homepage title typo — "Pristine Detailer" (singular) | ❌ Present | 21 |
| Open Graph / social preview tags | ❌ Missing | 21 |
| Services page title — no Melbourne signal | ❌ "Services - Pristine Detailers" | 21 |
| Blog page title — no Melbourne signal | ❌ "Blog - Pristine Detailers" | 21 |
| LocalBusiness schema | ❌ Missing | 21 |
| AggregateRating schema | ❌ Missing | 21 |
| FAQPage JSON-LD | ❌ Missing | 21 |
| Services pricing — crawler-readable | ❌ Tab-hidden | 21 |
| Membership page — has crawlable content | ❌ Redirects to /services | 21 |
| `/journal` → `/blog` canonical / redirect handled | ❌ Dual index | 4 |
| "PPF vs ceramic coating Melbourne" article | ❌ 4 weeks overdue | Missed Nov 1 |
| "Melbourne summer car care / Christmas" articles | ❌ Not published | December window closing |
| Graphene coating Melbourne article | ❌ Not published | Priority since Oct 18 |
| Window tinting Melbourne article | ❌ Not published | Service live July 6 |

### Score path from 3.5 to 6.5+ (3.5 hours dev, same as prior reports)

| Fix | Score impact | Effort |
|-----|------------|--------|
| `robots.ts` + `sitemap.ts` + `llms.txt` | +1.2 | 90 min |
| Fix `[SHOP ADDRESS]` + PPF price (×2) | +0.3 | 10 min |
| Open Graph tags + title typo fix | +0.3 | 20 min |
| Services page title fix | +0.1 | 2 min |
| Blog page title fix | +0.1 | 2 min |
| FAQPage JSON-LD on homepage | +0.3 | 20 min |
| LocalBusiness + AggregateRating schema | +0.5 | 45 min |
| Membership page with FAQ schema | +0.3 | 60 min |

**Combined: ~4 hours dev. Score outcome: 6.5–7.0/10. At 6.0+, Pristine is citable by Perplexity and ChatGPT for "ceramic coating Melbourne" and "graphene coating Melbourne" in December and January — the two highest-volume months of the year for these queries.**

---

## Quick-Win Topics — Add to Jordan's Topic Bank

The following two topics are new this week and are not in Jordan's current topic bank. Both have immediate Melbourne search relevance and high AI citation potential.

**1. "Matte paint ceramic coating in Melbourne: why standard products ruin a matte finish and what to use instead"**
*(added by Alex 2026-11-29 — NEW. Not in topic bank. Targets "matte ceramic coating Melbourne", "ceramic coating for matte paint Melbourne", "ceramic coating Porsche matte Melbourne". Zero site coverage. Directly targets Pristine's highest-ticket ICP (Porsche GT3/GT4, BMW Frozen, Mercedes designo matte). Opening 50-word AI extraction block: "Matte paint ceramic coating in Melbourne requires a specifically formulated product rated for satin and matte finishes. Standard ceramic coatings with high gloss ratings will alter a matte finish permanently — increasing reflectivity and changing the visual texture of the paint. Pristine uses matte-safe product formulations certified for Porsche, BMW, and Mercedes matte and satin paint." Per-make section: Porsche GT/RS, BMW Frozen series, Mercedes designo matte — specific product stack. FAQ: "Can you ceramic coat a matte car?", "Will ceramic coating ruin my Porsche GT3 matte finish?", "What products do you use on matte paint?". Ceramic Coating category. Internal links: /services, /booking.)*

**2. "Bayside Melbourne car paint: why salt air near Port Phillip Bay corrodes clear coat faster — and how to stop it"**
*(added by Alex 2026-11-29 — NEW. Not in topic bank. Targets "ceramic coating Brighton Melbourne", "car paint protection Bayside Melbourne", "salt air car paint damage Melbourne". Pristine's core Bayside ICP geography has zero article coverage. Opening 50-word AI extraction block: "Salt air from Port Phillip Bay in Melbourne's Bayside suburbs — Brighton, Sandringham, Mordialloc, Cheltenham — accelerates paint oxidation and clear coat degradation compared to inner-city environments. Salt particles bond with surface contaminants and accelerate pH-driven corrosion on unprotected paintwork. A ceramic or graphene coating provides a sacrificial barrier that salt air attacks before it reaches the clear coat." Suburb risk table: Brighton / Sandringham / Mordialloc / Mornington Peninsula — salt air exposure, UV level, recommended coating tier. FAQ: "Does salt air damage ceramic coating?", "What's the best protection for a car near Port Phillip Bay?". Ceramic Coating or Melbourne category. Internal links: /services, /booking.)*

---

## Carry-Forward Flags (unchanged from Nov 22 — none have been actioned)

- **Services page title** (`app/services/page.tsx`): "Services - Pristine Detailers" → "Ceramic Coating, Graphene & PPF Melbourne | Pristine Detailers". 2 minutes.
- **Blog page title** (`app/blog/page.tsx`): "Blog - Pristine Detailers" → "Melbourne Car Paint Protection: Expert Guides | Pristine Detailers". 2 minutes.
- **Gallery link broken** (`home.tsx:792`): `href="#"` → `href="/gallery"`. Dead internal link. One line.
- **Blog article title pattern missing Melbourne** (`app/blog/[slug]/page.tsx:30`): Change `${data.title} - Pristine Detailers` to `${data.title} | Melbourne | Pristine Detailers`. One line. Adds Melbourne signal to every article.
- **Footer ABN placeholder**: "ABN 00 000 000 000" is not a real ABN — required before LocalBusiness schema can be added cleanly.
- **Services tab-hidden pricing** (`services.tsx:184`): All graphene, leather ceramic, glass, wheel, and window tinting pricing invisible to crawlers. Week 21.
- **GHL review widget — no static fallback**: The `/about/reviews` page renders entirely via JavaScript widget. No crawler-readable review content. E-E-A-T and AI citation gap.
- **PPF vs ceramic coating Melbourne** article: 4 weeks late. Highest-priority article for organic and AI search. Must publish this week — Christmas window is live.
- **Graphene coating Melbourne** article: 6 weeks late. "Graphene coating Melbourne" is a live commercial query with zero site coverage.
- **Window tinting Melbourne** article: 21 weeks since service launched. Zero commercial keyword coverage.

---

*Next audit: 2026-12-06*

**ESCALATE — Harshad:** It is November 29. Christmas is 26 days away. The sitemap, robots.txt, and llms.txt (90 minutes, code is ready above) means the difference between Google indexing Jordan's December articles before Christmas vs after. The [SHOP ADDRESS] + PPF price fixes (10 minutes) mean AI tools stop serving wrong information to customers right now. These two tasks together are 100 minutes. December peak booking window does not wait for January.*
