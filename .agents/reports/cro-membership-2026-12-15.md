# CRO Audit — Membership Page
**Date:** 2026-12-15
**Auditor:** Riley (CRO Analyst)
**Week:** 51 (Cycle Week 3 → Membership)
**Prior audit:** `cro-membership-2026-10-20.md` (Week 43 — 8 weeks ago)

---

## Status: October P0s Are Still Unresolved

The October 2026 audit flagged two P0 issues — the `/membership` redirect and the portal dead-end loop — both requiring under 2 hours of work combined. Neither has been fixed. This audit documents their current state, adds one new issue not in prior reports, and escalates priority.

---

## Page Context

- **Target:** Melbourne car owner who wants ongoing protection care on a subscription basis
- **Primary goal:** Convert a visitor to an Essential ($99/mo) or Signature ($149/mo) subscription
- **Actual state:** No public acquisition path exists. The `/membership` URL redirects to services. The footer advertises membership plans that link nowhere. The portal non-member state offers no plan details.
- **8-week conversion count from public site:** Zero. The acquisition funnel has been physically absent since at least October 20, 2026.

---

## Issue 1 — Footer "Membership" Column Actively Misleads Visitors on Every Page (NEW)

**Element:** `components/shared/footer.tsx`, lines 70–77

**Problem:**

The site footer renders a "Membership" section on every public page. Its four links are:

| Link label | Destination | Works? |
|---|---|---|
| Plans | `/services` | No — services page has no membership content |
| Member Perks | `/services` | No — same dead end |
| Savings Calculator | `/services` | No — the tool does not exist anywhere on the site |
| Priority Booking | `/booking` | Yes — but unrelated to membership |

This is not a placeholder — it appears to every visitor on every page. A user who discovers "Pristine Detailers" via organic search, reads through the services page, and scrolls to the footer will see "Membership → Plans" and click it. They land on the services page, which is the page they just left. "Savings Calculator" implies a comparison tool that does not exist. The footer is manufacturing intent and then not fulfilling it, which erodes trust more than simply not mentioning membership at all.

This was not in the October audit because the footer's membership links were not examined — they were added independently of the main page removal, possibly as aspirational placeholders.

**Recommendation:**

Until the `/membership` page is rebuilt, clean the footer to remove false promises:

```tsx
// components/shared/footer.tsx — replace the Membership column links
{
  title: 'Membership',
  links: [
    { label: 'Join', href: '/dashboard/membership' },
    { label: 'Priority Booking', href: '/booking' },
  ],
}
```

Remove "Plans", "Member Perks", and "Savings Calculator" until those pages exist. "Join" → `/dashboard/membership` creates an account-sign-up touchpoint. 10-minute change. Stops the most visible trust-erosion path on the site.

---

## Issue 2 — `/membership` Still Redirects to `/services` After 8 Weeks (P0 Repeat)

**Element:** `app/membership/page.tsx`, line 4 — `redirect('/services')`

**Problem:**

Unchanged since the October audit. Every inbound link to `/membership` — referral emails, old social posts, any SEO snippet that cached the URL, the `about/refer-a-mate` page — deposits the visitor on the services page. The services page (`components/pages/services.tsx`) contains no instance of the word "membership". Confirmed via grep.

The backend is complete and working. `startMembershipCheckout(planId)` in `actions/membership.ts` (lines 56–83) creates a Stripe customer, looks up the plan's `stripe_price_id`, and redirects to Stripe Checkout with the correct success/cancel URLs. This function has never been called from any public UI.

The gap is a single page with two plan cards and two CTAs. The function signature already knows everything it needs: a `planId` string. The plan IDs live in Supabase under `membership_plans`.

**Recommendation — minimum viable `/membership` page (1 day, not 1 week):**

```
/app/membership/page.tsx  →  replace redirect() with a real page
```

Required elements only:
1. H1 — something specific to the value proposition (see Quick Win below for the exact line)
2. Two plan cards — Essential ($99/mo) and Signature ($149/mo), with their `id` fields from Supabase
3. Per-plan CTA: unauthenticated → `/signup?next=/membership`, authenticated → `startMembershipCheckout(planId)` server action
4. One testimonial — Priya S. (Range Rover Sport owner) from the June 2026 audit: "Six months of school-run punishment and it still looks showroom. Membership has paid for itself."

No images required. No new design system components required. The portal's existing dark card (`membership-client.tsx`, lines 54–73) can be adapted to a public-facing plan card in under an hour.

---

## Issue 3 — Portal Non-Member State Has No Plan Data, Pricing, or CTA That Works

**Element:** `components/portal/customer/membership-client.tsx`, lines 76–83

**Problem:**

A logged-in customer without an active membership sees:

> **No Active Membership**
> Choose a plan to start booking premium care.
> **[View Plans]** → `href="/services"`

The link at line 79 still points to `/services`. More fundamentally, the non-member state shows zero plan information — no pricing, no plan names, no benefits list. A user motivated to subscribe cannot do so from this screen even if they wanted to: they would need to know the plan names and prices, which only appear in the Supabase `membership_plans` table, which is never queried for this view.

The `startMembershipCheckout` server action is imported at line 7 of this file. The `handleCheckout(planId)` function at lines 24–29 is wired and working. The only missing piece is plan data flowing into the component.

The `getMembershipStatus()` query in `actions/membership.ts` (line 29) uses `select('*, membership_plans(*)')` — this pulls the user's current plan. A second query `getMembershipPlans()` returning all active plans from the same table would take 5 minutes to write.

**Recommendation — two-step fix:**

Step 1 (30 min): Add `getMembershipPlans()` to `actions/membership.ts`:
```ts
export async function getMembershipPlans(): Promise<MembershipPlan[]> {
  const supabase = await createClient();
  const { data } = await supabase
    .from('membership_plans')
    .select('*')
    .eq('active', true)
    .order('price_monthly', { ascending: true });
  return (data as MembershipPlan[]) ?? [];
}
```

Step 2 (1 hour): Replace the "No Active Membership" placeholder in `membership-client.tsx` with inline plan cards that call `handleCheckout(plan.id)` directly — same button handling already used at line 46 for active members. Pass `plans: MembershipPlan[]` into the component via `app/dashboard/membership/page.tsx`.

---

## Quick Win — Fix the H1 on the Missing Membership Page

When the page is rebuilt, the first copy decision is the H1. The October audit left this open. Here is the specific line to use:

**Before (October suggestion — too generic):**
> "Monthly care for Melbourne cars that can't afford to look ordinary."

**After (more specific to the actual product — ongoing protection, not just aesthetics):**
> "Your car's protection plan. Monthly, managed, never missed."

**Rationale:** The ICP's core anxiety is "I keep meaning to get it protected but I never get around to it" (product-marketing-context.md, line 75). The membership product solves that exact problem — recurring protection without the mental overhead. The H1 should address the inertia objection directly, not just describe the aesthetic outcome.

Secondary option (addresses the value-vs-price objection first):
> "Ceramic-grade care from $99 a month. For cars worth more than a one-off service."

---

## Bigger Bet — Move Membership into the Nav

**Hypothesis:** Adding "Membership" as a top-level nav item (between "Services" and "Book") that links to `/membership` (once rebuilt) will increase membership page sessions by 40%+ and produce measurable first-time sign-ups within 30 days of launch.

**Current nav links** (`components/shared/nav.tsx`): Nav has no reference to "membership" anywhere — confirmed via grep. The only membership entry points are (a) the footer's broken links, (b) the customer portal sidebar at `components/portal/layout/sidebar.tsx:13`, and (c) word of mouth.

**Why the nav matters more than the footer:**

The footer is a passive discovery point for visitors who have already decided to leave. The nav is the primary wayfinding tool for every session on every page. A "Membership" nav item:
- Makes the subscription product visible to all services and home page visitors
- Creates a clear separation between one-off services ($750–$3,000) and the recurring product ($99–$149/mo), which serves the "I want something that actually lasts" ICP who isn't yet ready to commit to a $999 graphene coating
- Surfaces a lower entry-price option ($99/mo) earlier in the consideration journey

**Control:** No nav membership entry point — zero organic discovery from site navigation.
**Variant:** "Membership" nav item linking to `/membership` page.
**Primary metric:** Membership page sessions per 100 site sessions.
**Secondary metric:** Membership sign-ups per 30 days.

**Prerequisite:** The `/membership` page (Issue 2) must exist before the nav link ships.

---

## Summary Prioritisation

| Priority | Issue | File | Effort | Expected Impact |
|---|---|---|---|---|
| **P0** | Footer Membership links point to services | `footer.tsx:70–77` | 10 min | Stops trust erosion on every page; removes the "Savings Calculator" ghost feature |
| **P0** | `/membership` still redirects to `/services` (8 weeks unresolved) | `app/membership/page.tsx:4` | 1 day | Restores membership acquisition path; zero sign-ups possible until this ships |
| **P0** | Portal non-member state shows no plan data or pricing | `membership-client.tsx:76–83` + `actions/membership.ts` | 1.5 hours | Gives every logged-in non-member a direct path to subscribe |
| **P1** | No membership entry in site nav | `components/shared/nav.tsx` | 30 min (after page ships) | Surfaces membership to all site traffic |

**The membership product has had no public acquisition path for at least 8 weeks. P0 items above require under 3 hours of dev time combined. Fix the footer today (10 minutes). Ship the page this sprint.**
