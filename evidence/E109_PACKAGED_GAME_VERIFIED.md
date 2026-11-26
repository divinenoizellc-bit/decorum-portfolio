# E109 — The packaged game is verified: slice 6/6, all 83 scenes, saves durable — VERIFIED

**Status: VERIFIED in the packaged build.** Not the editor — the cooked, staged, paked build in `Packaged\Windows`.

## 1. Repackage was fast once the cache was warm
First package: ~50 min (cold shader cache). Repackage after the save fix: **~3 min**, `AutomationTool exiting with ExitCode=0`.

## 2. Save fix confirmed in the package
```
LogSQLiteDatabase: Opened database 'C:/Users/psand/Desktop/DECORUM/Game/Decorum/
    Packaged/Windows/Decorum/Saved/SaveGames/Decorum_player.sqlite'
LogTemp: [Decorum] Save store ready: …/Packaged/Windows/Decorum/Saved/SaveGames/…
Decorum_player.sqlite   32768 B    (on disk)
```
Before the fix this same build logged `Save store unavailable — running in-memory only`.

## 3. Content verified inside the package
```
[DecorumAllCast] missing scenes=0
[DecorumAllCast] chapters with scenes=38 complete=38 totalScenes=83
[DecorumAllCast] ALL CAST PASS
```
No fatal errors, no assertion failures.

## 4. The M2 slice verified inside the package
Ran the packaged exe with `-DecorumWalkthrough`:
```
BEAT PASS ×6        (RECEIVING · NPC ×4 · PURCHASE)
Save store ready …  Decorum_player.sqlite 20480 B
```
So the four-block slice — receiving station, the manifest, the NPC chain and the First Keys purchase — works in a shipped-style build, not just in the editor.

## 5. What this proves for M5
| Item | Evidence |
|---|---|
| A1 packaged build cooks/stages | exit code 0, staged tree, 320 MB exe |
| A2 story content ships | `Story/*.json` staged as Non-UFS, 7 files |
| A3 packaged game starts + loads story | map load 0.97 s, 83 scenes, 34 cast |
| A4 save durability | SQLite opened at an absolute path, file on disk |
| A5 no missing assets at runtime | NPC lines resolve in the package |
| A6 crash-free | all-cast walk and slice ran with zero fatal errors |
| A9 rights provenance | authored content + documented City Sample usage |

## 6. Still open in M5
- **Gamepad bindings** — `DefaultInput.ini` has pad axes but no pad action bindings; interact is keyboard-only.
- **HUD text externalisation** — HUD strings are still literals.
- **Frame-time baseline** — not measured yet.
- **Console certification (PS/Xbox)** — blocked: no dev kits or platform SDKs on this machine.
- The premises sweep has not been run inside the package yet (editor-only so far).

## Files
- `Source/DecorumCore/Private/DecorumSaveStore.cpp` — absolute save directory
- `Tools/verify_package.ps1` — exe / Story JSON / launch verification
- Packaged output: `Game/Decorum/Packaged/Windows/` (git-ignored)
