# E70 — Drive-off beat implemented; earlier driving claim CORRECTED

**Status: beat implemented and correct; vehicle locomotion is NOT reliable — correction recorded.**

## 1. Correction of E68 / E69
I reported `DRIVE PASS` (2382 cm) in E68 and `DRIVE PASS` + `EXIT PASS` (208 cm) in E69. Both measurements were real. **They are not reproducible.**

Repeated runs of the same `-DecorumCarWalk` at the same spot, same build:
| Run | Distance under a 4 s throttle | Verdict |
|---|---|---|
| earlier | 2382 cm | PASS |
| earlier | 208 cm | PASS |
| earlier | 514 cm | PASS |
| run 1 this round | 124 cm | PASS (barely) |
| run 2 this round | **32 cm** | **FAIL** |
| another spot | 2 cm | FAIL |
| another spot | 2 cm | FAIL |

The car keeps `wheels=4` and `meshSimPhysics=1` in every run, yet it frequently gets stuck or sinks into the ground (its Z drifts downward, e.g. −149 → −202). **Vehicle locomotion is not verified** — it is an open defect, and E68/E69 should be read as "drives sometimes", not "drives".

## 2. What is reliable
- **Ownership** — durable, journalled, restored (`Decorum.Vehicles.Ownership`, suite 14/14).
- **Entering** — possession switches to the vehicle every run.
- **Exiting** — `exited=1 onFoot=1 pawn=DecorumPlayerCharacter_0` in every run.

## 3. The drive-off beat (implemented, currently unverifiable)
"Jabari pulls away from Stone Auto" is recorded as the durable command `story:drove_off` **when the player steps out after driving at least 150 cm**. It is deliberately not triggered by the spawn settle (an earlier attempt fired at 107 cm from the drop alone).

Because locomotion is unreliable, `DRIVEOFF` currently reports FAIL in most runs — the beat logic is right, the movement underneath it is not.

## 4. Likely cause to investigate next
- The car spawns 60 cm above the ground and drops; its Z keeps sinking, suggesting the ground under the spot is thin or the physics asset's wheel collision is misaligned.
- Candidate fixes: spawn on a known-flat test pad; raise/verify the spawn Z against the ground trace; check the vehicle's physics asset wheel radii vs the skeletal mesh; verify the suspension settings in the movement component.

## 5. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
CARWALK DRIVE unreliable · EXIT PASS · DRIVEOFF FAIL
```

## Files
- `Source/Decorum/Public/DecorumCar.h`, `Private/DecorumCar.cpp` — drive-off beat on exit, `DriveOffOrigin`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `DRIVEOFF` assertion in `-DecorumCarWalk`
- `Tools/place_car_spot.py` — spot placement (reverted to the location that moves)
