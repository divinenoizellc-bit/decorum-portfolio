# E117 — Packaged build rebuilds navigation at load (1.44 s) and fails the crowd manager — DIAGNOSED, NOT FIXED

**Status: findings verified; no fix landed this round.** Records three defects found while chasing the 380 ms first-draw stall, and the attempts that did **not** work.

## 1. Navigation is rebuilt at every packaged start
```
LogNavigation: Warning: SpawnMissingNavigationData: No saved navigation data found for 'Default'
LogNavigationDataBuild: RebuildAll building NavData
LogNavigationDataBuild: FRecastNavMeshGenerator::ProcessTileTasksAndGetUpdatedTiles build time: 1.44s
```
So the shipped game spends **1.44 s** rebuilding a navmesh at load, every launch. The level does contain navigation bounds — six of them:
```
NavMeshBoundsVolume :: D30 Ice | Meridian Bank | Corner Cafe | Filling Station Shop
                      | Apartment | Stone Workshop      + RecastNavMesh-Default
```

## 2. The crowd manager cannot find nav data
```
LogCrowdFollowing: Warning: Unable to find RecastNavMesh instance while trying to create UCrowdManager instance
```
A real warning in a shipped build; it appears even though the RecastNavMesh actor exists in the level.

## 3. What I tried, and what happened
| Attempt | Result |
|---|---|
| `NavigationSystemV1.build()` | **AttributeError** — no such Python method in this build |
| `LevelEditorSubsystem.save_current_level()` | returned **False** |
| `EditorLoadingAndSavingUtils.save_map(world, MAP)` | returned **False** |
| `save_dirty_packages(True, True)` | returned **True**, but `L_Ardent_Metropolitan.umap` timestamp **unchanged** (still hours old) |
| Console `RebuildNavigation` / `NavSystem.RebuildAll` | **no output**, map still clean |
| Python property probe on the RecastNavMesh actor | `runtime_generation`, `b_save_on_runtime_build` **not exposed** |
| Config scan for Navigation/Recast overrides | **none present** |

Conclusion: the navmesh in this project is treated as runtime/transient data and never becomes a dirty package, so nothing saves it. A rebuild is not enough — the **generation mode must change** or the bake must go through the editor's Build menu (which marks nav data dirty and serialises it).

## 4. Why this matters
- 1.44 s added to every launch, on top of the 1.7 s map load.
- Crowd manager failure means any future crowd/avoidance behaviour is dead on arrival in a packaged build.
- It is invisible in the editor, where nav is always present.

## 5. Not fixed — next steps that need editor GUI or a config change
1. Set navigation to **static** generation (Project Settings → Navigation Mesh, or the RecastNavMesh actor), then run the editor's **Build → Build Paths** and save the map. Expected outcome: `SpawnMissingNavigationData` disappears and the 1.44 s load-time build goes away.
2. Re-verify the crowd manager warning after a baked navmesh exists.
3. Re-measure start-up with `-DecorumPerfStartup` to see how much of the 380 ms stall was nav-adjacent work.

## 6. Regression check after all attempts
```
SUITE            16/16
PACKAGED ALLCAST chapters=38/38 · scenes=83/83 · ALL CAST PASS
```
Nothing was broken by the attempts (the level was never modified).

## Files
- `Tools/bake_navigation.py` — the bake attempt (kept as a record; currently ineffective)
- `Tools/probe_nav.py`, `Tools/probe_nav2.py` — navigation probes
