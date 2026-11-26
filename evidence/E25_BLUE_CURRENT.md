# E25 — Blue Current Electronics assembled (second premises) — **VERIFIED**

**Status: VERIFIED** — the venue exists in the world, its public entrance opens and admits the player, and its receiving door is gated staff-only.

## What was assembled
From `Sources/World/Blue_Current_R001/Building_Index.json` (origin −22686.79, 7462.79, −408.32 cm; yaw −98.84°):
- **8 building meshes** — concrete, plaster, masonry, charcoal, glass, wood, light, plus `charcoal_GlassDoors` (the storefront piece the job list omits)
- **4 ceiling rect lights** — 14,000 lm, 150×28 cm, 1,200 cm radius, 4,100 K
- **2 signs** — BLUE CURRENT and ELECTRONICS
- **3 doors** — the two authored probes (public + receiving) plus the corrected public door

## The finding that mattered
The authored public probe runs across local (0, −150)→(0, 300). A **capsule scan of the full frontage at 25 cm steps** showed the frontage is **blocked at 81 of 97 positions**; the only passable span is **local x ≈ 50–75**. The door placed at the probe midpoint (x=0) sat behind solid geometry — the walk stopped at **−165.8 cm** and the interact verb correctly refused through the glass. Moving the door to the actual gap fixed it.

## Proof — public entrance walk
```
closed attempt passed=-42.0 cm   doorOpen=0
chosen=DecorumDoor at 71 cm      → interact=1 doorOpen=1
after open passed=865.5 cm
BLUE CURRENT ENTRANCE PASS
```
The player walks **8.6 m** into the store through the opened door; the closed door blocks first.

## Proof — persistence (asset registry)
| Class | Before | After | Δ |
|---|---:|---:|---:|
| StaticMeshActor | 493 | **501** | +8 |
| RectLight | 40 | **44** | +4 |
| TextRenderActor | 4 | **6** | +2 |
| DecorumDoor | 2 | **5** | +3 |
| **Total packages** | 886 | **904** | **+18** |

17 of the 18 new packages contain `Blue Current` labels (read from bytes).

## Proof — probe scan
```
BlueCurrent_PUBLIC: BLOCKED (blocker=none)      ← our closed door (UBoxComponent) at the position
BlueCurrent_RECEIVING: BLOCKED (blocker=none)   ← our closed staff door at the position
```

## Honest debt
- The frontage opening is **narrow** (passable band ~50–75 cm at capsule width) — a real design constraint to widen or model properly.
- The receiving door is `StaffOnly`; its refusal path is not yet exercised in-game.
- Old doors remain in the map (the probe doors at x=0 and the D30 front door) — world-partition actor packages cannot be deleted headlessly; they must be cleaned in a streaming editor session.
- The Blue Current **fitout** (8 interior meshes: tables, screens, service counter) and **site** (parking ground, markings, fixtures) are not placed yet — shell only.

## Files
- `Tools/place_blue_current.py`, `Tools/set_blue_current_collision.py`, `Tools/place_blue_current_public_door.py`, `Tools/make_glass_doors_decorative.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumBlueWalk`, frontage scan, door-probe checks
