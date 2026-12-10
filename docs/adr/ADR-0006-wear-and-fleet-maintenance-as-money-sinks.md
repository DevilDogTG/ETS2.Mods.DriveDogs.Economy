# ADR-0006: Truck wear and fleet maintenance as money sinks

**Date:** 2026-12-07
**Status:** accepted
**Deciders:** DevilDogTG (v1.5.0)

## Context
A long-running company piles up money faster than it can spend it. In the maintainer's save (game
days 214-230, 519 hired drivers) the fleet earned 41.27 €/km in revenue and paid 29.39 in wages,
2.51 in maintenance and 1.47 in fuel: a net of 7.89 €/km over about 9.8M km, roughly €4.5M a day.
Up to v1.4.0 routine truck wear was deliberately gentle (cabin 2e-7, chassis 1e-7, engine 4e-8,
transmission 3e-7 per km), a few cents per km of repair, and driver economics were vanilla.

Reading that save also showed how wear reaches hired drivers. All 519 AI trucks had fixable
cabin, chassis, engine, transmission and wheel wear of exactly 0, after 100,000 to 1.4M km each;
only the player's own truck had fixable wear. Permanent engine/transmission wear does build on AI
trucks (median 2.3%, max 18%), and vanilla mails the player when a driver's truck "needs total
restoration" (`mail.drv_wear`), after which the driver idles and can quit. The restoration
threshold is not in any def. Tyre defs carry only `wet_grip` and `roll_resistance`: no def links
tyre wear to grip, so tyre wear is a cost only.

## Options Considered

### Option A: Raise truck wear only
- **Pros:** One file; the player sees the cost at every service.
- **Cons:** Fixable wear never reaches hired drivers, so it does nothing to the fleet, which is
  where the money comes from.

### Option B: Raise `driver_maintenance_cost` only
- **Pros:** Every hired driver pays it every km; predictable; shows in the driver's profit.
- **Cons:** Leaves the player's own truck nearly free to run.

### Option C: Both, sized separately
- **Pros:** Each lever hits the part of the economy it actually reaches.
- **Cons:** Two values to playtest at once.

## Decision
Option C, with the maintainer's values.
- `damage_data.sii` fixable wear: cabin 4e-6 (20x v1.4), chassis 2e-6 (20x v1.4), engine and
  transmission 4e-6 (2x vanilla), wheels 2e-6 (vanilla). That is 40/20/40/40% per 100,000 km.
- Permanent wear: engine and transmission 4e-7 (2x vanilla); wheels 2e-5 (vanilla); cabin and
  chassis stay 0. Permanent wear is the part that also ages hired drivers' trucks.
- Trailer wear is unchanged, so the ADR-0003 pairing with the Cargo Market premium holds. Both
  Freight and Cargo Market use the player's own truck, so the premium's margin is unaffected.
- `economy_data.sii` `driver_maintenance_cost: (3.2, 5.4)`, vanilla (1.8, 3.0) scaled 1.78x with
  its ratio kept. Measured maintenance of ~2.51 €/km becomes ~4.48, taking fleet net from ~7.89 to
  ~5.9 €/km: about -25%, the maintainer's target.

## Consequences
**Easier:** The fleet's income has a lever that scales with it; the player's own truck has a
running cost that grows with distance.
**Harder:** Quick Jobs (company truck, no wear bill) become relatively more attractive. A
low-skill driver on cheap routes may net close to nothing.
**Follow-up:** The -25% assumes wages don't move with maintenance. Read a later save's
`profit_log_entry` totals to measure the real fleet net per km, and note the repair bill per
1,000 km on the player's truck. Adjust either lever with a stated reason.

**Update (v1.5.1, 2026-12-09):** The first playtest (game day 231, 798k fleet km) measured
fleet maintenance at 3.86 €/km, not the predicted ~4.48, so fleet net fell about 17% at baseline
revenue. Wages stayed at 71% of revenue, so they don't follow maintenance. The player's truck
wore as set (~1.16x nominal per odometer km on every part). The maintainer then raised every lever:
`driver_maintenance_cost` to (3.7, 6.3) (1.16x more, aiming at ~4.5 €/km and -25%); fixable
truck wear 5x (cabin/engine/transmission 2e-5, chassis 1e-5: about 2% per 1,000 km); permanent
engine/transmission wear 10x (4e-6, 40% per 100,000 km) and new permanent cabin/chassis wear 3e-6
(30% per 100,000 km). Wheels and trailers unchanged. Permanent wear now drives total restorations
for the player and for hired drivers' trucks (which take permanent wear at roughly a third of the
nominal rate per odometer km); the restoration threshold is still unknown, so watch for
"needs total restoration" mails and idle drivers.

**Update (v1.5.2, 2026-12-10):** After a short v1.5.1 test session the maintainer lowered fixable
chassis, engine and transmission wear to 5e-6 (0.5% per 1,000 km; engine/transmission 2.5x
vanilla). Cabin fixable wear (2e-5), all permanent wear and driver maintenance are unchanged.
