# E219 — Player input drives the car, and ownership survives a reload — VERIFIED

**Status: VERIFIED. The two gaps E218 recorded are both closed: the car is driven by real key events through the
possessed controller (not by a direct API call), and a reload restores ownership and lets the player drive again.**

## 1. Gap 1 — player input, not a harness shortcut
E218 noted the harness called `SetDriveInput` directly, so "the player can drive" was unproven. A new
`-DecorumDriveInputOnly` mode suppresses the direct call and presses **`W` through the possessed
`APlayerController`** instead, relying on the project's configured axis mapping
(`+AxisMappings=(AxisName="MoveForward",…,Key=W)` in `DefaultInput.ini`) and the pawn's
`SetupPlayerInputComponent` binding:
```
[DecorumDrive] end=… distance=695.3 cm
[DecorumDrive] DRIVE PASS distance=695.3 (min 200.0) exit=1 onFoot=1
```
**Identical distance to the direct-call run (695.3 cm)**, so the key → axis → possessed-pawn → drive path works.

## 2. Gap 2 — a reload keeps the car
A second run in a **fresh process** with the save preserved:
```
[DecorumEconomy]   restored money=500 items=0 grants=0
[DecorumVehicles]  restored owned vehicle=ardent_sports_car
[DecorumPersistence] restored scenes=0 money=500 at (-25549.0, 1228.7, -231.2)
[DecorumDrive]     enter=1 vehicle=DecorumDrivePawn_…
[DecorumDrive]     DRIVE PASS distance=695.3 (min 200.0) exit=1 onFoot=1
```
Ownership is journalled, the player position comes back, the car can be entered again, and it drives again.

## 3. What this does and does not prove
**Proven** — for the first time:
- a player key press moves the car (695.3 cm)
- exiting returns the player's feet
- ownership, money and position survive a process restart
- the car can be re-entered and re-driven after that restart

**Still not proven:**
- **Visuals** — the shell mesh path was never confirmed to load, and no screenshot exists of the car.
- **Collision quality** — 695 cm with repeated glancing "blocked by" lines; it is not a physics car.
- **Steering** — `D`/`A` route to `MoveRight` but steering was never exercised (the harness drives straight).
- **Save of the car's own position** — the drive pawn is respawned on Interact, so its position is not persisted;
  only ownership is.
- **Chaos physics** — still broken, still deferred.

## 4. Honest limits
- The kinematic car has no suspension, wheel slip or engine sound.
- 695.3 cm is one straight run from one spawn point; the distance is not a design target.
- The `-DecorumDriveInputOnly` path uses synthetic key events, which is what a controller ultimately produces, but
  it is not a human pressing a physical key on a running windowed build.
- The player-position restore (`-25549, 1228, -231`) was read from the log, not compared against a screenshot.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumDriveInputOnly`
- `Source/Decorum/Private/DecorumDrivePawn.cpp` — axis bindings, swept translation
