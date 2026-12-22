# CRO Audit — Booking Flow
**Date:** 2026-12-22 (ISO week 52, rotation week 4 → Booking)
**Auditor:** Riley (CRO Analyst)
**File:** `components/pages/booking.tsx` (851 lines)
**Goal:** Complete a booking (Service → Upgrades → Schedule → Confirm)
**Prior audits:** 05-12, 06-09, 11-24. The 11-24 issues (no service descriptions, 7-col date grid and 5-col time grid on mobile, no trust signals in the flow) are **still unfixed**. The file has not changed since that audit. The three issues below are new. Treat the 11-24 issues as still open and in the backlog.

---

## Issue 1: "Confirm & pay" and the 20% deposit promise are not backed by any payment step

**Element:** Confirm button, `Booking()` line 340. Deposit copy in `StepConfirm`, line 819. `handleConfirm`, lines 135–175.

**Current state:**
- The button says `Confirm & pay $${total}`. That is the full GST-inclusive total, for example $7,993.90 for PPF Full Car.
- The terms line says "A 20% deposit is charged now; the balance post-service."
- `handleConfirm` only POSTs to `/api/setmore/book`. That route has no Stripe, deposit or checkout code. `app/api/webhooks/stripe/route.ts` exists, but nothing in the booking flow starts a payment.
- The success screen (line 206) says "Booking confirmed!" and never mentions payment.

**Why it hurts:** There are two possible outcomes, and both are bad.
- **Nothing is charged.** A $3,000–$8,000 buyer clicks a button labelled "pay" with the full amount on it and nothing happens. This reads as broken or fake, and it undermines the trust the premium positioning depends on. Pristine also takes bookings with no commitment and no deposit, which invites no-shows on 2–7 day jobs.
- **Payment is meant to be taken but isn't.** Then the business is losing the deposit that the copy promises.

Either way, a customer who sees "pay $7,993.90" (not the roughly $1,600 deposit the terms describe) is more likely to abandon on the last click.

**Recommendation:**
1. Confirm with the owner whether a deposit is actually collected. This is a **blocker for any copy change** and should be settled before the fix.
2. If it is collected (Stripe Payment Link or Checkout after the Setmore booking), show the deposit explicitly on the button and in the aside:
   ```tsx
   const deposit = Math.round(total * 0.2 * 100) / 100;
   // button:
   `Pay $${deposit.toLocaleString()} deposit & confirm`
   // aside, under Total:
   <div>Due today (20% deposit): ${deposit.toLocaleString()} · Balance after service: ${(total - deposit).toLocaleString()}</div>
   ```
3. If it is not collected, change the button to `Confirm booking` and delete "A 20% deposit is charged now; the balance post-service." on line 819. Replace it with what actually happens, for example "No payment today. Pay after your service."

---

## Issue 2: The flow is written for a mobile detailer, but the business is studio-based, and there is no studio address or arrival information

**Element:** Success screen lines 208–209. `StepConfirm` subhead line 789. Address field and helper text, `StepSchedule`, lines 715–728 (helper text at line 727). `StepConfirm` "Technician" row, line 795; `staffName="Pristine Detailers"` prop, line 304.

**Current state:** The copy says:
- "We'll text you when your technician is 30 minutes out" (lines 208–209 and 789)
- "Technician: Pristine Detailers" (the `staffName` prop on line 304, which is the company name, not a person)
- An Address field with the helper text "Required for mobile window tinting · greater Melbourne"

But `.agents/product-marketing-context.md` says ceramic, graphene and PPF are done **at the Melbourne studio** and only window tinting is mobile. Window tinting is not in `SERVICES` (lines 10–15), so every bookable service is studio work.

**Why it hurts:** A customer booking a $2,999 PPF job is asked for a home address and told a technician is "30 minutes out". They conclude one of two things: the work happens at their home, or the site is sloppy. Both undercut the "studio-grade quality control" argument, which is the main reason to pay a premium. No step tells them where to drop the car, how long to leave it, or what to do about getting home (2-day and 7-day jobs). That is a real objection for a car owner, and the page never answers it. The Address field also creates friction. It is a free-text field with no clear purpose.

**Recommendation:**
1. Remove the `address` state and field, or make it conditional on a tinting service when one is added. If you keep it, relabel it "Pickup/drop-off address (optional)".
2. In `StepConfirm`, replace the "Technician" row with a "Location" row showing the studio address.
3. Change the subhead (line 789) and the success screen (lines 208–209):
   - **Before:** `Review and confirm - we'll text you when your technician is 30 mins out.`
   - **After:** `Review and confirm. We'll email your drop-off details and text you when your car is ready.`
   - **Before:** `We'll text you when your technician is 30 minutes out.`
   - **After:** `Drop-off is at our Melbourne studio. We'll send the address and arrival time by email and text you when your car is ready.`
4. Add a line to the Schedule step for jobs over one day: "This job takes 2 days. Drop off in the morning, and we'll text you when it's ready."

---

## Issue 3: The upsell card is shown for every service, with copy and a savings claim that don't hold

**Element:** `StepAddons` upsell card, lines ~516–555 (image on line 525). Label on line 529 ("Recommended upgrade · save $200"). Body on line 533. Price on line 129.

**Current state:** The card shows for all four services. It says "Since we're polishing anyway, lock in 3 years of hydrophobic protection for an extra $1,890." and "save $200".
- For a **Ceramic Coating** booking ($999), it offers to add a second ceramic coating for $1,890. That is nonsensical and shows the page isn't paying attention to the customer's choice.
- For **PPF** bookings, nobody is "polishing anyway", so the copy is wrong.
- "Save $200" has no reference price on the page. The base Ceramic Coating is $999 and the upgrade is $1,890, so the customer cannot see any saving. An unexplained discount on a ~$2k add-on looks like a gimmick.
- The image is `scratch-repair.jpg` with `alt=""`, which has no connection to coating.
- On mobile the card is a flex row (image 120px, copy, button), so the text column is squeezed.

**Why it hurts:** The upsell is the highest-value moment in the flow. Showing it to the wrong customer makes the flow look automated, and it discards the chance to offer the right next step, such as leather/wheel/glass coatings with ceramic, or PPF with a ceramic top coat.

**Recommendation:**
1. Make the card conditional. Show the ceramic upgrade only when `service === 'revitalise-detail'` (the only service where "polishing anyway" is true):
   ```tsx
   {service === 'revitalise-detail' && ( /* upsell card */ )}
   ```
2. Replace the "save $200" claim with a verifiable one, or remove it. If the saving is real, state the reference price: "Normally $2,090 when booked separately. Save $200."
3. For ceramic and PPF bookings, promote the existing add-ons instead (leather, wheel, glass, from `ADD_ON_LIST`) with one line of benefit each. Right now they are only a name and a price.
4. Add `flexWrap: 'wrap'` to the card's flex container and stack it on mobile.

---

## Quick-Win Copy Change

**Element:** Final-step CTA and terms, line 340 and line 819. Use after the Issue 1 payment question is settled.

**Before (if no payment is taken):**
```
Confirm & pay $7,993.90
I agree to the service terms and 24h cancellation policy. A 20% deposit is charged now; the balance post-service.
```
**After:**
```
Confirm booking
I agree to the service terms and 24h cancellation policy. No payment today — we'll invoice after your service.
```

**Before (if a deposit is taken):**
```
Confirm & pay $7,993.90
```
**After:**
```
Pay $1,598.78 deposit & confirm
```

Whichever applies, the button must state the amount that is actually charged.

---

## Bigger-Bet A/B Test

**Hypothesis:** The final step loses buyers because it asks for a large commitment with no payment clarity and no studio details. A single-screen "what happens next" panel will raise Step 4 (Confirm) completion and reduce post-booking cancellations.

**Control:** The current `StepConfirm` (summary table + pre-ticked terms).

**Variant:** Add a "What happens next" panel above the summary table, with numbered steps and the studio address:
1. Today: booking confirmed by email, with a deposit receipt if one applies.
2. Drop-off: a morning slot at the studio, with address and a map link.
3. Pickup: we text you when it's ready; the balance is due on collection.
4. Warranty: certificate emailed on completion.

Make the T&C checkbox unchecked by default, with the Confirm button disabled until it's ticked. The checkbox is currently `defaultChecked` and does not gate submission, so it records no consent.

**Primary metric:** Step 3 → Confirm click-through rate.
**Secondary metrics:** Confirm → success rate, no-show or cancellation rate in the 14 days after booking, and average booking value.
**Run condition:** Resolve Issue 1 (payment) and Issue 2 (location) first. The panel cannot make claims the flow doesn't deliver.
**Sample size:** At current volume (39 reviews in ~6 years suggests low bookings), a clean A/B test is unlikely to reach significance quickly. Run it as a sequential before/after for 4–6 weeks and compare against the previous 6 weeks of Setmore bookings.

---

## Follow-ups for Jordan (copy-only, safe once Issue 1 is answered)
- Lines 208–209 and 789: replace the "technician 30 minutes out" copy (Issue 2).
- Line 529: remove or substantiate "save $200" (Issue 3).
- Line 340 / 819: update after the owner confirms payment behaviour (Issue 1).

## Data discrepancy to check
`SERVICES` lists Ceramic Coating at $999 (line 12) and PPF Full Front at $2,999 (line 13). The product marketing context lists Ceramic Coating from $750 and PPF from $3,000. The price shown at the booking step may differ from what the site and ads promise. The `SETMORE_MAP` entries for both PPF services have empty `serviceKey` (lines 29–30), so those services can't be booked online and customers get "Service not yet linked to Setmore - please call us to book this service." (line 680) after they have already entered everything. This was flagged in the May audit and remains unresolved.
