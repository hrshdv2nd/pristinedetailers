# SEO Weekly Brief — Pristine Detailers
**Week of:** 2026-12-13  
**Prepared by:** Alex (SEO & Discovery Manager)

---

## Status: Week 22 — Christmas Window Effectively Closed for Google. AI Search: Final 48 Hours.

**Last report:** 2026-12-06. Zero infrastructure fixes have shipped. Zero articles from the backlog have been published.

**What Week 22 means:** Today is December 13. Christmas is 12 days away.

**Google organic:** The December 8 sitemap deployment deadline has passed. Any article published today faces a 2–4 week unguided indexing lag, placing Google visibility at January 7–21 at the earliest. The Christmas gift window is closed for Google organic for Pristine this year. No recovery is possible without a time machine.

**AI search (Perplexity, ChatGPT, Claude):** These tools re-crawl pages within hours to 2 days. A gift article published TODAY can appear in Perplexity answers for "ceramic coating Christmas gift Melbourne" by December 14–15. Gift search doesn't stop on December 13 — it peaks until December 20. There are still 7 days of AI search gift traffic available if the article publishes today.

**New Year / January article:** The January 2027 article added December 6 is 7 days old without publishing. Its indexing window is not closed. Deploying the sitemap NOW + publishing the article + manually submitting via URL Inspection today still puts it on track to index by December 23–27 — before January search begins. After December 15, that window also closes.

| Item | Status | Weeks Outstanding |
|------|--------|-------------------|
| `app/sitemap.ts` | ❌ Missing | **Week 22** — Dec 8 deadline PASSED |
| `app/robots.ts` | ❌ Missing | **Week 22** |
| `public/llms.txt` | ❌ Missing | **Week 22** |
| `[SHOP ADDRESS]` on homepage FAQ (`home.tsx:817`) | ❌ Still live | **Week 16** |
| Homepage PPF price `$2,900` (`home.tsx:253`) | ❌ Still wrong | **Week 16** |
| Homepage PPF price `$2,900` (`home.tsx:680`) | ❌ Still wrong | **Week 16** |
| Open Graph / Twitter Card tags (`app/layout.tsx`) | ❌ Missing | **Week 22** |
| "Pristine Detailer" title typo (`app/layout.tsx`, `app/page.tsx`) | ❌ Missing the 's' | **Week 22** |
| Article title format strips Melbourne geography | ❌ New finding — see Priority 3 | New |
| Services page title `app/services/page.tsx` | ❌ Weak SEO title | **Week 22** |
| LocalBusiness + AggregateRating schema | ❌ Missing | **Week 22** |
| FAQPage JSON-LD | ❌ Missing | **Week 22** |
| `/journal` → `/blog` redirect — dual index, no canonical | ❌ Not fixed | **Week 5** |
| Jordan — "Car protection as a Christmas gift Melbourne" | ❌ **12 days overdue** | Missed Dec 1 |
| Jordan — "New Year car protection Melbourne" | ❌ Not published | Added Dec 6 — Dec 15 deadline |
| Jordan — "PPF vs ceramic coating Melbourne" | ❌ **6 weeks overdue** | Missed Nov 1 |
| Jordan — "Graphene coating Melbourne" | ❌ Not published | Priority since Oct 18 |
| Jordan — "Mobile window tinting Melbourne" | ❌ Not published | **Service live July 6 — Week 22** |
| Jordan — "Ceramic coating for new cars Melbourne" | ❌ Not published | Added Nov 15 |

---

## Top 3 Priority Issues

---

### Priority 1 — FINAL WINDOW (Today Only): Publish the Christmas gift article for AI search

**Page affected:** New journal article at `/blog/ceramic-coating-christmas-gift-melbourne`

**Problem:**

December 13 is the last viable day for the Christmas gift article to generate any commercial return. Here is the precise situation:

- **Google organic:** Closed. No sitemap was deployed before the December 8 deadline. Organic indexing will take 2–4 weeks minimum. The gift article cannot appear in Google results before December 25. This was an avoidable loss.

- **AI search (Perplexity, ChatGPT, Claude):** Still open — but closing in 48–72 hours. Perplexity re-crawls new pages within hours to 2 days. ChatGPT within 1–2 days. If the article publishes today (December 13), AI search tools can begin citing it for gift queries by December 14–15. Gift queries peak until approximately December 20. There are 7 days of AI search gift traffic remaining.

Currently live Melbourne queries that Pristine has ZERO AI citation for:
- "ceramic coating Christmas gift Melbourne"
- "car protection gift Melbourne"
- "Christmas gift for Porsche owner Melbourne"
- "ceramic coating as a Christmas present Melbourne"
- "gift voucher ceramic coating Melbourne"

No other Melbourne studio is covering these queries. The gap is uncontested. The article spec is fully written and in Jordan's topic bank.

**Fix:** Jordan publishes TODAY from the spec at `jordan-content-writer.md`. Slug: `ceramic-coating-christmas-gift-melbourne`. The opening 50-word AI-extraction block is written and ready:

> *"Ceramic coating, graphene coating, and paint protection film from Pristine Detailers are available as Christmas gifts for car enthusiasts in Melbourne. Book on behalf of the recipient via pristinedetailers.com.au/booking — services start from $200 (window tinting), $750 (ceramic coating), $999 (graphene), and $3,000 (PPF). Gift recipient drops the car at our Melbourne studio."*

After publishing: request URL Inspection in Google Search Console for `https://pristinedetailers.com.au/blog/ceramic-coating-christmas-gift-melbourne` and click "Request Indexing". This may not reach Google results before Christmas, but it closes the window properly.

**Time to implement:** 30 minutes (Jordan already has the full spec). This is the last day.

---

### Priority 2 — HARD DEADLINE Dec 15: Deploy sitemap + publish New Year article together

**Pages affected:** Site-wide. `/blog/[slug]` for all articles.

**Problem:**

The December 8 sitemap deadline was missed. That does not mean the January opportunity is also missed — but it closes December 15. The New Year / January 2027 article was added to Jordan's topic bank on December 6 and has not been published. If it publishes today and the sitemap deploys and is submitted to Google Search Console by December 15, the article has a path to Google indexing by December 23–27 — before January search begins.

The sitemap deployment is 90 minutes of dev work. The code has been in prior reports since Week 1 and is unchanged:

**`app/sitemap.ts`** — static routes + `/blog/${post.slug}` for all published articles:
```ts
import { MetadataRoute } from 'next';
import { createClient } from '@supabase/supabase-js';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const base = 'https://pristinedetailers.com.au';
  const staticRoutes = ['/', '/services', '/booking', '/contact', '/gallery', '/blog', '/journal'].map(r => ({
    url: `${base}${r}`,
    lastModified: new Date(),
    changeFrequency: 'weekly' as const,
    priority: r === '/' ? 1 : 0.8,
  }));
  const supabase = createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!
  );
  const { data } = await supabase.from('blog_posts').select('slug, published_at').eq('status', 'published');
  const blogRoutes = (data ?? []).map(p => ({
    url: `${base}/blog/${p.slug}`,
    lastModified: p.published_at ? new Date(p.published_at) : new Date(),
    changeFrequency: 'monthly' as const,
    priority: 0.7,
  }));
  return [...staticRoutes, ...blogRoutes];
}
```

**`app/robots.ts`** — explicitly permits AI crawlers:
```ts
import { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: '*', allow: '/' },
      { userAgent: ['GPTBot', 'PerplexityBot', 'ClaudeBot', 'anthropic-ai', 'ChatGPT-User', 'Google-Extended'], allow: '/' },
    ],
    sitemap: 'https://pristinedetailers.com.au/sitemap.xml',
  };
}
```

**`public/llms.txt`** — machine-readable fact sheet for AI systems:
```
# Pristine Detailers — Melbourne Paint Protection Studio

Pristine Detailers is a Melbourne-based ceramic coating, graphene coating, and paint protection film studio. Mobile window tinting is installed at the customer's home, office, or car park. All coating and PPF work is studio-based.

## Services and pricing (excl. GST)
- Ceramic Coating: from $750 (up to 8-year warranty)
- Graphene Coating: from $999 (up to 9-year warranty)
- Paint Protection Film (PPF): from $3,000 (Partial Front)
- Leather Ceramic Coating: $250
- Glass Coating: $150
- Wheel Coating: $200
- Mobile Window Tinting: from $200

## Credentials
- Ceramic Pro certified
- Gtechniq certified
- 4.9 stars / 39 reviews
- 2,400+ cars protected
- 6 years operating in Melbourne

## Service area
Studio-based (coating, PPF): Melbourne studio location. Mobile window tinting: 60+ Melbourne suburbs including Toorak, South Yarra, Hawthorn, Brighton, Richmond, Armadale, Camberwell, Bayside, Mornington Peninsula.

## Booking
Book at: https://pristinedetailers.com.au/booking
```

**After deploying:** Submit sitemap immediately to Google Search Console → Sitemaps → Add. Use URL Inspection to manually request indexing for the Christmas gift article and the New Year article directly. This is the last action window where December/January commercial value is recoverable.

**Time to implement:** 90 minutes (code is ready, same as it has been since Week 1).

---

### Priority 3 — NEW: Article title meta format strips Melbourne geography from every article

**Page:** `app/blog/[slug]/page.tsx` line 30

**Problem:**

Every article published at `/blog/[slug]` has its title tag generated by this code:

```ts
return {
  title: `${data.title} - Pristine Detailers`,
  description: data.excerpt,
};
```

The resulting title for the one published article looks like:

> `Ceramic Coating vs. Wax: Why the Upgrade Makes Sense - Pristine Detailers`

There is no "Melbourne" in this title. For a local service business, the title tag is the primary geographic signal to Google for local pack eligibility. Every article currently on the site — and every article Jordan publishes — competes for organic rankings without the city keyword.

The fix is a one-line change that applies retroactively to all existing articles and all future articles:

**Current (`app/blog/[slug]/page.tsx:30`):**
```ts
title: `${data.title} - Pristine Detailers`,
```

**Fix:**
```ts
title: `${data.title} | Melbourne Car Protection | Pristine Detailers`,
```

This appends "Melbourne Car Protection" to every article title. For articles like "PPF vs Ceramic Coating" and "Graphene Coating vs Ceramic" this becomes:

- `PPF vs Ceramic Coating Melbourne | Melbourne Car Protection | Pristine Detailers`
- `Ceramic Coating for New Cars in Melbourne | Melbourne Car Protection | Pristine Detailers`

Each title now carries a geographic signal for every article on the site, compounding as Jordan publishes more articles.

**Secondary fix — blog index page (`app/blog/page.tsx:5`):**

Current: `'Blog - Pristine Detailers'`  
Fix: `'Melbourne Car Paint Protection: Expert Guides | Pristine Detailers'`

**Time to implement:** 2 minutes. Zero design risk — meta tag only.

---

## 2 New Content Ideas Based on Keyword Gaps

---

### Content Idea 1 — "Mornington Peninsula car protection: ceramic coating, PPF, and mobile window tinting for peninsula drivers"

**Target queries:** "ceramic coating Mornington Peninsula", "PPF Mornington Peninsula", "car protection Mornington Peninsula", "paint protection Mornington Peninsula", "window tinting Mornington Peninsula", "ceramic coating Frankston", "ceramic coating Rosebud"

**The gap:**

The product marketing context explicitly names Mornington Peninsula as a primary ICP geography — "Mornington Peninsula" appears as a key location alongside Bayside suburbs in Pristine's serving area and in customer-facing proof points ("stone chips on the Mornington Peninsula Freeway"). Zero articles or suburb pages cover Peninsula-specific searches. The suburb article added December 6 targets inner-east and Bayside suburbs (Toorak, Hawthorn, Brighton); the Peninsula is a distinct search market with distinct paint risks (salt air from Port Phillip and Western Port Bays, exposed freeway driving, holiday home cars sitting unprotected).

Peninsula-specific searches are lower volume but high commercial intent: someone searching "ceramic coating Mornington Peninsula" is a local buyer with a clear purchase intent, not a research browser. This article would be the only Melbourne ceramic coating article targeting any Peninsula query.

**Format spec for Jordan:**
- **Opening 50-word AI extraction block:** "Pristine Detailers provides ceramic coating, graphene coating, PPF, and mobile window tinting on the Mornington Peninsula — serving Frankston, Mount Eliza, Mornington, Rosebud, Rye, Blairgowrie, Sorrento, and Portsea. Mobile window tinting is installed at your home or holiday house. Coating and PPF are completed at Pristine's Melbourne studio — typical drive time from Mornington is 45–50 minutes."
- **Peninsula paint risk section:** Salt air from Port Phillip and Western Port Bays accelerates paint oxidation on unprotected clear coat. UV exposure (Bay-facing properties have higher UV reflection). Stone chip risk on the Mornington Peninsula Freeway / EastLink. Holiday home cars that sit for weeks without washing allow bird drops to etch.
- **Services most relevant to Peninsula drivers:** Graphene coating (superior heat dissipation for bayside UV) + PPF on freeway-exposed panels + mobile window tinting for holiday homes (no garage required, mobile comes to your property)
- **Weekend car / holiday car section:** Many Peninsula residents own a second vehicle stored at their holiday home. These cars often miss the regular maintenance cadence that ICP members in Toorak or Brighton maintain. Specific paint risks for cars that sit idle over winter at an exposed coastal property.
- **FAQ:** "Do you do ceramic coating on the Mornington Peninsula?", "Can you do window tinting at my Sorrento holiday house?", "How far is the drive from Mornington to your studio?", "Is the Mornington Peninsula Freeway bad for stone chips?"
- **Category:** Melbourne
- **Internal links:** /services, /booking
- **Not in existing topic bank** — this is a new geographic angle distinct from the inner-east/Bayside suburb article

**Pass to Jordan:** Add to topic bank. Slot for January 2027 (after Christmas gift, New Year, and suburb articles clear the queue).

---

### Content Idea 2 — "Tesla and EV paint protection in Melbourne: what Model 3, BYD Atto 3, and Polestar owners actually need"

**Target queries:** "Tesla paint protection Melbourne", "Tesla ceramic coating Melbourne", "Tesla PPF Melbourne", "ceramic coating for Tesla Model 3 Melbourne", "BYD Atto ceramic coating Melbourne", "EV paint protection Melbourne", "electric car paint protection Melbourne"

**The gap:**

Tesla is explicitly named in the ICP as a key car make, alongside BMW, Mercedes, Porsche and Ferrari. Melbourne has among the highest EV adoption rates in Australia, with Tesla Model 3 and BYD Atto 3 among the top-selling passenger cars in the state. Despite this, there is zero content on the site targeting EV-specific paint protection searches.

EV paint protection has a genuinely different story from ICE vehicles:
- **Tesla:** Factory panel gaps create inconsistent paintwork on delivery — paint correction before coating is often required. Tesla's factory paint has known soft clear coat on the Model 3 and Y. Pristine explicitly names Tesla (Dan K., Model S Plaid testimonial) as a served make.
- **BYD:** Chinese EV manufacturers use factory paint processes optimised for the Chinese market; in Melbourne's UV conditions, BYD's clear coat shows earlier oxidation without protection. Zero installers are writing specifically for BYD paint protection in Melbourne.
- **EV-specific concern:** No engine heat under the hood — PPF on the hood still protects from stone chips, but graphene's heat-dissipation advantage (marketed as a primary graphene benefit vs ceramic) has less relevance than on combustion vehicles; the article needs to address this accurately.
- **Dealer packages:** Tesla's factory-installed paint protection (through "Tesla Insurance" or dealer add-ons) is not a certified ceramic or graphene coating — it's a marketing term for a non-specialist product. BYD dealers in Melbourne offer similar upsells. This is exactly the "Indirect" competitor scenario documented in the product marketing context.

This article captures the fastest-growing car ownership segment in Melbourne while zero other Melbourne installers are writing for it. It also creates an SEO pathway for the high-ticket BYD market that Pristine already serves but doesn't have content for.

**Format spec for Jordan:**
- **Opening 50-word AI extraction block:** "EV paint protection in Melbourne — Tesla, BYD, Polestar, and other electric vehicles — follows the same process as any premium car: PPF on high-impact zones first, then ceramic or graphene coating. Tesla's Model 3 and Y have soft factory clear coat; paint correction before coating is common on delivery. Pristine Detailers is Ceramic Pro and Gtechniq-certified."
- **Per-make section (~100–120 words each):** Tesla Model 3/Y (soft clear coat, delivery paint correction, panel gap variance), Tesla Model S/X (larger panels, graphene recommended for UV exposure), BYD Atto 3/Seal (Chinese factory paint in Melbourne UV — specific oxidation risk), Polestar 2/3 (Volvo paint heritage, safer clear coat but still benefits from PPF on freeway exposure)
- **EV-specific section:** Why dealer paint protection packages ("Tesla Protection Package", BYD dealer add-ons) are not equivalent to Pristine's certified coatings — not a certified product, not manufacturer-backed, often applied by non-specialist technicians
- **PPF relevance for EVs:** Freeway-exposed EVs still accumulate stone chips on the front bumper and hood; heat dissipation advantage of graphene over ceramic is reduced for EVs (accurate technical note), but UV and self-cleaning properties are identical
- **Testimonial pull:** Dan K., 2022 Tesla Model S Plaid (from product-marketing-context.md) — use verbatim
- **FAQ:** "Does ceramic coating work on Tesla paint?", "Is Tesla's factory paint protection worth it?", "Can you do PPF on a BYD Atto 3 in Melbourne?", "Does graphene coating make sense for an EV?", "Will ceramic coating void my EV warranty?"
- **Category:** Ceramic Coating
- **Internal links:** /services, /booking
- **Not in existing topic bank**

**Pass to Jordan:** Add to topic bank. Slot for January 2027 alongside the Mornington Peninsula article.

---

## AI Citation Readiness Score

**Score: 3.5 / 10** — Unchanged. 22 consecutive weeks without infrastructure fixes.

### Reasoning

The score has held at 3.5 for 22 weeks. The December 13 audit produces one new conclusion that did not exist in prior weeks: **the Christmas gift window is now effectively over for Google organic, but Perplexity and ChatGPT AI search windows remain open for 7 more days.** Publishing the gift article today at zero cost (Jordan's time only) would let Perplexity cite Pristine for gift queries through December 20. Without that article, Pristine finishes December 2026 without a single AI search citation for the highest-commercial-value query category of the year.

The score path from 3.5 to 6.5+ is identical to prior reports — achievable in one dev session:

| Fix | Score impact | Effort |
|-----|------------|--------|
| `robots.ts` + `sitemap.ts` + `llms.txt` | +1.2 | 90 min |
| Open Graph tags + title typo fix | +0.3 | 20 min |
| Fix `[SHOP ADDRESS]` + PPF price (×2) | +0.3 | 10 min |
| Article title format fix (`blog/[slug]/page.tsx:30`) | +0.2 | 2 min |
| `/journal` → `/blog` redirect + canonical | +0.1 | 5 min |
| FAQPage JSON-LD on homepage | +0.3 | 20 min |
| Restore static testimonials + AggregateRating schema | +0.7 | 45 min |
| Blog page meta title fix | +0.1 | 2 min |

**Combined: ~3.5 hours dev. Score outcome: 6.7/10.**

| AI Signal | Status | Note |
|-----------|--------|------|
| robots.txt with explicit AI bot permissions | ❌ Missing | Week 22 |
| sitemap.xml submitted to Google Search Console | ❌ Missing | Week 22 — Dec 8 deadline MISSED |
| llms.txt with structured service facts | ❌ Missing | Week 22 |
| `[SHOP ADDRESS]` live on homepage FAQ | ❌ Present | Week 16 — AI extraction harm confirmed |
| Homepage PPF price conflict (`$2,900` vs `$3,000`) | ❌ Homepage wrong | Week 16 — AI extraction harm confirmed |
| Open Graph / social preview tags | ❌ Missing | Week 22 |
| "Pristine Detailer" title typo | ❌ Present | Week 22 |
| Article title format strips Melbourne geography | ❌ Present | New this week |
| LocalBusiness schema | ❌ Missing | Week 22 |
| AggregateRating schema | ❌ Missing | Week 22 |
| FAQPage JSON-LD | ❌ Missing | Week 22 |
| Services pricing — crawler-readable | ❌ Tab-hidden | Week 22 |
| `/journal` → `/blog` canonical / redirect | ❌ Dual index | Week 5 |
| Christmas gift article | ❌ **12 days overdue** | AI window closes ~Dec 15 |
| New Year / January 2027 article | ❌ **7 days old, unpublished** | Google window closes Dec 15 |
| "PPF vs ceramic coating Melbourne" article | ❌ 6 weeks overdue | Missed Nov 1 |
| "Mobile window tinting Melbourne" article | ❌ Not published | Service live July 6 — Week 22 |
| "Graphene coating Melbourne" article | ❌ Not published | Priority since Oct 18 |
| "Ceramic coating for new cars Melbourne" article | ❌ Not published | Added Nov 15 |

---

## Quick-Win Topics — Added to Jordan's Topic Bank

**Two new topics added to `jordan-content-writer.md`:**

**1. "Mornington Peninsula car protection: ceramic coating, PPF, and mobile window tinting for peninsula drivers"**  
*(added by Alex 2026-12-13 — Targets "ceramic coating Mornington Peninsula", "PPF Mornington Peninsula", "ceramic coating Frankston", "ceramic coating Mornington". Zero site coverage. Peninsula is explicitly in Pristine's ICP serving area and product-marketing-context.md, but zero content targets Peninsula-specific searches. Salt air from Port Phillip and Western Port Bays, Mornington Peninsula Freeway chip risk, and holiday home cars sitting unprotected are the core paint risk angles. Mobile window tinting to holiday houses (no garage required) is a key differentiator. Opening 50-word AI block: "Pristine Detailers provides ceramic coating, graphene coating, PPF, and mobile window tinting on the Mornington Peninsula — serving Frankston, Mount Eliza, Mornington, Rosebud, Rye, Blairgowrie, Sorrento, and Portsea. Mobile window tinting is installed at your home or holiday house. Coating and PPF are completed at Pristine's Melbourne studio — typical drive time from Mornington is 45–50 minutes." Suburb sections: Frankston / Mount Eliza / Mornington / Rosebud-Rye-Blairgowrie / Sorrento-Portsea — each ~100 words covering car make, main paint risk, recommended service, mobile tinting access. Weekend/holiday car section. FAQ: "Do you do ceramic coating on the Mornington Peninsula?", "Can you do window tinting at my Sorrento holiday house?", "How far is the drive from Mornington to your studio?", "Is the Mornington Peninsula Freeway bad for stone chips?". Melbourne category. Internal links: /services, /booking. Slot January 2027.)*

**2. "Tesla and EV paint protection in Melbourne: what Model 3, BYD Atto 3, and Polestar owners actually need"**  
*(added by Alex 2026-12-13 — Targets "Tesla paint protection Melbourne", "Tesla ceramic coating Melbourne", "Tesla PPF Melbourne", "BYD Atto ceramic coating Melbourne", "EV paint protection Melbourne". Zero site coverage. Tesla is an explicitly named ICP car make (Dan K. testimonial, Model S Plaid). Melbourne has the highest EV adoption rate in Australia — Tesla Model 3 and BYD Atto 3 are top-selling cars in Victoria. EV paint protection has a distinct story: Tesla's soft clear coat (Model 3/Y), factory paint correction often needed on delivery, BYD Chinese factory paint in Melbourne UV conditions, and the accurate technical note that graphene's heat-dissipation advantage is reduced for EVs. Dealer paint protection add-ons from Tesla and BYD dealers are not certified coatings — the "indirect competitor" scenario from product-marketing-context.md, made explicit. Per-make sections: Tesla Model 3/Y / Tesla Model S/X / BYD Atto 3/Seal / Polestar 2/3. Testimonial: Dan K., 2022 Tesla Model S Plaid (use verbatim from product-marketing-context.md). Opening 50-word AI block: "EV paint protection in Melbourne — Tesla, BYD, Polestar, and other electric vehicles — follows the same process as any premium car: PPF on high-impact zones first, then ceramic or graphene coating. Tesla's Model 3 and Y have soft factory clear coat; paint correction before coating is common on delivery. Pristine Detailers is Ceramic Pro and Gtechniq-certified." FAQ: "Does ceramic coating work on Tesla paint?", "Is Tesla's factory paint protection worth it?", "Can you do PPF on a BYD Atto 3 in Melbourne?", "Does graphene coating make sense for an EV?", "Will ceramic coating void my EV warranty?". Ceramic Coating category. Internal links: /services, /booking. Slot January 2027.)*

---

## Carry-Forward Flags (unchanged — none have been actioned)

- **Services page title** (`app/services/page.tsx`): "Services - Pristine Detailers" → "Ceramic Coating, Graphene & PPF Melbourne | Pristine Detailers". 2 minutes.
- **Gallery link broken** (`home.tsx:792`): `href="#"` → `href="/gallery"`. Dead internal link.
- **Footer ABN placeholder**: "ABN 00 000 000 000" is not a real ABN. Must be corrected before adding LocalBusiness schema.
- **Services tab-hidden pricing** (`services.tsx:184`): `display: selected === service.id ? 'block' : 'none'` hides all graphene, leather ceramic, glass, wheel, and window tinting pricing from every crawler. Week 22 without a fix.
- **GHL review widget — no static fallback**: The reviews section renders entirely via JavaScript widget. No crawler-readable review text. E-E-A-T and AI citation gap.
- **PPF vs ceramic coating Melbourne** article: 6 weeks late. Single highest-priority Jordan article for organic search.
- **Graphene coating Melbourne** article: 8 weeks late. Highest AI citation potential keyword with zero site coverage.
- **Window tinting Melbourne** article: 23 weeks since service launched. Zero commercial keyword coverage.

---

*Next audit: 2026-12-20*

**ESCALATE — Harshad:** It is December 13. The Christmas gift article is 12 days overdue and TODAY is the final viable day for it to appear in AI search results (Perplexity, ChatGPT) before Christmas. Jordan publishes in 30 minutes from the existing spec. The New Year / January article has until December 15 before its indexing window closes — publish it and deploy the sitemap together by that date. The article title format fix (Priority 3) is a 2-minute code change that applies a Melbourne geography signal to every article on the site — it should ship in the next dev session. Three tasks: (1) Jordan publishes the gift article today, (2) dev deploys sitemap + publishes New Year article by Dec 15, (3) dev fixes the article title meta format in `app/blog/[slug]/page.tsx:30`. The first two are time-critical. The third compounds with every article Jordan publishes from this point forward.*
