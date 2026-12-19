# STR Revenue Management & Pricing Template

*A rules-based operating system for pricing short-term rentals. Built for a small self-managed portfolio using a PMS (OwnerRez) and a dynamic pricing tool (PriceLabs), but the rules apply to any stack. Example numbers come from two Door County, WI waterfront homes and are there to show scale, not to copy.*

---

## 1. Core doctrine

1. **Price above market. Hold rate. Flex everything else first.** Rate is the last lever, not the first.
2. **Data informed, not data driven.** Every change needs a reason you can state in one line. "Because the date was open" is not a reason.
3. **Occupancy shows your past pricing, not demand.** A 100%-booked night tells you nothing about how much more you could have charged. Look at shoulder softness and day-of-week gaps instead.
4. **Full too early = too cheap.** If dates sell out well before the market's normal booking window, your floor/base is too low.
5. **Before cutting price, ask: are guests supposed to be booking yet?** Empty at 60 days is normal for some seasons.
6. **Sometimes the right move is to hold.**

---

## 2. The decision framework (run for every price or restriction change)

**Pace → Timing → Demand → Comparison → Decision**

| Step | Question | What to check |
|---|---|---|
| **1. Pace** | Where are we? | Own occupancy vs market comp set for next 7/30/60/90/180 days (MPI), and vs your own same-time-last-year (STLY). Pickup in last 7/15 days (own and market). Confirm the comp set is right before trusting the number. |
| **2. Timing** | Is it weak, or just late? | Your booking window for *this* property, *this* season. Compare bookings made by the same date last year, then check whether the window itself has shrunk before calling demand weak. |
| **3. Demand** | What's driving it, and has the market moved? | Events are a clue, not proof. Validate with market occupancy moving, pickup increasing, competitors getting booked, booked rates rising. |
| **4. Comparison** | Right competitors, doing what? | The comp set changes as the window closes: at 120 days it's similar homes; at 10 days it's anything still open. Watch who got booked, at what rate, and whether they dropped min stay. |
| **5. Decision** | Did anything change enough to act? | Use the escalation ladder (§4). Log a one-line evidence statement with every change. No evidence, no change. |

**"Materially" ahead/behind = ±5% vs market pace.**

---

## 3. The scorecard — five numbers, always read together

One number misleads. Report all five per property, per season/window, own vs market and vs STLY.

| # | Metric | Question | The tell |
|---|---|---|---|
| 1 | **Occupancy** | How full, and at what price? | Full isn't a win if weekends that normally book 45 days out sold at 120. |
| 2 | **ADR** | What did we sell for? | Chasing occupancy → underpricing. Chasing ADR → empty nights. |
| 3 | **RevPAR** | How hard is the calendar working? | 8 nights × $300 = $2,400 beats 10 × $220 = $2,200. Compare RevPAR across properties and years. |
| 4 | **Booking window** | Booking earlier or later than expected? | Nearly sold out far ahead of the market window → too cheap. Wide open at 20 days when the window is 45 → real problem. |
| 5 | **Market pace** | Is the market slow, or just us? | Us slow + market slow = one story. Us slow + comps filling = price, restrictions, listing quality, or wrong comp set. |

**Plus booked-revenue pace:** nightly rent on the books for the next 7/14/30/60/90 days vs the same windows at the same date last year (rent only, no fees). This catches "full at the floor," which occupancy pace hides.

---

## 4. The escalation ladder (when dates aren't moving)

Work down the list in order. Don't skip steps.

1. **Hold** — confirm it's actually behind for its booking window.
2. **Loosen minimum stay / check-in rules** — midweek softness is often min-stay blockage, not price.
3. **Day-of-week adjustment.**
4. **Raise ceilings** — give the algorithm headroom on strong dates.
5. **Generate demand** — email your past-guest list, direct-booking links, no prices or discounts in the message.
6. **Add value** — late checkout, early check-in, welcome extras.
7. **Only then, at a pre-set trigger date, reconsider price/floor.**

**If open nights inside 45 days are already sitting at the floor → stop cutting.** Check in order: min-stay and check-in rules → total price with fees vs comps → photos, title, reviews, search rank.

---

## 5. Guardrails

**G1. Every cut has a step-back.** No floor cut or min-stay cut without three things written down:
- the **trigger** that ends it (gap fills, pace returns to MPI 0.95–1.05, X days before arrival, named date passes)
- the **setting it returns to**
- a **review-by date** in case the trigger never fires

Keep a register: ID · property · dates · setting · from → to · set on · trigger · return to · review by · status (open/triggered/closed).

**G2. Daily health checks** (even on days with no bookings):
- Any open night at $0 or below your minimum
- Pricing tool → PMS sync stale (>~36 hours) — top of the report, not a footnote
- Overrides or settings that changed without an approved change (including the pricing tool's own defaults switching back on)
- Holiday dates that still allow check-in

**G3. Block check-in on holidays, not the night.** Thanksgiving, Christmas, New Year's Day, Easter, July 4th: a stay can run through it, but no turnover lands on it.

**G4. Approval before execution.** Analyze → present a table of proposed changes with rationale → approve → execute → verify. Nothing changes without an explicit yes.

**G5. Never discount before the checkpoint.** Pre-committed trigger dates (T-21, T-14, named dates) replace reactive panic.

---

## 6. Minimum stays as the primary yield tool

- **Far out on high-value weekends:** hold 3 nights.
- **As the window compresses:** step to 2.
- **Near-in and midweek gaps:** open 1-night deliberately, always behind a floor so gap-fill stays profitable.
- **Family-first rule (optional):** no 1-night Fri/Sat arrivals.
- **Orphan nights:** offer to adjacent guests as a paid extra night / late checkout (10–20% off) before exposing them to the open market.
- **Holiday stays:** set a fixed block (e.g. Thu–Sun 4-night) so peak holiday nights don't get sold as cheap long stays months out.
- Run an **orphan/gap scan after every new booking** — wall-block risk rises as peak fills.

---

## 7. Day-of-week rules (examples — verify with your own data)

- Peak summer often has **no real weekend premium** → raise base, don't tune DOW.
- Shoulder seasons show **large weekend demand gaps** that outrun realized premiums → add weekend premium.
- **Thursday behaves like a weekend** in some seasons — price and bucket it accordingly.
- **Sunday is the weakest night** — best gap-fill candidate.
- Off-season: weekends can sell 70–100% at near-weekday rates → add Fri/Sat premium; weekdays at 14–40% → min stay 1 and a lower weekday floor.

---

## 8. Seasonal profile template

Build seasons from your own booking history, not the calendar. Fill one row per season/micro-season:

| Season | Dates | Floor | Base | Max | Min stay (wkday/wkend) | Median lead time | Checkpoints (25/50/75/90% booked) | Behind-pace action | Ahead-pace action |
|---|---|---|---|---|---|---|---|---|---|
| *Peak Summer* | *Jul 5–Aug 14* | *$625* | *$675* | *$1,100* | *3/3* | *~120 days* | *dates* | *LOS first, then price* | *raise cap/floor* |
| … | | | | | | | | | |

**Micro-seasons worth splitting out:** holiday weekends (Memorial, July 4, Labor Day), school-break weeks, local festivals, a late-summer softening window, Christmas and NYE weeks.

**How to set them:**
- If peak is ~100% full and many nights sold within 5% of the floor → **the floor is the price; raise it.**
- If a holiday window's ADR came in *below* the surrounding weeks → it was sold too early as an ordinary long stay; add a fixed holiday block and floor.
- If raising ADR in a shoulder window drove occupancy down sharply → lower the weekday floor, keep weekends.
- Review structural changes (date boundaries) before committing pricing.

---

## 9. Booking windows

Classify every season by median lead time (nights-weighted, cancellations and owner stays removed):

| Window type | Lead time | Example seasons |
|---|---|---|
| Long | 3+ months | Peak summer, July 4th, fall colors |
| Medium | 6–12 weeks | Early peak, late August, September |
| Short | 3–6 weeks | Spring, fall, early winter |
| Last-minute | <3 weeks | Winter weekdays, ice-fishing weekends, Thanksgiving/NYE |

- Larger homes book earlier than smaller ones in the same market.
- Last-minute summer bookings sell at lower ADR → they're gap-fill, not a reason to hold inventory.
- 0% booked at 60 days in a last-minute season is normal — **don't discount early.**

---

## 10. Compression events

- Translate the event calendar into floors and ceilings **before** demand arrives.
- Floor protects against late-window decay; ceiling lets the algorithm run.
- Confirm every event with pickup data before pricing to it — events are a clue, not proof.

---

## 11. Operating cadence

| Cadence | What |
|---|---|
| **Daily** | Health checks (G2) · new-booking review (verdict / signals / diagnosis / actions / watch list) · orphan-gap scan · step-back register triggers |
| **Weekly** | Monitoring report answering five questions: (1) pacing vs market? (2) which properties are materially ahead/behind? (3) why? (4) actions taken/needed? (5) what happens if nothing changes? List all open step-backs. |
| **Checkpoint dates** | Season-specific review at each 25/50/75/90% checkpoint |
| **Periodic** | Full audit of overrides: ghost overrides (min price below the seasonal floor does nothing — clean up), caps binding, wall blocks |
| **Annually** | Rebuild seasonal profile and booking windows from the latest booking history |

---

## 12. Tool hygiene (PriceLabs + OwnerRez)

- Pull raw bookings from the PMS and aggregate locally; exclude cancellations and owner blocks from occupancy denominators.
- Use the pricing tool's override list as the source of truth — the calendar view can lag.
- **Overwrite, don't delete.** Deleting overrides across a date range can silently wipe deliberate settings on neighboring dates.
- Keep LOS rules in one place (your PMS or pricing tool, not both), and don't set a lower base on one channel — that's what guests see if sync stalls.
- Check channel markups periodically (e.g. Vrbo ADR falling below Airbnb means the markup needs a look).

---

## 13. Change log entry (template)

```
Date:
Property / dates:
Setting: [floor | base | max | min stay | check-in rule | DOW]
From → To:
Evidence: [pace vs market, pickup, booking-window position, comp behavior]
Step-back trigger / return to / review by:   (required for any cut)
Approved by:
Verified on:
```

---

**In one sentence:** a premium-positioned, pacing-driven system where rate is protected by sequenced levers — stay-length flexibility, algorithm headroom, owned-audience demand, value-adds — each firing on pre-committed trigger dates, so price cuts are the last resort and every cut has a way back.
