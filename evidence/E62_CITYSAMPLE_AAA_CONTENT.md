# E62 — City Sample AAA content is already in the project; first use + AAA replacement plan

## 1. Discovery
The project already contains free Epic **City Sample** modules that were never used:
| Folder | Assets |
|---|---|
| `Content/CitySampleCrowd` | **1,433** uassets (`BP_CrowdCharacter`, data assets, maps) |
| `Content/CitySampleVehicles` | **1,185** uassets (7 vehicle blueprints + body/wheel meshes + materials) |

This is genuine AAA content (Matrix Awakens assets) sitting in the project all along. **City Sample Buildings** is the module that is *not* present — that is the free pack to claim from Fab.

## 2. First use: parked cars
Five vehicles spawned **from their full blueprints** (body + wheels, authored materials):
`vehicle02_Car · vehicle05_Car · vehicle07_Car · vehicle01_Van · vehicle06_Car`

### The gate caught a real problem
First placement (kerb line, y −2330) failed the premises sweep:
```
PREMISES ENTRANCE FAIL (StationShop_Main_Door_R007)   ← car in the door approach
```
Moving them to the parking lane (y −2790) still failed, because the **destroy step could not see the old actors** — they live in unloaded World Partition cells, so `get_all_level_actors()` returned none of them (`removed previous -> 0`). The fix was the descriptor route (`get_actor_descs` → `load_actors` → `destroy_actor`), which found **10** parked-car actors and deleted them, after which the cars were re-placed clear of every 250 cm door-approach corridor (x 3600–5000 and −3400/−4100).

**Proof:** with the final placement all four doors pass:
```
PREMISES ENTRANCE PASS (Bank_Main_Door_R007)
PREMISES ENTRANCE PASS (Cafe_Main_Door_R004)
PREMISES ENTRANCE PASS (StationShop_Main_Door_R007)
PREMISES ENTRANCE PASS (Stone_Workshop_Door_R007)
```
And the isolation test was explicit: removing the cars restored 4/4 PASS, proving they were the cause.

## 3. AAA replacement plan (delegated, written, not yet exercised)
Two files were produced by a delegated agent and are committed:
- `requirements/AAA_REPLACEMENT_PLAN.md` — 620-line P0–P9 plan: baseline freeze → owner claim/download → import/adopt → pilot (Filling Station Shop) → Bank/Café/Apartment → Workshop last → kit continuity → palette → lighting/grade → cleanup. It is built on measured facts: pads, footprints, absolute ground Z, door world positions for all five shells; a 98-actor inventory (69 cubes, 60 deletable, 29 protected); and the constraints each gate imposes (110/240 cm door slot, 110×250×400 approach corridor, 350 cm interact trace, the E53 700 cm roof probe, 150/200 cm neighbour gaps).
- `Tools/fab_replace_shells.py` — 797-line replacement harness, **dry-run by default**, mapping-driven, positions each shell by its own door point onto the preserved door actor, classifies pieces by mesh path and class before deleting, protects the E61 lift/bed mechanics, and is idempotent.

**Honest status:** the tool has only been exercised against a stubbed `unreal` module (33 assertions). It has **not** run in the editor. Its `MAPPING` block is intentionally empty until assets are claimed.

## 4. What the owner needs to claim (free)
1. **City Sample Buildings** (Epic, free) — the missing module; would give AAA building shells.
2. Any free modular urban kit that matches the authored D30 palette (masonry, dark metal, timber, glazing).
3. Megascans surfaces via Quixel Bridge (already installed) for the paving/masonry.

## 5. Remaining placeholders
Bank · Cafe · Filling Station · Apartment · Workshop shells and their furniture are still procedural cubes; NPCs are still blockouts (City Sample Crowd could replace them, but it needs a skeletal/animation pass that has not started).

## Files
- `Tools/place_parked_cars.py`, `Tools/cleanup_parked_cars.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — view 12
- `requirements/AAA_REPLACEMENT_PLAN.md`, `Tools/fab_replace_shells.py`
- Shot: `requirements/shots/Bank_cars.png`
