# E36 — D30 furnishing attempt + a real regression — **REGRESSION OPEN, NOT CLAIMED**

**Status: the D30 slice loop is RED.** This round attempted furnishing and found a siting regression that must be fixed before anything else is claimed.

## What was done
1. **Placed 22 authored D30 fixtures** from the never-placed fixture sets (counter, clothing, seating, accessories, folded garments, window merchandise, planting, lighting) at the D30 frame; 16 `retained_*` duplicates of existing building pieces were skipped; exact collision applied to all 22.

## What broke — and the actual cause
The D30 slice loop now fails at the **door phase**:
```
drive ... passed=-94.0 cm  (pawn stopped 94 cm before the rear door)
probe sweep blocked by: StaticMeshActor ... Cube at (-22191.63, 1212.40, ...)
Interact result=0 → RECEIVING BEAT FAIL
```
That Cube is the **Meridian Bank** (built last round at pad local (−500, 1500)). Its footprint spans D30's local x −1000…0, which crosses the **rear-door approach corridor** at x ≈ −60, y ≈ 1850–2100. The bank was built across the only D30 entrance.

The fixtures are **not** the cause — but they are now in the world and also cannot be removed headlessly.

## Two cleanup approaches tested, both rejected
1. **World-partition descriptors** — `WorldPartitionBlueprintLibrary.get_actor_descs()` exposes the full map inventory (**1,182 actors with labels, paths, GUIDs**). `EditorActorSubsystem.get_actor_reference(path)` returns **None** for unstreamed actors; there is no Python loader for them. → Cleanup needs an engine-side (C++) loader using the World Partition GUID API.
2. **Deleting an actor's package file** — deleted one fixture `.uasset`; the map still loads, but the **descriptor persists (1,182 → 1,182, fixtures 25 → 25)**. That leaves a dangling reference, not a deletion. → Rejected as unsafe; one fixture package was deleted during the test (a dangling descriptor now exists and is documented here).

## What this proves about the toolchain
- The full map inventory **is** readable headlessly (labels/paths/GUIDs) — this is the map to base a real cleanup utility on.
- Cleanup cannot be done through Python or the filesystem; it needs a C++ editor utility that streams actors by GUID, destroys them, and saves the package.
- Until then, **every new actor is permanent**. Siting must be verified against all existing approaches *before* building.

## Next (in order)
1. Write the C++ cleanup utility (load actors by GUID via World Partition, destroy, save) and clear the duplicate/buried debt.
2. Add **approach-exclusion constraints** to the siting scan (D30 rear corridor, Blue Current frontage, Stone bay) so premises can never be built over an entrance again.
3. Relocate the Block B premises to compliant pads; then re-verify: D30 slice loop (receiving → dialogue → purchase) **and** the four premises entrances, in one round with both green.

## Files
- `Tools/place_d30_fixtures.py`, `Tools/set_fixture_collision.py` (22 fixtures placed, collision set)
- `Tools/probe_worldpartition.py`, `Tools/probe_wp_actors.py`, `Tools/probe_wp_load.py`, `Tools/probe_pkg_delete.py` (capability probes)
