# E18 — Navigation over the D30 venue (M2)

**Status: VERIFIED** — nav data builds and a real path query succeeds inside the D30 venue.

## What was set up
1. **Nav bounds volume** placed over the venue envelope: `D30 Ice | nav bounds`, tag `DECORUM_D30_NAV_R001`. Measured full coverage ≈ 3,173 × 3,027 × 800 cm at the venue center (world −23,602.4, 925.8, −319.1), yaw −98.84°. The default volume brush was measured first (114.2 × 114.2 × 100 cm half-extents) and the scale derived from that — not assumed.
2. **Runtime nav probe** in `ADecorumGameMode`: 4 seconds after `StartPlay`, it queries a path between two points on the D30 floor route (computed from the construction index: local (−600, −850) → (−600, 800)).

## Proof (game log, headless `-game`)
```
LogNavigation: Warning: SpawnMissingNavigationData: No saved navigation data found for 'Default'
  in level 'PersistentLevel'. Spawning and rebuilding at runtime to recover
LogNavigationDataBuild: RebuildAll building NavData: Name Default class /Script/NavigationSystem.RecastNavMesh agent radius 35.0.
FRecastNavMeshGenerator::ProcessTileTasksAndGetUpdatedTiles build time: 1.56s
[DecorumNav] Path found: points=10 length=6589.3 cm
```
- Nav data was **spawned and rebuilt at runtime** (no saved nav data existed in the map).
- The path query returned a valid path: **10 points, 6,589.3 cm** for two points ~1,698 cm apart — routing through the venue geometry as expected.
- Pawn spawned, slice started, **0 errors**.

Raw: `requirements\_d30_nav_volume.json`.

## Honest notes
- **Nav is rebuilt at runtime every session** because the map ships no saved nav data. Acceptable for the slice; before shipping, nav data must be baked (or runtime generation made an explicit, measured decision).
- The path proof confirms *connectivity*, not pedestrian density or door traversal timing — later measurements.
- The nav agent radius is the engine default 35 cm.

## Next: E19 — slice walk-through test
Spawn at the D30 door, open it, walk into the receiving/retail floor, and prove the traversal with evidence (position delta + door state + no errors).
