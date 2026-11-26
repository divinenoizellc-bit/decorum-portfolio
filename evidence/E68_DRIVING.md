# E68 — The car drives — VERIFIED

**Status: VERIFIED.** The player can own the car, get in, and drive it. Proven by measured movement, not by code inspection.

## 1. Why the first attempt failed
`BP_ArdentSportsCar` — the retained Ardent car — is an **empty shell**: its SkeletalMeshComponent has **no mesh assigned**, there are **no wheel setups**, and its mesh does not simulate physics. It cannot drive, at all.

`diag: forwardSpeed=0.0 wheels=0 meshSimPhysics=0` — that was the diagnosis in E67, and this round confirmed the asset itself is hollow.

## 2. What drives instead
The **City Sample vehicle** (`BP_vehicle02_Car`) is a fully configured Chaos vehicle: 4 wheels, simulating mesh, working movement component. `ADecorumCar` now spawns it (with `AlwaysSpawn` and a small lift so it never fails on overlap), possesses it, and the player drives.

The Ardent remains the story's car and the ownership target (`ardent_sports_car`); the configured vehicle is the stand-in until the Ardent gets a mesh and wheel setup.

## 3. Proof — measured driving
```
[DecorumCar] vehicle class=BP_vehicle02_Car_C
[DecorumCar] spawned BP_vehicle02_Car_C at V(X=-26188.01, Y=2846.09, Z=-169.11)
[DecorumCar] player took the wheel of BP_vehicle02_Car_C_0.
[DecorumCarWalk] entered=1 newPawn=BP_vehicle02_Car_C_0 isVehicle=1
[DecorumCarWalk] diag: forwardSpeed=110.9 wheels=4 meshSimPhysics=1
[DecorumCarWalk] moved 2382 cm (start V(X=-26188.01, Y=2846.09, Z=-169.11) end V(X=-24803.62, Y=907.87, Z=-316.64))
[DecorumCarWalk] DRIVE PASS
```
**2382 cm in four seconds under throttle**, four wheels with contact, simulating mesh.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
CARWALK DRIVE PASS
```

## 5. Remaining
- The Ardent's own art (mesh + wheel setup) is missing; the story car wears a City Sample body for now.
- No exit-vehicle control yet: the player can get in, but not get out.
- No vehicle-to-player camera handoff beyond possession.

## Files
- `Source/Decorum/Public/DecorumCar.h`, `Private/DecorumCar.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumCarWalk` with throttle + distance measurement
- `Tools/place_car_spot.py`
