# E151 — Daymark raised out of the landscape: 0/25 → 23/25 clear — VERIFIED

**Status: VERIFIED end to end. One of the two uninhabitable venues is now inhabitable, with the door sweep and the story walk still passing.**

## 1. The measurement that chose the fix
Daymark scored `clear=0 blocked=25` at its floor of −319.1. Rather than guess an offset, the zone scan was run at four heights:

```
floor -319  (as built)   clear=0
floor -219  (+100)       clear=22
floor -119  (+200)       clear=23   ← chosen
floor  -19  (+300)       clear=10   (starts hitting structure above)
floor   81  (+400)       clear=10
```
The room is not badly placed horizontally — it is **buried under the terrain**, and 2 m is the depth of the hole.

## 2. What was changed
- `venue_specs.json`: Daymark `floor_z` **−319.1 → −119.1**, so any future placement lands correctly.
- `Tools/lift_venue.py`: lifts every actor belonging to a venue — shell (`Venue | Daymark | …`), older `Daymark | …` pieces, and street props (`DecorumStreet | Daymark | …`) — **29 actors moved +200 cm**, saved with `save_dirty_packages` (external actors do not live in the persistent level).
- Cast re-placed after a package-level cleanup, so nothing doubled: **22 placed, 35 unique**.

## 3. Verified in the packaged build
```
-DecorumZoneScan=Daymark -ScanFloorZ=-119    clear=23 blocked=2 of 25
-DecorumCastAudit                            tested=35 buried=9  (was 10 — the Daymark member cleared)
-DecorumPremisesWalk                         13/13 PASS  (the door still works after the move)
-DecorumAllCastWalk                          38/38 chapters · 83/83 scenes · PASS
SUITE                                        16/16
```

## 4. What remains
**Soundwell only** — still `clear=0/25` at its floor, six cast members inside `Ardent_Central_Spine_00_C007` / `Ardent_Central_Public_Apron_C007`. Unlike Daymark this is **not vertical**: the room is inside a city block, with a parked vehicle and its own lockers in the way. A lift would not help (heights above hit structure), so it needs a **lateral re-site** or a cutaway decision.

Three other cast remain flagged individually (Corey in an Ember Court table, D30's Delivery Driver in plaster, Blick-Text in apartment furniture) — small, local placements.

## 5. Honest limits
- The lift is a **translation of existing geometry**, so Daymark's storefront step now sits 2 m above the pavement; the door sweep passes, but whether the threshold looks right has not been reviewed visually.
- 23/25 is not 25/25; two sample points remain blocked.
- The chosen height came from a four-point probe, not a proper fit to the terrain surface.
- `lift_venue.py` matches by label prefix, so any Daymark actor with an unexpected label would have been left behind (29 were moved).

## Files
- `Content/World/venue_specs.json` — Daymark floor
- `Tools/lift_venue.py` — label-scoped vertical translation
- `requirements/_cast_cleanup.json` — cast packages regenerated
