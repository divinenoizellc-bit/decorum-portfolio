# E120 — Headless nav bake cannot work; reverted to dynamic; pathing restored — VERIFIED (fix), bake abandoned

**Status: the regression is fixed by reverting. Baking navigation headlessly is not possible with the APIs here, and I proved why.**

## 1. Why the bake produced an empty navmesh
`UNavigationSystemV1::Build()` only *requests* a build. Polling `IsNavigationBuildInProgress()` after the request:
```
[DecorumNavBake] navigation build requested
[DecorumNavBake] build settled after 0 tick(s), still building: 0
```
`0 ticks` — the build **never started**. The map was then saved with an empty navmesh, which is exactly why the packaged path probe failed inside D30 (E119). Any number of cells streamed in beforehand makes no difference: nothing gets rasterised.

## 2. The revert
Added `SetNavigationGeneration(Map, Mode)` to the editor library (reflection again, since the property is protected) and set the map's RecastNavMesh from **Static (0)** back to **Dynamic (2)**:
```
[DecorumNavBake] generation -> 2 (written=1, saved=1)
[DecorumNavRevert] after: 2
```
Packaged verification:
```
[DecorumNav] Path found: points=2 length=417.6 cm      (was: Path query failed inside the D30 venue)
[DecorumAllCast] 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 3. What this costs, measured
| Build | pathing | start-up worst frame |
|---|---|---|
| E118–E119 (static, empty navmesh) | ❌ broken in venues | 50.96 ms |
| **Now (dynamic)** | ✅ works | **170.27 ms** |
| Original (before any of this) | ✅ works | 380.34 ms |

So the current build keeps correct pathing and is still roughly **2.2× better at start-up** than before this work — but the 51 ms figure belonged to a build that could not path inside venues and must not be quoted as the shipping number.

## 4. What a real bake would take
- The editor's **Build → Build Paths** (a GUI action), or
- A World Partition navigation builder commandlet that ticks the world to completion, or
- A cook-time nav generation setting for World Partition maps.
None of these is available through the headless Python/C++ surface used here.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
PATH QUERY       succeeds inside D30
NAV BUILD LOG    no missing-data warnings
```

## Files
- `Source/DecorumEditorTools/Private/DecorumNavBakeLibrary.cpp` — `SetNavigationGeneration`, build-completion polling
- `Tools/bake_navigation.py` — venue cell sweep (kept; still useful **if** a GUI bake is ever automated)
- `Tools/revert_navigation_static.py`
- `Content/Decorum/World/L_Ardent_Metropolitan.umap` — generation Dynamic
