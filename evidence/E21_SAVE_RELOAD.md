# E21 — In-slice save / reload — **PASS**

**Status: PASS.** Durable state survives a full process restart and is restored into the world.

## Mechanism
1. Signing the manifest writes a durable command through `UDecorumCoreSubsystem::Execute`
   (`recv:D30_Receiving_Desk:sign:12`) — committed in one SQLite transaction at
   `Saved/SaveGames/Decorum_player.sqlite`.
2. On the next session, when the receiving station is found, the game mode asks Core
   `HasCommand(...)`; if the signature exists, the station is restored **without re-signing**.

## Proof — two separate game processes
| | RUN A (database deleted first) | RUN B (existing save) |
|---|---|---|
| Journal state at the station | `savedSignature=0 revision=0` | `savedSignature=1 revision=1` |
| Signing | `[Decorum] Receiving manifest signed at D30_Receiving_Desk (count=12)` | **none** — `interact=0` |
| Beat result | `interact=1 signed=1 doorPhasePassed=1` → **PASS** | `interact=0 signed=1 doorPhasePassed=1` → **PASS** |
| Database | created `Decorum_player.sqlite` (20,480 B) | read back, revision 1 |

The distinguishing evidence is `interact=0` in RUN B: the manifest was signed **before the
session existed**, and the beat still passes because the signature was restored from disk.

## What this proves and what it does not
- **Proves:** the durable command path writes; the journal reloads; world state is reconstructed
  from the journal; the interaction surface reports the restored state; revision advances (0 → 1).
- **Does not yet prove:** multi-command histories under contention, save-file migration, corrupted-journal
  recovery beyond the `.prev` generation, and save/load of the *player's* position/inventory (not implemented).

## Files / evidence
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h` — `HasCommand`, `GetStorePath`
- `Source/Decorum/Public/DecorumReceivingStation.h` — `RestoreSigned`
- `Source/Decorum/Private/DecorumGameMode.cpp` — restore step inside the walk-through
- This document + live game logs for both runs
