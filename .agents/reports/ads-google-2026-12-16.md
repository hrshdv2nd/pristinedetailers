# Google Search Ads — Membership
**Date:** 2026-12-16 (Wednesday run — scheduled Monday write; task fired Wednesday)
**Week:** 51 → Rotation Week 3 (51 mod 8 = 3) → **Membership**
**Platform:** Google Search (Responsive Search Ads)
**Campaign objective:** Conversions — Membership sign-up (Essential $99/mo or Signature $149/mo)
**Landing page:** /membership (see critical blocker below)
**Target location:** Melbourne, VIC — Inner East + Bayside (Toorak, South Yarra, Brighton, Hawthorn, St Kilda, Richmond, Bayside, Mornington Peninsula)

---

## CRITICAL BLOCKER — Do Not Activate These Ads Until Landing Page Is Live

The `/membership` page currently redirects to `/services`. Yesterday's CRO audit (cro-membership-2026-12-15.md) confirms zero membership conversions from the public site in 8+ consecutive weeks. Sending paid traffic to a redirect is burning budget with no return path.

**Immediate options:**

1. **Preferred:** Fix `/membership` per Riley's Dec 15 audit — 1 day of dev work. Ship before activating these ads.
2. **Bridge (activate immediately):** Set landing page to `/dashboard/membership` — it's a live page with an account signup touchpoint. Non-members see "No Active Membership" but can reach a login/signup flow. Imperfect; better than a services redirect.

**Do not activate with `/services` as the destination.** The ad copy below is written for a membership landing page, not a services overview.

---

## Seasonal Context

Week 51 is the peak membership acquisition window of the year. Three signals converge this week:

1. **December car deliveries create post-install membership intent.** New car owners who took delivery in October–November have now completed their PPF or ceramic coating install. They've invested $750–$3,000 in the paint; they're motivated to protect that investment long-term. The membership product — scheduled maintenance care that keeps the coating performing — speaks directly to this buyer who is fresh off a one-off job and thinking about what comes next. Week 50's PPF ads (Dec 9) brought in the buyer who installed film this month. This week's ads should capture the same buyer one decision later: "now how do I maintain it?"

2. **End-of-year intent spike.** December is when Melbourne car owners mentally audit their vehicle's condition. Christmas road trips down the Peninsula, summer barbecue car parks, gifted car upgrades — the ICP is thinking about their car. Membership is the year-round answer to "I keep meaning to get this sorted but I never get around to it." That ICP anxiety (verbatim from the product marketing context) is at its highest in December, when another year has passed and the paint still isn't protected on a schedule.

3. **Post-holiday cross-sell window.** Anyone who booked a ceramic or PPF service in the last 60 days is a warm membership prospect. They've already trusted Pristine with their car. A retargeting layer targeting recent bookers with a membership offer will convert at a materially higher rate than cold audiences.

---

## Ad Set

### Headlines — 5 Total (30 chars max each)

| # | Headline | Chars | Angle |
|---|----------|-------|-------|
| 1 | Membership From $99/Month | 25 | Price anchor + plan signal |
| 2 | Annual Care Plan Melbourne | 26 | Keyword intent + Melbourne |
| 3 | Ceramic Care. Never Missed. | 27 | Solves inertia objection |
| 4 | Certified Coating Upkeep | 24 | Credentials signal |
| 5 | Book Your Care Plan Today | 25 | CTA |

**Character verification:**
- H1: M(1)e(2)m(3)b(4)e(5)r(6)s(7)h(8)i(9)p(10) (11)F(12)r(13)o(14)m(15) (16)$(17)9(18)9(19)/(20)M(21)o(22)n(23)t(24)h(25) = **25** ✓
- H2: A(1)n(2)n(3)u(4)a(5)l(6) (7)C(8)a(9)r(10)e(11) (12)P(13)l(14)a(15)n(16) (17)M(18)e(19)l(20)b(21)o(22)u(23)r(24)n(25)e(26) = **26** ✓
- H3: C(1)e(2)r(3)a(4)m(5)i(6)c(7) (8)C(9)a(10)r(11)e(12).(13) (14)N(15)e(16)v(17)e(18)r(19) (20)M(21)i(22)s(23)s(24)e(25)d(26).(27) = **27** ✓
- H4: C(1)e(2)r(3)t(4)i(5)f(6)i(7)e(8)d(9) (10)C(11)o(12)a(13)t(14)i(15)n(16)g(17) (18)U(19)p(20)k(21)e(22)e(23)p(24) = **24** ✓
- H5: B(1)o(2)o(3)k(4) (5)Y(6)o(7)u(8)r(9) (10)C(11)a(12)r(13)e(14) (15)P(16)l(17)a(18)n(19) (20)T(21)o(22)d(23)a(24)y(25) = **25** ✓

**Headline notes:**

**H1 — "Membership From $99/Month"** is the price anchor headline. $99/mo is the Essential plan entry price. For the Melbourne ICP who has just spent $750–$3,000 on a one-off coating service, $99/mo is an accessible ongoing cost relative to the asset being protected. Surfacing the price in the headline filters for buyers already comfortable with a recurring care commitment. It also separates the membership product clearly from the one-off services — a buyer searching "car protection plan melbourne" will immediately see this is a subscription product, not another $1,000 job. Pin to Position 1 in Ad Group 1 (membership intent searches) to anchor every impression on price clarity.

**H2 — "Annual Care Plan Melbourne"** is the keyword intent headline. A buyer who has done any research on coating maintenance will search with terms like "car care plan" or "annual ceramic service." "Melbourne" keeps the location signal without consuming headline space with a postcode. This headline also signals to the Google algorithm what search terms to match — it strengthens relevance for queries like [car protection plan melbourne], [annual car care melbourne], and [coating maintenance service melbourne]. Works best in combination with H1 (price) and H4 (credential) in a Responsive Search Ad mix.

**H3 — "Ceramic Care. Never Missed."** directly addresses the ICP's core anxiety: "I keep meaning to get it protected but I never get around to it." That verbatim from the product marketing context is not abstract — it describes the buyer who has had a ceramic coating for 18 months and hasn't had it maintained once. The phrasing "Never Missed" makes the membership's scheduling function concrete: the maintenance doesn't slip because the membership handles the cadence. This is a benefit-led headline, not a feature or a price — it belongs in every Responsive Search Ad combination. The two short sentences also read well in combination with longer descriptions.

**H4 — "Certified Coating Upkeep"** is the credentials headline. For a buyer comparing care plans from multiple Melbourne studios, "certified" does the same work as "Ceramic Pro Certified" did in the PPF set: it signals the technicians are trained and accredited, not casual workers running a subscription oil-change model. "Upkeep" is the technically accurate word for maintenance coating application — it's not a "detail," it's maintenance of a chemically bonded coating. Using accurate language signals expertise to the informed buyer. This headline pairs well with H1 — price confirmed (H1), credential validated (H4), buyer proceeds with confidence.

**H5 — "Book Your Care Plan Today"** is the CTA headline. RSA CTA headlines do three things: they signal where the click goes (booking), they create mild forward momentum ("today"), and they tell the algorithm what conversion intent looks like. "Care Plan" keeps the product category clear within the CTA. The word "today" is accurate — December is the natural window to start a care plan, with the summer maintenance season opening up. No manufactured scarcity. Aligns with the Pristine brand voice: direct, no fluff.

---

### Descriptions — 2 Total (90 chars max each)

| # | Description | Chars | Focus |
|---|-------------|-------|-------|
| 1 | Essential ($99/mo) and Signature ($149/mo) plans. Ceramic Pro certified. Melbourne studio. | 90 | Plan clarity + credential + location |
| 2 | Stone chips, UV compound over time. Scheduled care keeps your coating working for years. | 88 | Pain trigger + product solution |

**Character verification:**

D1: E(1)s(2)s(3)e(4)n(5)t(6)i(7)a(8)l(9) (10)((11)$(12)9(13)9(14)/(15)m(16)o(17))(18) (19)a(20)n(21)d(22) (23)S(24)i(25)g(26)n(27)a(28)t(29)u(30)r(31)e(32) (33)((34)$(35)1(36)4(37)9(38)/(39)m(40)o(41))(42) (43)p(44)l(45)a(46)n(47)s(48).(49) (50)C(51)e(52)r(53)a(54)m(55)i(56)c(57) (58)P(59)r(60)o(61) (62)c(63)e(64)r(65)t(66)i(67)f(68)i(69)e(70)d(71).(72) (73)M(74)e(75)l(76)b(77)o(78)u(79)r(80)n(81)e(82) (83)s(84)t(85)u(86)d(87)i(88)o(89).(90) = **90** ✓

D2: S(1)t(2)o(3)n(4)e(5) (6)c(7)h(8)i(9)p(10)s(11),(12) (13)U(14)V(15) (16)c(17)o(18)m(19)p(20)o(21)u(22)n(23)d(24) (25)o(26)v(27)e(28)r(29) (30)t(31)i(32)m(33)e(34).(35) (36)S(37)c(38)h(39)e(40)d(41)u(42)l(43)e(44)d(45) (46)c(47)a(48)r(49)e(50) (51)k(52)e(53)e(54)p(55)s(56) (57)y(58)o(59)u(60)r(61) (62)c(63)o(64)a(65)t(66)i(67)n(68)g(69) (70)w(71)o(72)r(73)k(74)i(75)n(76)g(77) (78)f(79)o(80)r(81) (82)y(83)e(84)a(85)r(86)s(87).(88) = **88** ✓

**Description notes:**

**D1** answers the first question a membership buyer has: how much is this, and is it real? Both plan names and prices in one line removes the friction of going to the site to find pricing. "Ceramic Pro certified" in D1 (not just H4) ensures the credential appears in every impression where D1 runs. "Melbourne studio" closes on the trust signal — this is not a mobile service or an aggregator; it is a purpose-built studio. D1 belongs pinned to Description Position 1 in Ad Group 1 (membership intent). It answers the most likely objection ("I don't know what it costs") before the click.

**D2** is the problem-awareness description. It opens with a concrete damage sequence — stone chips, UV — then states the product's function: scheduled care prevents compounding degradation. "Over time" is the key phrase — it validates the buyer who has been meaning to maintain their coating for months or years but hasn't. The coating is working right now; without scheduled upkeep, it degrades progressively rather than failing suddenly. "For years" matches the product's value proposition (warranties up to 9 years) without making a specific warranty claim in an ad unit. D2 pairs best with H3 ("Ceramic Care. Never Missed.") — both address the time-based neglect angle.

---

## Keywords — 5 Exact Match Targets

| # | Keyword | Intent | Priority |
|---|---------|--------|----------|
| 1 | [car protection membership melbourne] | High — membership-specific, in-market | Primary |
| 2 | [ceramic coating maintenance melbourne] | High — post-install maintenance intent | Primary |
| 3 | [annual car care plan melbourne] | High — subscription care intent, in-market | Primary |
| 4 | [coating service plan melbourne] | High — service plan intent, premium buyer signal | Secondary |
| 5 | [membership car protection toorak] | High — postcode-specific ICP qualifier | Secondary |

**Keyword notes:**

[car protection membership melbourne] is the primary intent term for a buyer who has already decided they want a subscription product. They are not searching for a one-off service; they are searching for a recurring plan. Volume will be lower than a category term like [ceramic coating melbourne], but conversion probability is higher — this is a buyer with a mental model of the product already formed. All five headlines are relevant to this search; H1 (price anchor) and H3 (inertia objection) are the strongest matches.

[ceramic coating maintenance melbourne] captures the post-install buyer. This is a buyer who already has a ceramic coating and is searching for who maintains it. "Maintenance" signals they know the coating needs care — they are not in the research phase. This term should be in Ad Group 2 (retargeting + warm audience) with a +30% bid modifier for buyers who have visited /ceramic-coating or /services in the last 60 days.

[annual car care plan melbourne] is the full-phrase intent term. A buyer typing "annual" has a specific time horizon in mind — they are thinking about a yearly service commitment, not a monthly subscription. The Essential plan ($99/mo = ~$1,188/yr) and Signature plan ($149/mo = ~$1,788/yr) are both positioned as annual value. This search is a natural match for D1 (plan pricing clarity) and H2 (annual care plan).

[coating service plan melbourne] is the service plan term. A buyer adding "plan" to any coating search is looking for a structured recurring service, not a one-off quote. This term also captures buyers who are researching care options as part of a broader protection stack decision (PPF + coating + care plan). H4 ("Certified Coating Upkeep") is the strongest headline for this search because it confirms the technical legitimacy of the upkeep service.

[membership car protection toorak] is the postcode-qualifier. Same logic as prior weeks: a buyer adding their suburb to the search is deeper in the funnel, closer to booking, and confirms the ICP postcode. Apply a +25% bid modifier to suburb-qualified terms. If data supports volume, add [car protection plan brighton] and [ceramic coating plan south yarra] as variants.

---

## Negative Keywords — 3 Flags

| # | Negative Keyword | Reason |
|---|------------------|--------|
| 1 | [car wash membership] | Different product category — car wash subscriptions ($20–$50/mo) attract a price-sensitive audience that is not the ICP for a ceramic coating care plan. This search will produce clicks that waste budget on buyers expecting unlimited washes, not scheduled coating maintenance |
| 2 | [DIY ceramic coating] | Anti-ICP: a buyer adding "DIY" is researching home application kits. This segment values low cost over professional installation and is incompatible with the Pristine studio model and the certified-technician trust signal |
| 3 | [free membership] | Anti-ICP: "free" searches attract budget-focused buyers incompatible with a $99–$149/mo commitment for a premium protection plan on a $50K+ vehicle |

---

## Ad Group Structure Recommendation

Run **two ad groups** within the Membership campaign:

**Ad Group 1 — Membership Intent (Cold/In-Market)**
- Keywords: [car protection membership melbourne], [annual car care plan melbourne], [coating service plan melbourne]
- Pin H1 ("Membership From $99/Month") to Position 1 — price clarity qualifies buyer before click
- Pin D1 (plan pricing + certification + studio) to Description Position 1
- Leave H2–H5 unpinned for machine learning optimisation
- Audience overlay: In-Market segment — "Auto Services" (Google auto segment); bid modifier +15%
- Bidding: Maximise Clicks until 15 conversions, then switch to Target CPA

**Ad Group 2 — Warm/Maintenance Intent (Recent Service Visitors)**
- Keywords: [ceramic coating maintenance melbourne], [membership car protection toorak]
- Pin H3 ("Ceramic Care. Never Missed.") to Position 1 — inertia objection for the buyer who has been meaning to book maintenance
- Pin D2 (compounding damage) to Description Position 1
- Audience overlay: Remarketing — Pristine website visitors to /ceramic-coating, /graphene-coating, /ppf, /services in the last 60 days (bid modifier +35%)
- Also layer: Customer Match — past Pristine bookers who have not signed up for a membership (bid modifier +40%)
- Bidding: Target CPA, with enhanced CPC as fallback if conversion data is thin

**Campaign-level audience layers (observation, not targeting-only):**
1. Remarketing — All Pristine website visitors, last 60 days
2. Customer Match — All past Pristine customers (observe; prioritise non-members)
3. Similar audiences — Based on past Pristine service bookers

Suburb bid modifier guidance: +25% on suburb-qualified terms (Toorak, South Yarra, Brighton, Hawthorn). Mornington Peninsula suburbs (Mornington, Frankston, Portsea) warrant +20% in December specifically — the summer road season opens member-maintenance intent in this ICP segment.

---

## Context Notes

- **Landing page blocker is the primary risk.** These ads are written for a live /membership page with plan cards and a checkout CTA. Without it, every click deposits on /services and exits. The CRO audit (Dec 15) confirms the backend (`startMembershipCheckout`) is complete — only the public-facing page is missing. Dev effort estimate: 1 day. This should be treated as a prerequisite for activation, not a post-launch fix.

- **Week 51 is the natural membership acquisition peak.** December = post-install intent, end-of-year car maintenance mindset, new car delivery follow-up. These ads are well-timed to run this week and through January. The seasonal framing holds through at least February.

- **Connection to Week 50 PPF ads (Dec 9):** Buyers who clicked the PPF ads last week but did not convert are now warm membership prospects — they know who Pristine is and what PPF costs. Set up a custom combination audience: "visited /ppf or /services in the last 14 days" + "did not complete /booking" and apply it to Ad Group 2 with a +40% bid modifier. These buyers are primed for the next-step message: now that you have film, here is the plan that keeps it working.

- **Tone check:** "Ceramic Care. Never Missed." — benefit-led, addresses a real ICP anxiety without manufactured urgency. "Stone chips, UV compound over time" — accurate statement about degradation, not an invented scare claim. "Ceramic Pro certified" — specific credential, not "best installer in Melbourne." No "passionate about cars," no "we offer," no generic superlatives. No "detailing" or "detailer." Plan names and prices used exactly as they exist in the product.
