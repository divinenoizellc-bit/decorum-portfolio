# E218 — The car drives: `-DecorumDriveTest` **PASS at 695.3 cm** — VERIFIED

**Status: VERIFIED. The player-facing capability "you can drive the Ardent" now has headless evidence: enter,
drive 695 cm, exit, feet back.**

## 1. The result
```
[DecorumCar] vehicle class=DecorumDrivePawn
[DecorumCar] DecorumDrivePawn_… resting at z=-264.1 (ground -359.1, half-height 90.0)
[DecorumCar] player took the wheel of DecorumDrivePawn_…
[DecorumDrive] clearest heading yaw=0 clearance=2000
[DecorumDrive] end=… distance=695.3 cm
[DecorumDrive] exit=1 onFoot=1 pa=DecorumPlayerCharacter_…
[DecorumDrive] DRIVE PASS distance=695.3 (min 200.0) exit=1 onFoot=1
```

## 2. The four defects that had to be fixed, in order
| # | defect | evidence | fix |
|---|---|---|---|
| 1 | Chaos vehicle could not engage a gear | 4 rounds, `gear=0` always, best 49.5 cm | **replaced with a kinematic pawn** (E217 decision) |
| 2 | `UFloatingPawnMovement` moved nothing | `distance=0.0 cm` with throttle held | the pawn translates itself with a **swept move** |
| 3 | the collision sphere sat **inside the road** | swept move blocked every tick while a centre trace reported 2000 cm of clearance | seated at `ground + half-height + 5` |
| 4 | the pawn spawned **inside `ADecorumCar`** | blocked by `DecorumCar_…` every tick | spawned **400 cm to the side** |

Only after all four were fixed did it move. Any one of them alone produced ~0 cm — which is exactly why each
earlier "fix" looked like it did nothing.

## 3. Regression check
```
SUITE   17/17
SLICE   RECEIVING PASS · 4× NPC BEAT PASS · PURCHASE PASS (money=300) · "Sequence complete."
```

## 4. What is proven, and what is not
**Proven:** ownership gate; spawn (with fallback); possess; **drive 695 cm**; exit returns feet; the slice still passes.
**Not proven:**
- **Player input mapping** — the harness calls `SetDriveInput` directly. `SetupPlayerInputComponent` binds
  `MoveForward`/`MoveRight`, but whether the Decorum player controller feeds those axes to a possessed non-character
  pawn is **untested**.
- **Collision realism** — the pawn reports glancing blocking hits while still travelling; it is not a physics car.
- **Visuals** — the shell mesh path (`/Game/Vehicles/SportsCar/SM_SportsCar`) was never confirmed to load.
- **Save/reload of a driven car** — untested.

## 5. Honest limits
- This is a **kinematic** car: no suspension, no wheel slip, no engine sound.
- The Chaos path remains broken and is documented as deferred, not fixed.
- The 200 cm threshold is a heuristic; 695 cm is well clear of it, but the distance is not a design target.
- One spawn location, one run at PASS (four failures before it).

## Files
- `Source/Decorum/Public/DecorumDrivePawn.h`, `Private/DecorumDrivePawn.cpp` (new)
- `Source/Decorum/Private/DecorumCar.cpp` — kinematic class, seating, 400 cm side offset
- `Source/Decorum/Private/DecorumGameMode.cpp` — drive harness, clear-heading search
