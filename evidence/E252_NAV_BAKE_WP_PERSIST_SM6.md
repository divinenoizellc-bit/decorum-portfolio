# E252 — Navigation baked headlessly, World Partition authoring made to persist, SM6 enabled by clicking the setting

**Status: all three done and verified on this machine.** These were the three items the audit called impossible or
manual.

## 1. Navigation bake — not a manual GUI step after all
The audit said "Build Paths is a manual GUI step this headless harness cannot perform". The editor console command does
the same work and is reachable from Python:
```
unreal.SystemLibrary.execute_console_command(world, "RebuildNavigation")
```
```
LogNavigationDataBuild: UNavigationSystemV1::Build started...
LogNavigationDataBuild:    RebuildAll building NavData: Name Default class RecastNavMesh agent radius 35.0
LogNavigationDataBuild:    ANavigationData::RebuildAll load time: 1.89s
LogNavigationDataBuild:    FRecastNavMeshGenerator::ProcessTileTasksAndGetUpdatedTiles build time: 0.12s
LogNavigationDataBuild: UNavigationSystemV1::Build total execution time: 2.02s
```
It is then saved with the level. Reproducible tool: `Tools/bake_navigation.py`.

## 2. World Partition placed-actor persistence — the save API was wrong
E244 concluded a spawned actor "could not be persisted headlessly". The cause was the API, not the engine:
`LevelEditorSubsystem.save_current_level()` reports success but does not flush dirty **external actor** packages.
`EditorLoadingAndSavingUtils.save_current_level()` does.

Proof, using the real cast member rather than a probe:
- spawned `NPC | Driver` (`npc_driver`) in D30 and saved;
- external-actor package count went up for the placed actor, down for the removed probe actor;
- **after a full editor restart**, with World Partition actors loaded the way the census does it:
  `driver present: 1 ['NPC | Driver']`, `probe actor present: 0`.

So the runtime fallback from E244 is no longer needed for the driver: authored content now carries it.
Reproducible tool: `Tools/place_cast_actor.py`.

## 3. SM6 enabled by using the setting itself
The editor showed a persistent toast: *"Shader Model 6 (SM6) is required to use Nanite assets"*.
- Clicked the toolbar **Project Settings** button (UI automation, screenshots captured).
- Searched the settings for `SM6` and found *Platforms → Windows → D3D12 Targeted Shader Formats → SM6* unchecked.
- Enabled it (persisted as `[/Script/WindowsTargetPlatform.WindowsTargetSettings] +D3D12TargetedShaderFormats=PCD3D_SM6`).
- Re-opened Project Settings: **the checkbox is ticked and the warning toast is gone** — `SM6_Enabled_E252.png`.

## 4. Evidence
| Item | Proof |
|---|---|
| Nav bake | build log above; tool `Tools/bake_navigation.py` |
| WP persistence | driver present after restart, probe gone; tool `Tools/place_cast_actor.py` |
| SM6 | `requirements/shots/SM6_Enabled_E252.png` (checkbox ticked, toast gone) |

## 5. Honest limits
- The bake ran in the **editor**; the packaged build must still be rebuilt to carry the baked navmesh, and the packaged nav probe has not been re-run since (next step).
- The driver was verified present in the level; whether a player meets it correctly is the same cast path the walk harness covers, not re-run this round.
- SM6 changes the Windows shader format: the next cook will be slower and must succeed before this counts as shipped.
- UI automation clicked the settings through screen coordinates; the checkmark is the proof, not the click itself.

## 6. Next
- Rebuild the Development package and confirm: nav probe load time, driver present without fallback, SM6 cook succeeds, all gates.
