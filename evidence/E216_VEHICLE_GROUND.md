# E216 — The car hovers ~1 m above the road; dropping it down is not sufficient — PARTIAL

**Status: PARTIAL. One concrete defect found and measured (the car floats above the ground, wheels never
contact), one remedy tested (forced drop), and the symptom persists — so the transmission, not just the spawn
height, is involved.**

## 1. New measurement — the car does not touch the ground
```
[DecorumDrive] under: hit=1 actor=StaticMeshActor_… z=-359.1 (vehicle z=-256.6)
[DecorumDrive] ahead: hit=0 actor=none
```
- ground under the car: **z = −359.1**
- vehicle: **z = −256.6**
→ **~102 cm of air under the car.** It spawned at ground + 80 (z=−279.1) and *rose* 22 cm during the settle.
With wheels ~35 cm in radius, they never reached the road, so no torque could ever be transmitted. **That is why
every previous attempt moved ~20–30 cm.**

## 2. The remedy tested — force it onto the surface
```
[DecorumDrive] dropping car from z=-264.5 to z=-319.1 (ground -359.1)
[DecorumDrive] wheels=4 forwardSpeed=-0.04
[DecorumDrive] end=… distance=17.3 cm speed=12.9
[DecorumDrive] DRIVE FAIL distance=17.3 (min 200.0)
```
Dropped to ground + 40 cm, the car rose back to −306.8 (12 cm up) and **still travelled only 17.3 cm**.

## 3. What that leaves
The gearbox **still reads 0** in every run, including after `SetTargetGear(1, true)` and after holding the real
`W` key through the possessed controller. Wheels exist (4), nothing blocks ahead, nothing overlaps, and the car
is now on the ground — so the remaining suspect is the **transmission**: gear never engages, so throttle produces
no drive torque. Two sub-suspects:
1. **Handbrake / neutral lock** persisting each tick despite `SetHandbrakeInput(false)`.
2. **`bUseAutomaticGears`** interacting with `SetTargetGear` in this context.

## 4. Verified state of the feature
| part | state |
|---|---|
| ownership gate | works |
| spawn with fallback class | works (the configured City Sample car is genuinely absent) |
| possess / exit | works |
| **wheels on ground** | **fails by default — 102 cm of air** |
| **drive** | **fails — 17.3 cm after forcing contact** |

## 5. Honest limits
- The drop used a single trace point; a slope could make one corner touch while others hang.
- Gear numbering was read through `GetCurrentGear()` only.
- `speed=12.9` at the end with 17.3 cm of travel is inconsistent with steady motion — likely a settle wobble, not
  driving, and should not be read as partial success.
- Still no visual inspection; all evidence is logs.
- **"Vehicles as gameplay" is not achieved.**

## 6. Next tests
1. Log **per-frame** gear, handbrake state and forward speed for one second of throttle to see what resets.
2. Force `SetUseAutomaticGears(false)` then `SetTargetGear(1, true)` and re-test.
3. Fix the **spawn height itself** in `ADecorumCar` (spawn at ground + small offset instead of +80) so the bug is
   gone for players, not just for the harness.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — trace diagnostics, forced drop
