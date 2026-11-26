# E24 — Player position persistence ("free roam + save/reload") — **VERIFIED**

**Status: VERIFIED** — the player's world position survives a process restart and is restored on load.

## Mechanism
- The save store grew one meta row (`player_state`) holding `x|y|z|yaw`, replaced in place:
  `FDecorumSaveStore::SavePlayerState` / `LoadPlayerState` (single statement, `INSERT OR REPLACE`).
- `UDecorumCoreSubsystem` exposes both through the same single-writer surface.
- The game mode restores the position 1.5 s after start (when not in the scripted walk-through) and autosaves every 5 s.

## Proof — store round trip (automation, real SQLite file)
```
Decorum.Save.PlayerStateRoundTrip → Test Completed. Result={Success}
**** TEST COMPLETE. EXIT CODE: 0 ****
Openened database .../Saved/SaveGames/Decorum_qa_playerstate.sqlite
```
Asserts: no saved position before writing · saves and restores x/y/z/yaw within 0.01 · overwrite replaces rather than appends · QA file cleaned up after the run.

## Proof — in-game across two processes
**RUN A (walkthrough, autosaves while playing):**
```
[Decorum] Player state saved at (-22364.0, 793.9, -225.0) yaw 171.2
[Decorum] Player state saved at (-22773.1, 857.6, -225.0) yaw -8.8
RECEIVING BEAT PASS
PURCHASE BEAT PASS
```
**RUN B (plain game, no scripted movement):**
```
[DecorumPlayerState] restored (-22773.1, 857.6, -225.0) yaw -8.8
```
The restored values are **identical** to run A's last save — position and facing survived the restart.

## What this completes and what it does not
- **Completes:** the M2 "free roam + save/reload" pair — the player moves freely on the streamed world, and their place in it persists.
- **Does not yet cover:** saving while inside an unloaded world-partition cell (restore assumes the cell can stream), multi-slot saves, and position restoration on a different map.

## Files
- `Source/DecorumCore/Public/DecorumSaveStore.h`, `Private/DecorumSaveStore.cpp` — `player_state` meta row
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h`, `Private/DecorumCoreSubsystem.cpp` — Core wrappers
- `Source/Decorum/Private/DecorumGameMode.cpp` — restore timer + 5 s autosave
- `Source/DecorumEditorTools/Private/Tests/DecorumPlayerStateTest.cpp`
