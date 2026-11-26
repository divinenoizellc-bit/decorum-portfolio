# DECORUM — Player & Game Loop Verification (M2 step 2)

**Status:** ✅ **PASS** — both gates green (2026-11-22 19:36–19:38 UTC).

## Gate 1 — Player rig (automation test)
```
Found 1 automation test: Decorum.Player.SpawnAndRig
Test Started.  Name={SpawnAndRig} Path={Decorum.Player.SpawnAndRig}
Test Completed. Result={Success}
**** TEST COMPLETE. EXIT CODE: 0 ****
```
Assertions verified: pawn spawns · camera boom exists · follow camera exists and is attached to the boom · boom length 350 · boom follows pawn control rotation · capsule half-height 92 / radius 34 · movement component present · walk speed 380 · orients to movement.

## Gate 2 — Game loop in the real world (headless `-game`)
```
LogLoad: Game class is 'DecorumGameMode'
LogTemp: [Decorum] Player pawn spawned: DecorumPlayerCharacter_0 at V(Z=-237.51)
LogTemp: [Decorum] Slice started in the Ardent metropolitan world.
```
The project's C++ game mode starts in a **Game world** on `L_Ardent_Metropolitan`, spawns Jabari's pawn, and begins play. This is the first time the retained map has booted as a playable game on the new C++ foundation.

## Fixes made during this gate
| Finding | Fix |
|---|---|
| WorldBLD content references failed while the plugin was disabled (materials `M_D30_plaster`, `M_Wayne_plaster` → `/WorldBLD/AssetLibrary/Textures/*`) — the map load aborted before play | **WorldBLD plugin enabled** in the uproject (authoring/runtime content resolves; module DLLs already built) |
| Python probe for a WorldSettings game-mode override ran (load/save path works) but found the override not exposed there | Logged; the dead Blueprint reference is handled in the content pass below |

## Remaining dangling content references (M2 content pass — do not block play)
Three purged assets are still referenced by retained content:
1. `BP_DecorumGameMode` — map dependency (WorldSettings-era override)
2. `BP_DecorumPlayerController` — referenced by `BP_StoneServiceLift`
3. `BP_ArdentSportsCar` — referenced by `BP_StoneServiceLift` / vehicle interaction content
Resolution plan: re-point these Blueprints to the new C++ classes (`ADecorumPlayerCharacter`, `ADecorumGameMode`, a fresh player controller) or reconstruct the missing BP equivalents; the Stone lift BP must be repaired to compile against the current class set. **Tracked as M2 content-pass work.**

## Shipping note (unchanged policy)
WorldBLD's runtime modules are Win64-only. They are acceptable for Windows authoring and Windows builds, but the shipping cook must exclude them (bake outputs, remove vendor runtime) before any console target — blueprint DEC-038 stands.
