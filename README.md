# STR Revenue Management & Pricing Template — v2

*A rules-based operating system for pricing short-term rentals. Built for a small self-managed portfolio using OwnerRez (PMS) and PriceLabs (dynamic pricing), but the rules apply to any stack. v2 adds goal-based pricing, a channel net-rate check, a plan QA gate, setup verification, a leak ledger and a "shop your own house" check.*

---

## 1. Core doctrine

1. **Price above market. Hold rate. Flex everything else first.** Rate is the last lever, not the first.
2. **Data informed, not data driven.** Every change needs a reason you can state in one line. "Because the date was open" is not a reason.
3. **Occupancy shows your past pricing, not demand.** A 100%-booked night tells you nothing about how much more you could have charged. Look at shoulder softness and day-of-week gaps instead.
4. **Full too early = too cheap.** If dates sell out well before the market's normal booking window, your floor/base is too low.
5. **Before cutting price, ask: are guests supposed to be booking yet?** Empty at 60 days is normal for some seasons.
6. **Every property has a written annual goal, broken into months.** Prices are checked against the goal as well as the market.
7. **Sometimes the right move is to hold.**

---

## 2. The decision framework (run for every price or restriction change)

**Pace → Timing → Demand → Comparison → Decision**

| Step | Question | What to check |
|---|---|---|
| **1. Pace** | Where are we? | Own occupancy vs market comp set for next 7/30/60/90/180 days (MPI), and vs own same-time-last-year (STLY). Pickup in last 7/15 days. Last-booked date. Confirm the comp set is right before trusting the number. |
| **2. Timing** | Is it weak, or just late? | Your booking window for *this* property, *this* season. Compare bookings made by the same date last year, then check whether the window itself has shrunk before calling demand weak. |
| **3. Demand** | What's driving it, and has the market moved? | Events are a clue, not proof. Validate with market occupancy moving, pickup increasing, competitors getting booked, booked rates rising. |
| **4. Comparison** | Right competitors, doing what? | Far out: similar homes and the best comps. Close in: anything still open, including smaller bedroom counts. Watch who got booked, at what rate, and whether they dropped min stay. |
| **5. Decision** | Did anything change enough to act? | Use the escalation ladder (§4). Check the month against its goal (§3). Log a one-line evidence statement with every change. No evidence, no change. |

**"Materially" ahead/behind = ±5% vs market pace.**

---

## 3. Goals and the scoreboard

### 3a. Set the annual goal
- Start from **trailing-12 actuals** (OwnerRez, gross ex tax, by stay night). Outside estimates are a cross-check, never the base — listed prices are not realized prices.
- Add the dollar value of each **open lever** (each with a range and a first action). The goal is baseline + levers.
- Keep it within roughly ±10–15% of what the data supports; flag anything more aggressive and say what it depends on.

### 3b. Break it into months
- **Month target** = last year's month (by stay date) + the levers that land in that month. Peak-rate levers land in peak; midweek and winter levers land where those nights are; site and channel fixes spread in proportion to revenue.
- Monthly shares must add to 100% and the months must add to the annual goal (±2%).

### 3c. Check the price against the goal
- **Rent ADR needed** = month rent target ÷ (available nights × expected occupancy). Available nights exclude owner blocks.
- Compare with the month's average listed price in PriceLabs. Listed prices run above realized (unsold nights, close-in decay), so **listed ÷ needed under ~1.15 is a warning** that the calendar probably can't deliver the month.
- Pick the lever that fits the month: a rate month (sold out last year) needs price; an occupancy month needs LOS, positioning or demand generation.

### 3d. The scoreboard
Two lenses, labeled separately — never mix them:
- **Market pacing** — own vs comp set, now and vs STLY (the five numbers below).
- **Goal pacing** — revenue on the books and realized vs each month's target.

| # | Metric | Question | The tell |
|---|---|---|---|
| 1 | **Occupancy** | How full, and at what price? | Full isn't a win if weekends that normally book 45 days out sold at 120. |
| 2 | **ADR** | What did we sell for? | Chasing occupancy → underpricing. Chasing ADR → empty nights. |
| 3 | **RevPAR** | How hard is the calendar working? | 8 nights × $300 = $2,400 beats 10 × $220 = $2,200. |
| 4 | **Booking window** | Booking earlier or later than expected? | Nearly sold out far ahead of the market window → too cheap. Wide open at 20 days when the window is 45 → real problem. |
| 5 | **Market pace** | Is the market slow, or just us? | Us slow + market slow = one story. Us slow + comps filling = price, restrictions, listing quality, or wrong comp set. |

**Plus:** booked-revenue pace (rent on the books for the next 7/14/30/60/90 days vs the same date last year, rent only), the **last-booked date**, and each property's lever scoreboard (§15).

---

## 4. The escalation ladder (when dates aren't moving)

Work down the list in order. Don't skip steps.

1. **Hold** — confirm it's actually behind for its booking window and its monthly goal.
2. **Loosen minimum stay / check-in rules** — midweek softness is often min-stay blockage, not price.
3. **Day-of-week adjustment.**
4. **Raise ceilings** — give the algorithm headroom on strong dates.
5. **Generate demand** — email past guests, direct-booking links, no prices or discounts in the message.
6. **Add value** — late checkout, early check-in, welcome extras.
7. **One-change refresh** — change one setting you rarely touch, for the stuck dates only (e.g. min stay or cancellation terms for that window), with a step-back. Don't count things you change often (photos, title).
8. **Only then, at a pre-set trigger date, reconsider price/floor** — on those dates only, never the listing-wide floor.

**If open nights inside 45 days are already sitting at the floor → stop cutting.** Check in order: min-stay and check-in rules → total price with fees vs comps → photos, title, reviews, search rank → what a guest sees on the site and each channel (§13).

**No booking in 14+ days (last-booked date)** → run this ladder now, starting with step 1.

---

## 5. Guardrails

**G1. Every cut has a step-back.** No floor cut or min-stay cut without: the **trigger** that ends it, the **setting it returns to**, and a **review-by date**. Keep a register: ID · property · dates · setting · from → to · set on · trigger · return to · review by · status.

**G2. Daily health checks** (even on days with no bookings):
- Any open night at $0 or below your minimum
- Pricing tool → PMS sync stale (>~36 hours) — top of the report
- Overrides or settings changed without an approved change (including the pricing tool's own defaults switching back on)
- Holiday dates that still allow check-in
- **Last-booked date** per property; 14+ days with no new booking is a flag
- **Floors vs the pricing model:** any month with 3+ open nights sitting at the floor — list the floor, the night count, and the pricing tool's unconstrained recommendation (range and average). Context to weigh against that month's listed ÷ needed (§3c), **never an automatic cut proposal.**
- **Comp positioning in high-occupancy months** (months above ~70% occupancy last year): own average vs the comp set's 50th/75th/90th percentiles; every night priced above the comp 90th, with its ratio; and a step-down-to-75th proposal tied to that month's pace trigger date (§9). Name the comp set used and **flag if it changes between runs.**
- These lines appear every day, even with zero new bookings, so trends show up without extra noise.

**G3. Holidays.** Block check-in on Thanksgiving, Christmas, New Year's Day, Easter and July 4th (a stay can run through it). **Exempt every tagged holiday/event date from day-of-week, occupancy-based and last-minute adjustments** — four cuts stacking on Thanksgiving is a rule problem, not a demand signal.
  - Where it lives: a check-in restriction on the date in PriceLabs (date override → check-in) or the PMS. ⚠ The PriceLabs API writes only date, min stay, check-in and check-out — on a date that already has a min/fixed price override, add the restriction in the PriceLabs calendar instead so the price isn't wiped.
  - Check-outs can still land on the holiday, so confirm whether your cleaners work it.

**G4. Approval before execution.** Analyze → table of proposed changes with rationale (before → after, with dollars) → approve → re-read the live value → execute → read back.

**G5. Never discount before the checkpoint.** Pre-committed trigger dates replace reactive panic.

**G6. Plan QA gate** — no seasonal profile or pricing plan goes live until it passes:
- [ ] Monthly targets add to the annual goal (±2%); shares add to 100%
- [ ] Rent ADR needed is re-derived for every month and checked against listed prices (§3c)
- [ ] **Min < base < max**, with the min at least ~30% below base so the engine has room
- [ ] Min is not above what the market books in the low season
- [ ] Seasons not counted twice (your seasonal profile + the engine's own seasonality)
- [ ] **Max price tested against the highest event date** — if it binds, set a date-specific max, not a higher listing-wide one
- [ ] Discount stacking spelled out (last-minute + DOW + occupancy + gap + promotions on the same night)
- [ ] Net rate per channel above the net floor (§12)
- [ ] **Base moves in 5–10% steps, a couple of weeks apart; any change over 10% needs an explicit OK**

**G7. Setup verification** after every profile upload or plan change:
- Read back every planned setting live (PriceLabs and OwnerRez) and mark ✓ / ⚠ / missing.
- Check 5–8 spot dates (one per season, the highest event date, a holiday) in both PriceLabs and OwnerRez.
- After prices have had time to post, confirm what the channels actually show.
- Confirm LOS still lives in one place.

---

## 6. Minimum stays as the primary yield tool

- **Far out on high-value weekends:** hold 3 nights.
- **As the window compresses:** step to 2 — earlier than the market does.
- **Near-in and midweek gaps:** open 1-night deliberately, always behind a floor.
- **Shoulder Friday arrivals:** 3 nights (Fri 3 / Sat 2 / Sun 2).
- **Family-first rule:** no 1-night Fri/Sat arrivals.
- **Orphan nights:** orphan-night rule on; offer to adjacent guests as a paid extra night / late checkout at **10% / 15% / 20% off for 2 / 3 / 4 nights**, gaps only, removed once filled.
- **Holiday stays:** fixed block (e.g. Thu–Sun 4-night) so holiday nights aren't sold as cheap long stays months out.
- **Sunday:** a priced "stay through Monday" third night where Sundays sit empty behind booked Saturdays.
- Run an **orphan/gap scan after every new booking**.

---

## 7. Day-of-week rules (verify with your own data)

- **Run the day-of-week chart twice: full year and winter only.** A night at 100% in one season is a rate finding; the annual chart hides it.
- Peak summer often has **no real weekend premium** → raise base, don't tune DOW.
- Shoulder seasons show **large weekend demand gaps** that outrun realized premiums → add weekend premium.
- **Thursday behaves like a weekend** in some seasons.
- **Sunday is the weakest night** — best gap-fill candidate.
- Off-season: weekends selling 100% at near-weekday rates → Fri/Sat premium; weekends not sold out → it's an occupancy/positioning problem, not a rate one.

---

## 8. Seasonal profile template

Build seasons from your own booking history. One row per season/micro-season:

| Season | Dates | Floor | Base | Max | Min stay (wkday/wkend) | Median lead | Checkpoints (25/50/75/90% booked) | Month goal | Rent ADR needed | Behind-pace action | Ahead-pace action |
|---|---|---|---|---|---|---|---|---|---|---|---|
| *Peak Summer* | *Jul 5–Aug 14* | | | | *3/3* | *~120 d* | *dates* | *from §15* | *from §15* | *LOS first, then price* | *raise cap/floor* |

**Rules for setting them:**
- Peak ~100% full with many nights sold within 5% of the floor → **the floor is the price; raise it.**
- **Anchor strong dates to last year:** where a date sold at the top of the market last year, hold its floor about 10% over last year's realized rate (same fee basis), easing as arrival approaches.
- Holiday window ADR below the surrounding weeks → it sold too early as an ordinary long stay; add a fixed holiday block and floor.
- Raising shoulder ADR drove occupancy down sharply → lower the weekday floor, keep weekends.
- Micro-seasons worth splitting out: holiday weekends, school breaks, local festivals, late-summer softening, Christmas and NYE weeks.
- Review structural changes (date boundaries) before committing prices.

---

## 9. Booking windows & calendar horizon

| Window type | Lead time | Example seasons |
|---|---|---|
| Long | 3+ months | Peak summer, July 4th, fall colors |
| Medium | 6–12 weeks | Early peak, late August, September |
| Short | 3–6 weeks | Spring, fall, early winter |
| Last-minute | <3 weeks | Winter weekdays, ice-fishing weekends, Thanksgiving/NYE |

- Larger homes book earlier than smaller ones in the same market.
- Last-minute summer bookings sell at lower ADR → gap-fill, not a reason to hold inventory.
- 0% booked at 60 days in a last-minute season is normal — **don't discount early.**
- **Calendar open and priced at least 12 months out** on every channel. Far-out dates carry a modest premium, not one so high the early bookers can't find you.
- **Peak-rate test rule:** where 2027 is listed above last year's comp 90th percentile, watch pickup vs STLY weekly from the property's trigger date; if behind last year's pace at 90 days out, step down to the 75th.

---

## 10. Compression events

- Translate the event calendar into floors and ceilings **before** demand arrives.
- Floor protects against late-window decay; ceiling lets the algorithm run.
- Confirm every event with pickup data — events are a clue, not proof.
- Test the max price on the biggest event date (G6).

---

## 11. Operating cadence

| Cadence | What |
|---|---|
| **Daily** | Health checks (G2) · new-booking review (verdict / signals / diagnosis / actions / watch list) · orphan-gap scan · step-back register triggers |
| **Weekly** | Monitoring report: (1) pacing vs market? (2) goal pacing vs monthly targets? (3) which properties are materially ahead/behind? (4) why? (5) actions taken/needed? (6) what happens if nothing changes? **(7) What's working.** List all open step-backs and the lever scoreboard. |
| **Checkpoint dates** | Season-specific review at each 25/50/75/90% checkpoint |
| **Monthly** | Month-end: realized vs target; promotions as % of gross from the OwnerRez charge lines |
| **After any plan change** | Plan QA (G6) → setup verification (G7) |
| **Periodic** | Full override audit: ghost overrides, caps binding, wall blocks |
| **Annually (Oct)** | Re-run the annual backtest (§15); rebuild seasonal profile, booking windows and goals; **fee review** (§12) |

---

## 12. Fees, channels & net rate

**Net-rate check, per channel, before every plan goes live:**
- Net nightly = base × (1 + channel markup) × (1 − promotions/discounts) × (1 − host fee).
- Count each markup once, wherever it's set. Use the fees in your own Airbnb and Vrbo accounts — host fee structures change, so re-check them.
- Set a **net floor** per stay length — the lowest net nightly you'll accept. A channel that nets below it gets its markup fixed before anything else.
- Flag when a channel's realized ADR drops below the others' (e.g. one channel falling under another).

**Leak ledger, monthly:**
- Sum every promotion and discount from the OwnerRez charge lines, by name.
- Split intended (loyalty, weekly, friends & family) from discretionary (host-custom Airbnb promos, Vrbo OneKey and mobile, last-minute).
- Switch discretionary promotions off on peak and holiday dates. **Target: promotions under 2.5% of gross.**
- Last-minute depth: compare realized ADR on stays booked inside 7 days with everything else (target 75%+).

**Annual fee review:**
- Cleaning fee vs comps — the biggest drag on the total price a guest sees.
- Per-guest fees above set guest counts.
- Any damage/resort-style fee and its margin.

**Channel & tool hygiene:**
- Keep LOS rules in one place, and don't set a lower base on one channel.
- Pull raw bookings from OwnerRez and aggregate locally; exclude cancellations and owner blocks.
- Use the PriceLabs override list as the source of truth. **Overwrite, don't delete** overrides.

---

## 13. Shop your own house (what a guest sees before the calendar)

Quarterly, and before peak loads:
- Website "from" rates match the engine (live seasonal rates, not a static guide).
- The direct saving is shown beside the quote, and the direct offer is named and visible (a silent checkout discount rewards nobody).
- One property name and one review basis across the site, Airbnb and Vrbo.
- Listing copy matches the building (capacity, baths, beds).
- Read the first quote on each channel for ~10 date ranges.

---

## Considered and not adopted

Ideas reviewed and deliberately left out, so they don't get re-proposed:
- **1-night Fri/Sat orphans at a premium** — conflicts with the family-first rule (no 1-night weekend arrivals).
- **LOS discounts on the booking site, or a booking-site base set below the pricing tool's** — LOS stays in one place, and a lower channel base is what guests see if sync stalls.
- **A default extra-night upsell at a deep discount (~30%)** — offered case by case on orphan nights instead, inside the 10–20% gap range.

---

## 14. Change log entry (template)

```
Date:
Property / dates:
Setting: [floor | base | max | min stay | check-in rule | DOW | promo | markup]
From → To ($):
Evidence: [pace vs market, goal pace vs month target, pickup, booking-window position, comp behavior]
Lever (§15):
Step-back trigger / return to / review by:   (required for any cut)
QA (G6) passed: y/n      Setup verified (G7): date
Approved by:
Verified on:
```

---

## 15. Property goals (fill in per property)

Re-run once a year from your own booking ledger: trailing-12 baseline, open levers with dollar ranges and a first action, and a monthly target table.

**Property:** ________ · **Goal window:** ________ · **Annual goal (gross ex tax):** $______ (+$_____, +__%)

**Baseline:** trailing-12 gross $____ · occupancy __% · realized rent ADR $___ · RevPAR index vs comp set __×

| Lever | Year-1 $ | Range | First action (≤12 words) |
|---|---:|---|---|
| 1. | | | |
| 2. | | | |
| **Total** | | | |

**Scoreboard:**

| Measure | Trailing 12 | Target | Lever |
|---|---:|---:|---|
| e.g. Empty Sundays behind a booked Saturday | | | |
| e.g. Promotions as % of gross | | < 2.5% | |
| e.g. Holiday dates with stacked cuts | | 0 | |
| e.g. Inside-7-day ADR as % of other | | 75%+ | |
| e.g. Direct share of revenue | | | |
| Trailing-12 gross | | | All |

**Monthly targets and rate check:**

| Month | Target (gross) | Share | Rent target | Occupancy LY → next | Realized rent ADR LY | Rent ADR needed | Listed avg | Listed ÷ needed |
|---|---:|---:|---:|---|---:|---:|---:|---:|
| | | | | | | | | |

**How to fill it:**
- Monthly baseline = last year's revenue by stay month.
- Place each lever's dollars in the months it affects (peak rate → peak months; midweek and winter levers → those months; holiday fixes → holiday months; site/channel fixes by revenue share).
- Next year's occupancy = last year's plus any occupancy levers.
- Rent ADR needed = rent target ÷ (available nights × occupancy). Flag listed ÷ needed under ~1.15.

---

**In one sentence:** a premium-positioned, pacing-driven system with a written goal for every month, where rate is protected by sequenced levers — stay-length flexibility, algorithm headroom, owned-audience demand, value-adds — each firing on pre-committed trigger dates, every plan checked before it goes live, and every cut carrying a way back.
