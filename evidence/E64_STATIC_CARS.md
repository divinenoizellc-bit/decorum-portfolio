# E64 — Parked cars as static meshes: the approach that works — VERIFIED

**Status: VERIFIED.** Five City Sample vehicles are parked on the frontage as **static mesh actors**, corridor-checked before placement, with all gates green.

## 1. Why static meshes
E63 established that **Blueprint vehicle actors do not survive this level's World Partition lifecycle**: destroys did not persist, a first-generation car survived every cleanup, `set_actor_location` + save did not stick, and only deleting the `.uasset` package removed it. Static mesh actors behave normally (the pattern already proven for trees, benches and site paving).

## 2. What was placed
| Car | Mesh |
|---|---|
| vehicle02 | `SM_vehCar_vehicle02_LOD` |
| vehicle05 | `SM_vehCar_vehicle05_LOD` |
| vehicle07 | `SM_All_Trans_vehCar_vehicle07` (no `_LOD` variant exists) |
| vehicle01 | `SM_vehVan_vehicle01_LOD` |
| vehicle06 | `SM_vehCar_vehicle06_LOD` |

All tagged `DECORUM_PARKED_STATIC_R001`, in `DECORUM/World/Street/Parked`, on the local-lane line (frame y −2790), at ground z −309, saved (`placed=5 save=True`).

## 3. Corridor check built into the placer
The placer refuses any slot within **700 cm** of a door centre, because the premises sweep drives a 110 × 250 corridor through each door. A separate probe then re-measures at 400 cm:

```
[CorridorProbe] blockers=0
```

## 4. Gates with the cars in place
```
SWEEP   Bank_Main_Door_R007 · Cafe_Main_Door_R004 · StationShop_Main_Door_R007 · Stone_Workshop_Door_R007 → PASS ×4
SUITE   13/13 · EXIT CODE 0
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Known defects recorded, not hidden
- **Camera framing for car screenshots is poor**: view 13 ended up inside a street-clutter box; the cars are only legible at distance in view 13's first framing. The functional evidence (corridor probe + sweep) is the real proof.
- **Street clutter has untextured boxes** — one frame shows a large black checkerboard cube (a street-dressing box with no material). This is a genuine visual defect to fix.

## Files
- `Tools/place_static_cars.py` (corridor-aware placer)
- `Tools/probe_car_corridors.py` (independent verification)
- `Source/Decorum/Private/DecorumGameMode.cpp` — view 13
- Shots: `Cars_static_lane.png`, `Cars_static_lane2.png`, `Bank_frontage_static_cars.png`
