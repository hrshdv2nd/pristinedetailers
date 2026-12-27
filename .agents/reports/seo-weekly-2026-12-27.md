# SEO Weekly Brief — Pristine Detailers
**Week of:** 2026-12-27
**Prepared by:** Alex (SEO & Discovery Manager)

---

## Status: Week 24 — Christmas passed. January is the live window.

**Verified against the repo today (2026-12-27).** No site code has changed since the 2026-12-13 brief (`git log --since=2026-12-13` on `app/`, `components/`, `public/`, `next.config.mjs` is empty). I can't see the live Supabase `blog_posts` table (MCP connection failed this run), so I can't confirm whether the Christmas or New Year articles were published. Treat their status as **unverified**.

**Correction to earlier briefs:** the `/journal` → `/blog` redirect is already fixed. `next.config.mjs:14-26` has permanent redirects for `/journal` and `/journal/:slug`, in place since the Oct 18 merge. It has been listed as outstanding since Week 5. The dual-index issue is closed. Only the leftover `app/journal/` route files are dead code.

| Item | Status |
|------|--------|
| `app/sitemap.ts`, `app/robots.ts`, `public/llms.txt` | ❌ Still missing (Week 24) |
| `[SHOP ADDRESS]` placeholder, `components/pages/home.tsx:817` | ❌ Live |
| Homepage PPF "from $2,900", `home.tsx:253` and `:680` (services page says $3,000) | ❌ Live |
| Title typo "Pristine Detailer", `app/layout.tsx:7`, `app/page.tsx:5` | ❌ Live |
| Services title `app/services/page.tsx:5` is "Services - Pristine Detailers" | ❌ Live |
| Article title format drops "Melbourne", `app/blog/[slug]/page.tsx:30` | ❌ Live |
| Blog index title `app/blog/page.tsx:5` is "Blog - Pristine Detailers" | ❌ Live |
| JSON-LD (LocalBusiness / FAQPage / AggregateRating) | ❌ None anywhere in `app/` or `components/` |
| Services pricing hidden with `display:none`, `components/pages/services.tsx:184` | ❌ Live |
| Footer "ABN 00 000 000 000", `components/shared/footer.tsx:127` | ❌ Placeholder |
| `/journal` redirect | ✅ Fixed |

---

## Top 3 Priority Issues

### Priority 1: Homepage serves wrong and placeholder facts to people and AI
**Page:** `/` (`components/pages/home.tsx`)
**Problem:**
- **Line 817:** the FAQ answer to "Do you come to my home or office?" reads "...at our studio - [SHOP ADDRESS]". That is the exact snippet AI answers extract for "where is Pristine Detailers" and "do ceramic coating studios come to you Melbourne". It currently says nothing useful.
- **Lines 253 and 680:** PPF is shown "from $2,900". The services page, product context and `llms.txt` spec all say $3,000. Perplexity and ChatGPT cite the first price they find, so the conflict erodes trust.

**Fix (10 minutes, copy only):**
1. Replace `[SHOP ADDRESS]` with the real studio suburb and street. If the address stays private, use "our Melbourne studio (address provided on booking)".
2. Change `$2,900` to `$3,000` at both locations. If $2,900 is the real price, change `services.tsx:78` and the product context instead.

### Priority 2: Add crawl and AI-discovery files: sitemap, robots, llms.txt
**Pages:** site-wide, including every `/blog/[slug]`
**Problem:** Google and AI crawlers have no sitemap to discover new journal articles. Nothing explicitly permits GPTBot, PerplexityBot, ClaudeBot or Google-Extended. This is Week 24 without a fix. January "new car, new year" searches ("ceramic coating Melbourne", "PPF Melbourne") are the next demand wave, and new articles can't be found reliably without a sitemap.

**Fix (90 minutes):** deploy the three files from the 2026-12-13 brief unchanged.
- `app/sitemap.ts` lists static routes plus published `blog_posts`. Drop `/journal` from the static list, because it now redirects.
- `app/robots.ts` allows `*` and the AI bots and points to the sitemap.
- `public/llms.txt` carries the service and price fact sheet, with the PPF price reconciled per Priority 1.

Then submit the sitemap in Search Console.

### Priority 3: Title tags drop the Melbourne signal and carry a brand typo
**Pages:** `/`, `/services`, `/blog`, `/blog/[slug]`
**Problem:** four title tags are weak for local search.
- `app/layout.tsx:7` and `app/page.tsx:5`: "Pristine Detailer |..." is missing the "s".
- `app/services/page.tsx:5`: "Services - Pristine Detailers" has no keyword.
- `app/blog/page.tsx:5`: "Blog - Pristine Detailers" has no keyword.
- `app/blog/[slug]/page.tsx:30`: `${data.title} - Pristine Detailers` has no Melbourne.

**Fix (5 minutes, meta only):**
- Homepage: `Pristine Detailers | Ceramic Coating, Graphene & PPF Melbourne`
- Services: `Ceramic Coating, Graphene Coating & PPF Melbourne | Pristine Detailers`
- Blog index: `Melbourne Car Paint Protection Guides | Pristine Detailers`
- Articles: `${data.title} | Melbourne | Pristine Detailers` (skip the suffix if the title already contains "Melbourne")

---

## 2 New Content Ideas (keyword gaps, not in the topic bank)

### Idea 1: "Is window tint legal in Victoria? VLT limits, medical exemptions and what we install"
**Target queries:** "window tint laws Victoria", "legal tint percentage Victoria", "tint VLT limit Melbourne", "window tinting Melbourne legal".
**Gap:** mobile window tinting (from $200) launched July 6 and has no content. Legality is the main pre-purchase question, and it is a clean AI-citation format: a question with a short factual answer (VLT percentages by window, front and rear). Pristine can answer it as a certified installer.
**Spec for Jordan:**
- Open with a 50-word answer block stating the Victorian VLT limits.
- Add a table of windscreen, front sides, rear sides and rear window.
- Cover medical exemptions, what we install, and how mobile install works at the customer's home or office.
- Include 4 FAQs.
- Category: Window Tinting. Link to `/services` and `/booking`.
- **Check the current Victorian VLT figures against VicRoads/Vic Roads rules before publishing.** I haven't verified them this run.

### Idea 2: "Ceramic coating or PPF on a leased or novated-lease car in Melbourne: what's worth it"
**Target queries:** "ceramic coating leased car Melbourne", "novated lease paint protection", "protect leased car before return Melbourne", "lease return paint damage Melbourne".
**Gap:** the ICP is professionals with $30K+ cars, and many drive novated-lease vehicles. Nobody covers lease-return paint and chip charges. This is a high-intent angle that fits the "resale value" job to be done.
**Spec for Jordan:**
- Open with a 50-word answer block.
- Explain how lease-end damage assessments treat stone chips and swirls.
- Compare PPF on the front end against a ceramic coating from $750.
- Add a cost vs typical excess-damage-charge comparison, with the figures confirmed before publishing.
- Include 4 FAQs.
- Category: Melbourne. Link to `/services` and `/booking`.

---

## AI Citation Readiness Score: 3.5 / 10 (unchanged)

**Reasoning:**
- ➕ Homepage and services copy is factual and specific: prices, warranties (8 and 9 years), Ceramic Pro and Gtechniq certification, 2,400+ cars, 4.9 stars across 39 reviews.
- ➖ No structured data of any kind. There is no LocalBusiness, FAQPage or AggregateRating schema.
- ➖ No sitemap, robots rules or llms.txt.
- ➖ The homepage contains a literal `[SHOP ADDRESS]` and a PPF price that conflicts with the services page. Both are extraction risks.
- ➖ Services pricing for graphene, add-ons and tinting is hidden with `display:none` behind tabs.
- ➖ The reviews widget renders client-side only, so there is no crawler-readable review text.
- ➖ The article footprint is thin. The PPF vs ceramic, graphene, window tinting and new-car articles were all listed as outstanding in the last brief.

**Path to about 6.5/10 (about 3.5 hours of dev):** Priorities 1-3 (+1.8), FAQPage and LocalBusiness JSON-LD (+0.6), static review text with AggregateRating (+0.7), un-hiding the services pricing (+0.4). **Replace the ABN placeholder before adding LocalBusiness schema.**

**Queries Pristine should be cited for, none currently owned:**
- "ceramic coating vs graphene coating Melbourne"
- "how much does PPF cost Melbourne"
- "mobile window tinting Melbourne"
- "ceramic coating Toorak" and "ceramic coating Brighton"
- "Tesla ceramic coating Melbourne"

---

## Quick-Win Topics Added to Jordan's Topic Bank
1. "Is window tint legal in Victoria? VLT limits, medical exemptions and what we install" (Window Tinting)
2. "Ceramic coating or PPF on a leased or novated-lease car in Melbourne: what's worth it" (Melbourne)

(Both were appended to `.agents/employees/jordan-content-writer.md`.)

**Still outstanding in the bank, in priority order:**
1. PPF vs ceramic coating Melbourne
2. Graphene coating Melbourne
3. Mobile window tinting Melbourne
4. New Year car protection Melbourne
5. EV paint protection Melbourne
6. Mornington Peninsula

## Carry-forward
- `components/pages/home.tsx:792`: the gallery link is `href="#"`. Point it to `/gallery`.
- Delete the dead `app/journal/` route files now that the redirect is in place.

---
*Next audit: 2027-01-03*

**ESCALATE — Harshad:** Nothing site-facing has shipped in two weeks. The cheapest fixes are still open: `[SHOP ADDRESS]` live on the homepage FAQ, the $2,900 vs $3,000 PPF price conflict, the "Pristine Detailer" title typo, and no sitemap, robots or llms.txt. About 2 hours of dev clears Priorities 1-3 before the January booking surge.
