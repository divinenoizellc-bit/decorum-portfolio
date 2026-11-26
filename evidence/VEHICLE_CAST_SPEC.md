# DECORUM — Vehicle Cast Specification (v0.1)

**Canon:** REV004 names the first car **the Dunley Merit** — "an ordinary four-door sedan," used, at Stone Auto's lot (SCN_003_06 FIRST KEYS). Zero real-world car brands appear in the screenplay. All vehicles in Ardent are fictional marques with fictional badging. Blueprint rule: commission/re-dress fictional bodies; never ship real trademarks.

## 1. The Dunley Merit (hero car — first purchase)
| Item | Spec |
|---|---|
| Class | Ordinary used four-door sedan (compact/mid-size), ~2010s-era design language |
| Silhouette | Plain three-box sedan; conservative proportions; no aggressive styling |
| Condition state (as bought) | Used — dust-coated, sun-faded paint (any color but silver/sand reads most "ordinary"), swirl marks, chipped front bumper, worn tires |
| Interior | Basic cloth seats, analog-ish cluster, worn steering wheel, working AC, small console |
| Trim variants | "Merit" base sedan; possible later used upgrade sedan (SCN_011_02 compares a newer used sedan) |
| Gameplay | Chaos vehicle rig: steering/suspension/wheels; door hinge anims; entry/exit from both sides with capsule clearance (fix legacy 260 cm-right/90 cm-up exit bug); owner/title/loan linked by stable vehicle ID |
| Sound | Small-engine idle/rev, door thunk, tire scrub — mundane, not aspirational |

## 2. Fictional marque roster (city traffic + lot inventory)
| Marque | Niche | Body families | Notes |
|---|---|---|---|
| **Dunley** | budget/ordinary | Merit sedan | hero car brand |
| **Vale** | compact/economy | hatchback, small sedan | common student/worker car |
| **Orsten** | family SUV | 2-row SUV, 3-row SUV | suburban traffic staple |
| **Kade** | work/pickup | half-ton pickup, work van | construction/freight districts |
| **Lorne** | premium | large sedan, coupe | Old Town/Palisade presence |
| **Halden** | retrofit/older | 1990s sedan, boxy wagon | dust-coated curb-lot inventory |
All badging/emblems are fictional original art; no real marque silhouettes copied. Vehicle families count from **distinct bodies**, not paint instances.

## 3. Technical requirements (per vehicle)
- Chaos Vehicles rig: mass, suspension geometry, braking, steering ratios; believable weight transfer.
- Wheels: correct offsets (legacy known faults: pickup wheel offsets, overturned fleet vehicles — verify per vehicle).
- Entry/exit: swept capsule clearance both sides, blocked-door fallback, curbside parking test.
- Signals/headlights/brake lights functional and visible at night.
- LOD chain: LOD0–LOD3 with interior visible only near; far traffic = pooled representation.
- Damage/wear: dust, sun-fade, dents; NO full destruction system (nonviolent design).
- One stable vehicle ID per car: title, lien, parking, insurance records hang off it (Economy owns the record, Vehicles owns the body).
- Traffic behaviours: lane following, yields at crossings, stop-signal discipline, parking reservations, no double-ownership between pooled traffic and full Chaos possession.

## 4. Asset sourcing
- **Body bases:** City Sample Vehicles (Fab listing) as cleared reference/rig source where licensed; re-dress bodies to fictional silhouettes + badging.
- **Dunley Merit:** commission/re-model the sedan body in Blender from locked proportions; reuse proven wheel/suspension rig data.
- **Interior props:** shared budget-sedan interior kit (seat/console/door card) reused across Vale/Dunley/Halden.
- **Avoid:** any asset whose license forbids console redistribution or mod-kit inclusion.

## 5. Acceptance (M2)
First Keys loop passes only when: the car starts, drives with normal controls, signals and lights work, parks curbside, both doors clear, the sale issues exactly one title + keys, and the car survives save/quit/reload with the same ID and lien.
