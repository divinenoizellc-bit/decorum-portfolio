# E214 — M3 starts: the Ardent can be entered and exited, but **cannot yet be driven** — PARTIAL

**Status: PARTIAL. A real capability is proven (enter/exit), and a real blocker is proven (no forward motion).
The claim "vehicles as gameplay" is NOT achieved and is not claimed.**

## 1. What the evidence report said
*"vehicles as gameplay (the Ardent sports car exists but is not drivable)"*. This round turned that sentence
into measured facts.

## 2. What was built
`-DecorumDriveTest`, a three-step headless harness:
1. grant ownership, `ADecorumCar::Interact()` — take the wheel;
2. wait 2.0 s for the physics body to settle, then apply full throttle;
3. after 3.5 s, stop, measure displacement, `ExitVehicle()`, and report PASS/FAIL.

## 3. What it proved — two things
**Finding 1: the configured vehicle did not exist.**
```
[DecorumCar] vehicle class missing: /Game/CitySampleVehicles/vehicle02_Car/BP_vehicle02_Car.BP_vehicle02_Car_C
[DecorumDrive] DRIVE FAIL enter
```
The City Sample car the code pointed at is not in this project's content. A fallback to the engine's vehicle
template (`BP_VehicleAdvSportsCar`) was added, and then:
```
[DecorumCar] fallback vehicle class=BP_VehicleAdvSportsCar_C
[DecorumCar] spawned BP_VehicleAdvSportsCar_C at V(X=-26188.01, Y=2846.09, Z=-279.11)
[DecorumCar] player took the wheel of BP_VehicleAdvSportsCar_C_2147481645
[DecorumDrive] enter=1
```
**Finding 2: it does not drive.** After disabling the parking-spot marker's collision (a solid invisible block
that the car spawned inside) and giving it settle time:
```
[DecorumDrive] throttle applied after settle
[DecorumDrive] end=V(X=-26210.59, Y=2847.79, Z=-279.71) distance=22.6 cm speed=1.7
[DecorumDrive] exit=1 onFoot=1 pawn=DecorumPlayerCharacter_2147482374
[DecorumDrive] DRIVE FAIL distance=22.6 (min 200.0) exit=1 onFoot=1
```
**22.6 cm in 3.5 s.** The car nudges, then stops.

## 4. What that means
| part | state |
|---|---|
| ownership gate | **works** |
| spawn a drivable class (with fallback) | **works** |
| possess on interact | **works** |
| **exit and get feet back** | **works** (`exit=1 onFoot=1`) |
| **drive forward** | **FAILS** — 22.6 cm |

So "enter and exit the car" is real; "drive the car" is not.

## 5. Leading causes, in order worth testing
1. **Gearbox** — Chaos vehicle may need `SetTargetGear(1, true)` before throttle produces torque.
2. **Headless physics with `-NullRHI`** — worth one windowed run to rule out.
3. **Ground/obstruction at the spawn point** — the street location may have the car partly inside props; a flat
   test pad would isolate it.
4. **Wheel setup** — the template car's wheels may need to be initialised after spawn.

## 6. Honest limits
- The 200 cm threshold is a heuristic, not a design target.
- The harness applies input directly to the movement component, bypassing player input mapping — so this does
  **not** prove a player could drive it with WASD either.
- One spawn location was used.
- No screenshot or visual confirmation; this is entirely log evidence.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` (`RunDriveTestStep`), `Public/DecorumGameMode.h`
- `Source/Decorum/Private/DecorumCar.cpp` (fallback class, spot-marker collision)
