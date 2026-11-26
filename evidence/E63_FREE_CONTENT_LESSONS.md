# E63 — Free City Sample content: what worked, what failed, what was removed

**Status: documented failure + restored green gates.** Two attempts to use the free City Sample content produced negative results; both are recorded rather than hidden, and the world is back to a verified state.

## 1. Crowd characters (MetaHuman) — pilot failed as a visual upgrade
What was built: `ADecorumNpc` gained an optional `CrowdBody` (SkeletalMeshComponent) that loads `/Game/CitySampleCrowd/Character/Male/NormalWeight/Meshes/m_tal_nrw_base` and plays `MTN_N_Idle`.

What happened:
- First build **crashed the editor**: `Fatal error … Obj.cpp:201 — No object initializer found during construction`. Cause: `CreateDefaultSubobject` had been inserted into `BuildHumanoidBody()` (called at BeginPlay) instead of the constructor. Fixed by moving it to `ADecorumNpc::ADecorumNpc()`.
- After the fix it loads and animates: `[DecorumNpc] npc_smoke crowd body + idle animation`.
- **But it renders as a dark mannequin** — the crowd system assembles MetaHuman characters at runtime (clothes meshes, face mesh, material instances, grooms). Loading the base body alone gives anatomy with no clothes, no face, no materials: visibly *worse* than the blockout.

Decision: the pilot is **disabled by default** (`bUseCrowdVisual = false`). A crowd visual needs the full assembly pass (body + clothing + face + materials + anim BP), which is a dedicated piece of work, not a one-line swap.

## 2. Parked vehicles — unstable in this level, removed
What was built: five vehicles spawned **from their full blueprints** (`BP_vehicle02_Car`, …), first at the kerb, then in the parking lane.

What went wrong, in order:
1. Kerb placement blocked `StationShop_Main_Door_R007` → sweep failed. Cars must stay clear of the 110 × 250 door corridor.
2. Deleting the old actors found **0** of them — they live in unloaded World Partition cells. Fixed by the descriptor route (`get_actor_descs → load_actors → destroy`), which found 10.
3. Re-placing still failed: **a first-generation car survived every destroy** and sat 105 cm from the station door.
4. `set_actor_location` + save on that car **did not persist** either — the probe still found it at the door after a save.
5. Deleting its `.uasset` package with the editor closed finally removed it.

Decision: all five vehicles were removed (packages deleted, `parked car descs=0`). **Blueprint vehicle actors do not survive this level's World Partition actor lifecycle.** If cars are wanted, they should be placed as **static meshes** (the pattern that works reliably: `Tools/place_district_assets.py`), not as vehicle blueprints.

## 3. Gates after cleanup
```
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 4. What this means for the free-pack plan
- **City Sample Buildings** (the module that is still missing) remains the key free claim — building mesh placement is the same static-actor pattern that already works.
- **City Sample Crowd** needs its assembly pass before it can replace blockout NPCs.
- **City Sample Vehicles** should be used as static meshes only.

## Files
- `Source/Decorum/Public/DecorumNpc.h`, `Private/DecorumNpc.cpp` — optional crowd body (disabled)
- `Tools/place_parked_cars.py`, `Tools/cleanup_parked_cars.py`, `Tools/relocate_cars_clear_of_doors.py`, `Tools/export_car_targets.py`, `Tools/probe_station_door.py`
- Shot: `requirements/shots/Smoke_crowd.png` (the mannequin result)
