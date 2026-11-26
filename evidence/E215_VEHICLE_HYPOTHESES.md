# E215 — Driving still fails, but three hypotheses are eliminated by measurement — PARTIAL

**Status: PARTIAL. The Ardent can be entered, exited, spawned correctly with 4 wheels, and is not jammed — yet it
moves 25–36 cm instead of driving. Each hypothesis below was tested alone and recorded.**

## 1. The measurements
Every run: `enter=1`, `wheels=4`, `overlaps=0`, `gear=0`, `forwardSpeed≈2.2`, distance 18.6 / 22.6 / 25.8 /
28.8 / 31.7 / 36.2 cm across six runs.

## 2. Hypotheses eliminated
| # | hypothesis | test | result |
|---|---|---|---|
| 1 | **Gearbox** needs a gear | `SetTargetGear(1, true)` before throttle | **no change** — `gear=0` afterwards, 18.6 cm |
| 2 | **Headless `-NullRHI` physics** is the problem | same build, **windowed** run | **no change** — 31.7 cm windowed vs 25.8 headless, so headless is not the artefact |
| 3 | **Jammed in street dressing** | `GetOverlappingActors` on the vehicle | **0 actors** — nothing overlapping |
| 4 | **Poking the component is not enough** | drive via the possessed controller's real `W` key (`InputKey`) so the vehicle's own input handling runs | **no change** — 28.8 cm |

Wheels exist (`GetNumWheels()=4`), so the vehicle is structurally set up — this is not a missing-mesh problem.

## 3. The clue left standing
The vehicle's **Z rises 35–45 cm** during every attempt while its horizontal travel stays under 40 cm. A car that
climbs while going nowhere is being pushed up by something underneath or ahead — despite reporting **zero
overlapping actors** (which only counts overlaps, not blocking contacts).

## 4. Next tests, in order
1. **Per-wheel ground flags** — `IsWheelOnGround`/wheel state for all four; if none are grounded, forces go nowhere.
2. **Spawn 200 cm above ground on a known-flat stretch** and let it drop, to remove slope/curb contact entirely.
3. **Sweep trace under and ahead** of the car and log blocking hits by name (overlaps miss blocking contacts).
4. **Check the template BP's input** — `BP_VehicleAdvSportsCar` may expect a specific controller/input mapping
   that the Decorum player controller does not provide.

## 5. What *is* proven and can be relied on
- Ownership gate works.
- The car spawns with a fallback class when the configured one is missing (and the configured one **was** missing —
  that finding alone explains the original "not drivable" note).
- Possession on interact works.
- Exit returns the player's feet (`exit=1 onFoot=1`) every time.

## 6. Honest limits
- Six runs, one spawn location, all on the same street.
- The 200 cm threshold is a heuristic.
- No visual inspection of where the car ends up.
- **"Vehicles as gameplay" is not achieved.**

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` (`RunDriveTestStep`: settle, gear, key input, wheel/overlap diagnostics)
- `Source/Decorum/Private/DecorumCar.cpp` (fallback class, spot-marker collision off)
