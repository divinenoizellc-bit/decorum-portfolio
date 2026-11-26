# E108 — The packaged build runs; two shipping bugs found by running it — VERIFIED (run) / fix pending repackage

**Status: the package builds, starts, loads the map and finds its story. Two shipping-only bugs were found; one is fixed, one needs a repackage to verify.**

## 1. Package succeeded
`BuildCookRun -build -cook -stage -pak -archive` finished with **`AutomationTool exiting with ExitCode=0`** after ~50 minutes of cooking (1899 packages; the last 30 stalled for a long time on shader permutations of the vehicle paint / translucency materials).

Staged tree:
```
Packaged/Windows/Decorum.exe              (launcher, 0.2 MB)
Packaged/Windows/Decorum/Binaries/Win64/Decorum.exe   (320 MB)
Content/Story/screenplay_rev004.json      319 487 B   ✓ shipped
Content/Story/casting.json                  7 379 B   ✓ shipped
(+ story.json, sets.json, locations.json, ardent_district_layout.json, city_road_index.json)
```

## 2. It starts and finds its content
```
LogInit: Display: Starting Game.
LogLoad: LoadMap: /Game/Decorum/World/L_Ardent_Metropolitan      (0.97 s)
LogTemp: [DecorumScreenplay] parsed 83 scene(s), 83 scene(s) with dialogue
LogDecorumCasting: [DecorumCasting] loaded 34 cast member(s), 69 scene(s) from casting.json.
[DecorumNpc] npc_smoke using 5 screenplay line(s) from SCN_003_01
```
No fatal errors. The `Story` Non-UFS staging rule (E107) is doing its job — without it this build would have had no dialogue at all.

## 3. The walk arms inside the package
```
[DecorumAllCast] armed with 58 NPC(s)
[DecorumAllCast] smoke first scene talk=1
```
Note **58 NPCs**, versus 36 when the same walk runs in the editor: the packaged level loads every World Partition cell, while the editor walk only sees what is streamed in. That is a useful discovery on its own — the editor number under-reports the cast.

## 4. Shipping bug found by the package: saves would not work
```
LogSQLiteDatabase: Warning: Failed to open database
  '../../../Decorum/Saved/SaveGames/Decorum_player.sqlite': disk I/O error
LogTemp: Error: [Decorum] Save store unavailable — running in-memory only. No durable state.
```
`FPaths::ProjectSavedDir()` returns a **relative** path in a packaged build
(`../../../Decorum/Saved/`). The store's `MakeDirectory` call therefore created `SaveGames`
relative to the *process working directory*, and SQLite then failed to open the database.
A retail player would lose every save.

**Fix applied:** `FPaths::ConvertRelativePathToFull(FPaths::ProjectSavedDir() / "SaveGames")`.
Editor suite re-verified: **14/14**. The packaged behaviour needs a **repackage** to confirm — not claimed yet.

## 5. State
```
SUITE   14/14 · EXIT CODE 0        (after the save-path fix)
PACKAGE builds + starts + loads story content   ✓ verified
PACKAGE saves                                   ✗ bug found, fix unverified in package
```

## 6. Next
1. Repackage with the save fix (~50 min cook).
2. Run the all-cast walk **inside the package** and require `ALL CAST PASS` there.
3. Then continue M5: gamepad bindings, HUD text externalisation, frame-time baseline.

## Files
- `Source/DecorumCore/Private/DecorumSaveStore.cpp` — absolute save directory
- `Config/DefaultGame.ini` — Story staged as Non-UFS (E107)
- `Source/Decorum/Private/DecorumCar.cpp`, `DecorumGameMode.cpp` — `WITH_EDITOR` guards (E107)
- `Tools/verify_package.ps1` — exe/story/launch verification
