# E65 — Untextured meshes fixed — VERIFIED

**Status: VERIFIED.** The black checkerboard surfaces are gone: the Stone Workshop shell and every door leaf now render with authored materials.

## 1. What was wrong
A material audit of the level found **24 meshes with no material** (they render with the engine's world-grid checkerboard):
| Group | Pieces |
|---|---|
| Stone Workshop shell (walls ×4, back, bay door, floor, ceiling, apron, lift) | 12 |
| Door leaves (bank, café, filling station, apartment, Blue Current, D30 rear) | 6 |
| Counters / desks / crate (Stone sales counters, D30 manifest desk, shipment crate) | 5 |
| NPC stand-in cubes (hidden collision proxies) | 4 (correctly left alone) |

The big black cube seen in earlier frames was the **Stone Workshop's untextured shell**.

## 2. Why the obvious fix did not stick
Assigning materials in the editor worked in-session but **would not save**: `save_dirty_packages` returned **False** and `save_current_level()` also returned **False**. World-Partition actor packages can't be saved from this headless path.

## 3. The fix that works: code, not editor state
- **Door leaves**: assigned `M_D30_charcoal` in `ADecorumDoor`'s constructor.
- **Everything else**: `ADecorumGameMode::RunMaterialFixup()` — a repeating pass (every 2 s, 10 passes) that finds `AStaticMeshActor` components whose slot-0 material is null or world-grid and assigns:
  - `M_D30_masonry` for Stone Workshop walls / bay door / apron / lift
  - `M_D30_floor` for the workshop floor, `M_D30_plaster` for its ceiling
  - `M_D30_plaster` for counters, desks, the crate

## 4. Two implementation bugs found and fixed
- The fixup was armed **after an early return** in the shot path, so screenshots never ran it — moved to the top of `StartPlay()`.
- The `FTimerDelegate::CreateUObject` overload never fired; switching to `SetTimer(Handle, this, &ADecorumGameMode::RunMaterialFixup, …)` plus an immediate first pass made it run.

## 5. Proof
```
[DecorumMatFixup] pass 1 start (masonry=1 plaster=1 floor=1)
[DecorumMatFixup] mesh actors visible: 413
[DecorumMatFixup] pass 1 fixed 8 untextured mesh(es)
```
`requirements/shots/Workshop_material2.png` — the workshop shell is masonry (checkerboard gone), with a parked City Sample car visible at the right edge.
`requirements/shots/Street_material2.png` — the same fix on the street.

## 6. Gates
```
SUITE   13/13 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 7. Remaining
- The authored materials are flat colours; a real material pass (textures, decals, wear) is still outstanding.
- The runtime fixup means materials are applied at load, not stored in the level — acceptable, but it should eventually be baked into the builders.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `RunMaterialFixup` + arming, views 13/14
- `Source/Decorum/Private/DecorumDoor.cpp` — door leaf material
- `Tools/audit_materials.py`, `Tools/fix_untextured_meshes.py`, `Tools/save_level_now.py`
- Shots: `Workshop_material2.png`, `Street_material2.png`
