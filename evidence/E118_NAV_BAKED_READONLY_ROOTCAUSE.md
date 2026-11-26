# E118 — Read-only map was the root cause; nav baked; start-up 380 ms → 51 ms — VERIFIED

**Status: VERIFIED.** The nav mesh is now baked into the level. The load-time rebuild is gone, and the start-up stall fell by an order of magnitude.

## 1. The root cause of every failed save
```
L_Ardent_Metropolitan.umap   attributes: ReadOnly, Archive, Compressed
```
The level file was **read-only on disk**. That is why E117's attempts behaved so strangely: `save_current_level()` and `save_map()` returned False, and `save_dirty_packages()` returned True while the `.umap` timestamp never moved. Nothing was wrong with the save APIs — they had a read-only target.

**2234 files under `Content/` are read-only.** This is systemic, and it will silently block any future save of any asset.

## 2. The fix
1. Cleared `ReadOnly` on the map.
2. Added `UDecorumNavBakeLibrary` (editor module) because Python cannot set `RuntimeGeneration` or call `UNavigationSystemV1::Build()`. `RuntimeGeneration` is protected with no accessor, so it is read/written **through reflection** by property name, then `Build()` runs and the map is saved.
```
[DecorumNavBake] runtime generation set to static on RecastNavMesh_…-Default
[DecorumNavBake] navigation build requested
[DecorumNavBake] save level -> 1        (was 0 while read-only)
umap saved: 04:58:09                    (was 22nd Nov 15:21)
```

## 3. Effect on the packaged build
| Before | After |
|---|---|
| `SpawnMissingNavigationData` every launch | **gone** |
| `RebuildAll building NavData` | **gone** |
| `ProcessTileTasksAndGetUpdatedTiles build time: 1.44s` | **gone** |
| start-up worst frame **380.34 ms** | **50.96 ms** |

The 1.44 s load-time navmesh build and the 380 ms first-frame stall were the same problem seen twice: navigation being rebuilt at runtime because it was never saved.

## 4. Remaining
```
LogCrowdFollowing: Warning: Unable to find RecastNavMesh instance while trying to create UCrowdManager
```
Still present. Crowd/avoidance cannot initialise; this needs its own investigation (it may be a startup-ordering issue independent of the saved navmesh).

Also worth noting: with the stall now at 51 ms, the E116 warm-up curtain hides far less than it used to — it may be reducible to a shorter time or removed, which is a follow-up decision rather than a defect.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
NAV              0 rebuild lines in the packaged log (was 2 + 1.44 s)
```

## Files
- `Source/DecorumEditorTools/Public/DecorumNavBakeLibrary.h`, `Private/DecorumNavBakeLibrary.cpp`
- `Tools/bake_navigation.py` — drives the library
- `Content/Decorum/World/L_Ardent_Metropolitan.umap` — read-only cleared, navmesh saved
