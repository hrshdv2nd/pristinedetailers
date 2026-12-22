# Email Campaign: Seasonal — Peak Summer / Holiday Road Trip Season
**Date written:** 2026-12-22
**Week:** 4 of December
**Focus:** Seasonal Campaign — Melbourne Summer
**Season:** Summer (December–February, Melbourne)
**Type:** One broadcast email + one optional January nudge to non-bookers
**Author:** Casey (Email & Retention Specialist)
**Themes:** Heat and UV on paint, holiday road trips (stone chips), January booking slots

> Note: the task prompt said "May / Autumn". The system date is 22 December 2026, so this is written for **summer**, per the Week D rule in `casey-email.md`.

---

## Campaign Brief

**Segment:** All customers, members and past clients
**Goal:** Fill January ceramic/graphene/PPF/maintenance slots, and lift add-on attach (glass, wheel, leather) on those bookings.
**Insight:** The November send pushed the pre-Christmas window. Anyone who didn't book then is now in the gap: studio closed or nearly closed, car about to do its biggest road-trip stretch of the year, and the hottest weeks still ahead. A Christmas-week email works if it is short, warm, and gives them one easy thing to do: lock a January slot while it's top of mind, before the holiday drive.
**CTA:** Book a January slot → https://pristinedetailers.com.au/booking
**Angle:** "You're about to drive to the coast. Here's what that does to the front of your car, and how to get ahead of it."

**What makes this different from the November 24 send:**
- November: hard deadline (the Christmas shutdown), UV arriving.
- This one: no deadline theatre. A holiday-drive warning plus an easy January booking. Warmer, shorter, more personal.

**To confirm before sending (placeholders in the copy):**
- `[REOPEN DATE]`: studio's actual first booking day in January. I don't have this on file, so confirm it.
- Whether any January offer is approved. The copy runs with **no discount**, consistent with November. An optional add-on line is marked below.

---

## Sequence Overview

```
Sequence Name:  December Summer Broadcast — Before the Holiday Drive
Trigger:        Week 4 calendar send
Goal:           January bookings (coating, PPF, maintenance) + add-on attach
Length:         1 broadcast + 1 optional nudge to clickers who didn't book
Audience:       All customers (members + past clients)
Send timing:    Wednesday 23 December, 7:30am AEDT (inbox before the holiday rush)
Exit Condition: Books a slot or replies; suppress anyone who booked since Nov 25
```

---

## Email 1: Broadcast — Before You Hit the Highway

```
Subject:    Before you drive to the coast
Preview:    Four hours on the Princes Highway does more to your front end than a month in the city.
```

**Body:**

---

Hi [First name],

Quick one before the break.

If your [Car make/model] is heading down the Peninsula, out to Phillip Island or along the Great Ocean Road over the next couple of weeks, the front bumper, bonnet edge and mirrors are about to take the hit. Stone chips on the freeway aren't bad luck. They're physics. Every truck, every gravel shoulder, every unsealed car park at the beach throws something at your paint.

Summer adds a second problem. Dark paint in direct Melbourne sun gets properly hot, and a coating that hasn't been maintained for a year or more stops shedding water and grime the way it did on day one. It still protects, but it works harder and looks tired.

Here's where most people land:

**Your car is protected and you're just curious.** Nothing to do now. Rinse off bugs and bird droppings quickly (don't let them bake), wash with a clean mitt, and skip the drive-through brushes.

**Your coating or film is over 12 months old.** A maintenance visit restores the slickness and the water-beading. It's a couple of hours, and far cheaper than redoing anything.

**You've been meaning to get PPF on the front end.** This is the one I'd do first if you drive long distances. It's the only thing that physically stops the chip.

**You're still uncoated.** Ceramic from $750 or graphene from $999. If you've been putting it off, the studio reopens on **[REOPEN DATE]** and January is a good time to be curing a coating, with the car off the road for the day and nothing else on.

We're closed over the break, but you can lock in your January slot now so it's one less thing to remember.

→ **[Book a January slot](https://pristinedetailers.com.au/booking)**

Not sure what your car needs? Reply with the make, the year, and when it was last protected, and I'll tell you straight, even if the answer is "you're fine."

Have a good Christmas, and drive safe out there.

**Tom**
Pristine Detailers
Melbourne, VIC

*P.S. If you're booking in anyway, glass coating ($150) is worth adding before summer storms and long night drives. Rain just clears off the windscreen.*

*You're receiving this because you're a Pristine Detailers customer or member. [Unsubscribe](#)*

---

**Primary CTA:** Book a January slot → https://pristinedetailers.com.au/booking
**Secondary CTA:** Reply with make, year and protection history

---

## Email 2 (optional): January Nudge — Clickers Who Didn't Book

```
Send:       Tuesday 5 January 2027, 7:30am AEDT (only to clicked-not-booked from Email 1)
Subject:    Still thinking about the [Car make]?
Preview:    No pressure. Here's what January looks like.
```

**Body:**

---

Hi [First name],

You looked at booking before Christmas. If it slipped off the list, that's normal.

We're back on **[REOPEN DATE]**, and slots tend to fill quickly in the weeks after the break because everyone comes back from the coast with new chips and wants to deal with them.

If it helps: a ceramic coating is one day at the studio, a maintenance visit is a couple of hours, and PPF on the front end usually takes a few days depending on coverage. Tell me what you're driving and I'll tell you which one makes sense.

→ **[See what's available](https://pristinedetailers.com.au/booking)**

Or just reply to this email. It comes straight to me.

**Tom**
Pristine Detailers

---

## Copy Notes

- **Subject "Before you drive to the coast"** is specific to what the reader is about to do, not to what we want. Short, no urgency language, reads like a note from a person.
- **No thermal/UV statistics.** The November email quoted precise temperatures; I haven't re-verified those numbers, so this send relies on the physical claim that is safe (dark paint gets very hot, old coatings lose hydrophobic performance) rather than adding new unverified figures.
- **Four self-sorting paragraphs**, so everyone finds themselves in one. The first one tells protected customers there's nothing to buy. That earns trust, and the "you're fine" reply line does the same.
- **Real constraint only.** The only date is the actual reopening. No fake scarcity, no discount, consistent with the premium positioning and the November send.
- **Word choices** follow the context doc: protection, studio, certified-adjacent language kept to what we can prove; avoided "detailing", "we offer", "please", and superlatives.
- **Glass coating P.S.** is the add-on attach play: low-friction, summer-relevant, and $150.

## Segmentation Notes

| Segment | Adjust |
|---|---|
| Active members | Swap paragraph order: maintenance first. Mention their next service is due. |
| PPF / coating customers 12+ months out | Reference coating type and date: "Your [graphene coating] from [month/year]…" |
| Coastal / Peninsula suburbs (Brighton, Mornington, Mount Martha, Rye, Sorrento) | Name their beach in paragraph 2. |
| Uncoated / one-off past clients | Standard send, uncoated paragraph first. |
| Booked since 25 Nov | Suppress. |
| Anyone in an active win-back sequence (Dec 15 send) | Suppress until sequence finishes. |

**Personalisation variables:** `[First name]`, `[Car make/model]` (CRM; fall back to "your car" if missing), `[REOPEN DATE]` (manual).

## A/B Test Suggestions

- **Subject A:** "Before you drive to the coast" (situational)
- **Subject B:** "Your front bumper is about to have a busy week" (playful, specific)
- **CTA A:** "Book a January slot" vs **B:** "Hold a January slot" (lower commitment wording)

## Send Plan

| Date | Action |
|---|---|
| Tue 22 Dec | Confirm `[REOPEN DATE]`, proof, apply suppressions |
| Wed 23 Dec, 7:30am AEDT | Send Email 1 |
| Mon 28 Dec | Check replies; respond personally (small list, handle by hand) |
| Tue 5 Jan 2027 | Send Email 2 to clicked-not-booked |
| Fri 8 Jan | Report opens, clicks, replies, bookings, add-on attach |

## Success Metrics

| Metric | Target |
|---|---|
| Open rate | 35–42% |
| Click-through | 5–8% |
| Reply rate | 1.5–3% |
| Booking conversion from click | 8–14% |
| Opt-out | <1.5% |

---

*Written by Casey · Pristine Detailers Email & Retention*
