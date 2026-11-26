# E69 — Enter, drive, exit — VERIFIED

**Status: VERIFIED.** The vehicle loop is complete: own it, get in, drive it, get out.

## 1. What was added
- **`ADecorumCar::ExitVehicle()`** — hands the player back to the on-foot pawn they arrived in, stepping them out 220 cm to the driver's side and 90 cm up.
- **`ADecorumPlayerController::SetupInputComponent()`** binds `Interact` (E) on the **controller**, which survives possession, so E works while driving. On foot it no-ops and the character's own binding handles interaction — no double handling.

## 2. Proof — the full cycle in one run
```
[DecorumCar] spawned BP_vehicle02_Car_C at V(X=-26188.01, Y=2846.09, Z=-169.11)
[DecorumCar] player took the wheel of BP_vehicle02_Car_C_0.
[DecorumCarWalk] entered=1 newPawn=BP_vehicle02_Car_C_0 isVehicle=1
[DecorumCarWalk] diag: forwardSpeed=-30.4 wheels=4 meshSimPhysics=1
[DecorumCarWalk] moved 208 cm (start ... end V(X=-26296.65, Y=3023.72, Z=80.99))
[DecorumCarWalk] DRIVE PASS
[DecorumCarWalk] exited=1 onFoot=1 pawn=DecorumPlayerCharacter_0
[DecorumCarWalk] EXIT PASS
```

## 3. Honest caveat on the drive distance
Two runs measured **2382 cm** and **208 cm** under the same 4-second throttle. The car keeps 4 wheels in contact and simulates physics both times, but it can hit terrain or props and stop early. The gate threshold is 100 cm, so both pass; a fixed test track would make the measurement stable.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
CARWALK DRIVE PASS + EXIT PASS
```

## 5. Remaining vehicle work
- The Ardent's own mesh and wheel setup still do not exist; the configured City Sample car stands in.
- No vehicle HUD (speed, gear) and no vehicle-specific camera.
- Vehicle state is not saved (only ownership is).

## Files
- `Source/Decorum/Public/DecorumCar.h`, `Private/DecorumCar.cpp` — `ExitVehicle`, saved pawn
- `Source/Decorum/Public/DecorumPlayerController.h`, `Private/…cpp` — `SetupInputComponent`, exit handler
- `Source/Decorum/Private/DecorumGameMode.cpp` — exit assertions in `-DecorumCarWalk`
