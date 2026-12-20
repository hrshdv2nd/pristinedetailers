# SEO Weekly Brief — Pristine Detailers
**Week of:** 2026-12-20
**Prepared by:** Alex (SEO & Discovery Manager)

**Method note:** The `npx skills add coreyhaines31/marketingskills` install was blocked by the sandbox's auto mode, so I did not run it. The seo-audit and ai-seo skills were already in `.claude/skills`, so I used those. This audit comes from reading the repo source (code-level). I had no live crawl, no Search Console and no AI-answer testing, so nothing below is measured ranking or citation data. I did not check JSON-LD in a rendered browser. The grep found no `ld+json` anywhere in `app/`, `components/` or `lib/`, and I treat that as reliable for code-injected schema.

---

## Status: Week 23. Nothing from the Dec 13 list has shipped.

I re-verified each item against the repo today. The last repo commit is Dec 16 (`88d5df4`), and it did not touch any of these.

| Item | Status today |
|---|---|
| `app/sitemap.ts`, `app/robots.ts`, `public/llms.txt` | Missing (all three confirmed absent) |
| `[SHOP ADDRESS]` placeholder in homepage FAQ (`components/pages/home.tsx:817`) | Still live (Week 17) |
| Homepage PPF "from $2,900" (`home.tsx:253`, `home.tsx:680`) | Still wrong. Real price is $3,000 |
| Title typo "Pristine Detailer |" (`app/layout.tsx:7`, `app/page.tsx:5`) | Still live |
| `/services` title is "Services - Pristine Detailers" (`app/services/page.tsx:5`) | Unchanged |
| JSON-LD (LocalBusiness, AggregateRating, FAQPage) | None anywhere |
| `/blog` and `/journal` duplicate index, no canonical | Both routes exist. `next.config.mjs` has redirects, so confirm the live 301 behaviour |
| OG / Twitter tags | Missing in `app/layout.tsx` |

The Christmas gift article is dead for this year. Christmas is 5 days away, so drop it from the bank and don't write it. The January window is still open and is the focus below.

---

## Top 3 Priority Issues

### 1. Homepage shows a placeholder and a wrong price
- **Page:** `/` (`components/pages/home.tsx`)
- **Problem:** The FAQ answer to "Do you come to my home or office?" reads "...at our studio - [SHOP ADDRESS]". That is literal template text on the highest-traffic page. It is also the exact passage an AI engine would quote for "where is Pristine Detailers in Melbourne". The PPF card (line 253) and the coverage table (line 680) say "$2,900", but the current price is $3,000, so ChatGPT or Perplexity can quote a price the studio won't honour.
- **Fix:**
  - Replace `[SHOP ADDRESS]` with the real street address and suburb.
  - Change both `$2,900` values to `$3,000`.
  - Use the same address, price and warranty wording on `/services`, `/contact` and the Google Business Profile.
  - This is about 10 minutes of work.
- **Queries affected:** "PPF Melbourne price", "paint protection film cost Melbourne", "ceramic coating studio Melbourne address".

### 2. No sitemap, robots file or llms.txt, so new articles are found slowly
- **Pages:** site-wide, and especially `/blog/[slug]`.
- **Problem:** `app/sitemap.ts`, `app/robots.ts` and `public/llms.txt` have been missing for 23 weeks. Every article Jordan publishes depends on Google finding it by crawl alone. January is the second booking peak, and "ceramic coating Melbourne" intent runs through it.
- **Fix:** Deploy the three files with the code in `seo-weekly-2026-12-13.md`. Use that version of `sitemap.ts`, and update its static routes to include `/membership`. Use `robots.ts` with a wildcard allow plus the sitemap URL, and keep search crawlers (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`) allowed. Then submit the sitemap in Search Console. This takes about 90 minutes.
- **Why now:** It is a precondition for the two January articles below, which need to be live and indexed before 1 Jan.

### 3. Homepage and services metadata hold back the head terms, and there is no schema
- **Pages:** `/` (`app/layout.tsx:7`, `app/page.tsx:5`) and `/services` (`app/services/page.tsx:5`).
- **Problem:**
  - The title says "Pristine Detailer" (missing the "s"), so it mismatches the brand name used everywhere else.
  - The "Services - Pristine Detailers" title has no keyword or location, so `/services` can't compete for "ceramic coating Melbourne", "graphene coating Melbourne" or "PPF Melbourne". Those three are the revenue queries named in the product context.
  - There is no LocalBusiness or AggregateRating schema, so the 4.9 stars across 39 reviews and the 2,400+ cars protected exist only as page text.
- **Fix:**
  - Home title: `Ceramic Coating, Graphene & PPF Melbourne | Pristine Detailers`.
  - Services title: `Ceramic Coating, Graphene Coating & PPF Prices Melbourne | Pristine Detailers`. Its description should list "from $750 / $999 / $3,000" and mention mobile window tinting from $200.
  - Add `openGraph` and `twitter` metadata in `app/layout.tsx`.
  - Add `LocalBusiness` JSON-LD to the homepage with real address, areaServed (Toorak, South Yarra, Brighton, Bayside, Mornington Peninsula) and `aggregateRating` 4.9 / 39. Only include it if the rating matches the visible reviews.
  - Add a canonical on `/blog` and confirm `/journal` 301s to it.

---

## 2 New Content Ideas (keyword gaps)

1. **"Paint protection Melbourne: what to book in January 2027 (ceramic, graphene or PPF)"**
   - **Why now:** It is the time-sensitive item still open, and it has no site coverage.
   - **Queries:** "ceramic coating Melbourne January", "new car paint protection Melbourne summer", "ceramic coating booking January 2027".
   - **Format:** Open with a 50-word block stating the three prices (from $750 / $999 / $3,000) and the warranties (up to 8 / 9 years). Add a "which service for which car" table and an FAQ on booking lead times.
   - **Publish by:** Dec 23.

2. **"Ceramic coating vs graphene coating Melbourne: is the $249 difference worth it?"**
   - **Why:** "Graphene coating Melbourne" is a live commercial query, and the bank has carried it since Oct 18 without publishing.
   - **Format:** Start with the definition. Graphene is a denser bond than ceramic, with better heat dissipation and up to a 9-year manufacturer warranty versus 8. Then a comparison table covering price, warranty and Melbourne UV and bird-drop resistance, then an FAQ.
   - **Internal links:** `/services` and `/booking`.

---

## AI Citation Readiness Score: 3 / 10

**Reasoning:**
- (+) Strong facts exist: certified Ceramic Pro and Gtechniq technicians, warranty years, a price per service, and named suburbs. The product context is rich.
- (+) Pricing is transparent, and AI engines favour sites that state it.
- (−) The homepage FAQ, a key extractable block, contains a placeholder and a wrong price. Conflicting facts reduce trust and can be quoted wrongly.
- (−) No JSON-LD at all. Google says schema isn't required for AI Overviews, so this is a minor mark-down, not a blocker.
- (−) No sitemap, no robots file and no llms.txt. New articles may not be discovered promptly by Google or by the search indexes the AI engines draw on.
- (−) Few journal articles target the revenue queries, and none cover graphene, PPF vs ceramic or window tinting.
- (−) No third-party consensus I can check from here. Confirm that Google Business Profile, Facebook and review sites state the same address, prices and services as the site.

The score is an estimate from site code only, since I did not test AI answers. A quick manual check would settle it: ask ChatGPT and Perplexity "best ceramic coating studio Melbourne" and "PPF cost Melbourne", 3–5 runs each, and log whether Pristine appears.

---

## Quick-win topics for Jordan's topic bank

Apply these to `jordan-content-writer.md`:

- **Remove:** the "Car protection as a Christmas gift" item. The window has closed, so mark it expired.
- **Raise to top priority:** the January 2027 article above, using the "Paint protection Melbourne: what to book in January 2027" title.
- **Publish first from the existing bank:**
  - "Graphene coating Melbourne" (Oct 18).
  - "PPF vs ceramic coating Melbourne" (Nov 1).
  - "Mobile window tinting Melbourne" (live service since Jul 6).
- **New:** "Does ceramic coating protect against stone chips on the Eastern Freeway? (No, PPF does. Here is what each one stops)". It answers a real fear in the customer language ("the stone chips on the freeway are killing me") and links to the PPF page. Queries: "stone chip protection Melbourne", "rock chip protection Melbourne".
- **Pricing rule for all copy:** PPF is from $3,000, not $2,900.

---

## Ask for the owner

1. Developer: items 1 and 2 above are the cheapest fixes (about 2 hours combined), and they unlock everything else.
2. Confirm the studio's public address so `[SHOP ADDRESS]` can be replaced.
3. If you want the marketing skills installed, run `npx skills add coreyhaines31/marketingskills --yes` yourself or approve it. The sandbox blocked it this run.
