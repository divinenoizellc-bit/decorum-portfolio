# E67 — Vehicle ownership + entering the car; driving blocked (diagnosed) — PARTIAL

**Status: ownership and entering VERIFIED; driving FAILED with a diagnosed cause.**

## 1. What was built
- **`UDecorumVehicleSubsystem`** (DecorumVehicles — previously an empty module): durable ownership journalled as `vehicle:owned:<id>`, restored at startup.
- **Key purchase now hands over the car.** The chapter 003 keys *are* the car keys: the vendor grants `ardent_sports_car` on a successful purchase.
- **`ADecorumCar`** — the car's place on the street. Prompt is `E   Drive the Ardent` when owned, `E   The Ardent (locked)` when not. Interacting spawns `/Game/Decorum/Vehicles/BP_ArdentSportsCar` and **possesses it**, putting the player behind the wheel.
- **`-DecorumCarWalk`** self-test + `Decorum.Vehicles.Ownership` automation test.

## 2. Proof — ownership is durable and the slice hands it over
```
[DecorumVehicles] restored owned vehicle=none
[DecorumCarWalk] owned vehicle is now ardent_sports_car.
[DecorumCar] spawned BP_ArdentSportsCar_C at V(X=-26188.01, Y=2846.09, Z=-229.11)
[DecorumCar] player took the wheel of BP_ArdentSportsCar_C_0.
[DecorumCarWalk] entered=1 newPawn=BP_ArdentSportsCar_C_0 isVehicle=1
```
And inside the real slice, at the purchase beat:
```
[DecorumVehicles] owned vehicle is now ardent_sports_car
[DecorumWalk] PURCHASE BEAT PASS
```

## 3. Driving failed — and the cause is specific
```
[DecorumCarWalk] throttle applied on BP_ArdentSportsCar_C_0
[DecorumCarWalk] diag: forwardSpeed=0.0 wheels=0 meshSimPhysics=0 z=-229.1
[DecorumCarWalk] moved 0 cm (start ... end ...)
[DecorumCarWalk] DRIVE FAIL
```
The retained `BP_ArdentSportsCar` has a `ChaosWheeledVehicleMovementComponent` but **no wheel setup at all** (`wheels=0`) and its mesh is **not simulating physics**. It is a display model with a movement-component shell, not a configured Chaos vehicle.

Fixing it means configuring wheel setups (wheel class, radius, bone names) and physics in the Blueprint — and **Blueprint/asset edits cannot be saved from this headless editor path** (E65 established `save_dirty_packages` and `save_current_level` both return False). So this requires either an editor session with saving, or building the vehicle in C++ with a wheel setup defined in code.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0   (new: Decorum.Vehicles.Ownership)
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS, vehicle granted at purchase
```

## 5. Next options for the drivable car
1. Define the Chaos vehicle **in C++** (`UChaosWheeledVehicleMovementComponent` subclass with explicit wheel setups on the skeleton's wheel bones) — code persists, no editor save needed.
2. Or configure the Blueprint in a real editor session, then verify with the same `-DecorumCarWalk` gate.

## Files
- `Source/DecorumVehicles/Public/DecorumVehicleSubsystem.h`, `Private/…cpp`
- `Source/Decorum/Public/DecorumCar.h`, `Private/DecorumCar.cpp`
- `Source/Decorum/Private/DecorumKeyVendor.cpp`, `DecorumPlayerCharacter.cpp`, `DecorumGameMode.cpp`
- `Source/DecorumEditorTools/Private/Tests/DecorumVehicleTest.cpp`
- `Tools/place_car_spot.py`
