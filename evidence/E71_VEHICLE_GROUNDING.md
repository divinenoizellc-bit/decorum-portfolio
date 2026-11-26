# E71 — Vehicle grounding fixed; locomotion still intermittent — PARTIAL

**Status: the sinking is fixed. Driving remains an open defect.**

## 1. What was actually wrong (found)
A ground trace before spawning showed the truth:
```
[DecorumCar] ground at Z=-386.3 (actor StaticMeshActor_…) -> spawn Z=…
[DecorumCarWalk] diag: … z=-417.0
```
The car spawned above the Stone lot's **thin paving mesh** and fell **31 cm through it**, ending below the surface with its wheels in the void — which is why it sometimes could not move at all.

## 2. Fix applied
- **Ground-traced spawn**: `ADecorumCar::Interact` now traces 3 m down from the spot and spawns 80 cm above the hit surface; the trace target is logged every run.
- **Solid driving pad**: a 24 m × 24 m × 60 cm collidable pad (`Tools/place_car_pad.py`, tag `DECORUM_CAR_PAD_R001`) sits under the car spot.
- **Result:** `ground at Z=-359.1` (the pad), and the car now holds Z −279 on every run instead of sinking to −417.

## 3. Locomotion measurements after the fix (identical runs)
| Distance | Verdict |
|---|---|
| 1677 cm | PASS |
| 128 cm | PASS |
| 137 cm | PASS |
| 134 cm | PASS |
| 244 cm | PASS |
| 25 cm | FAIL |
| 11 / 7 / 23 cm | FAIL (after a repeating-throttle experiment) |

**5 of 6 pre-experiment runs moved > 100 cm; the experiment that re-applied throttle every 50 ms made it worse (7–23 cm) and was reverted.**

## 4. What is reliably true
- Ownership, entering, exiting: verified across many runs.
- Sinking through the world: **fixed** (ground trace + pad).
- The vehicle keeps 4 wheels and a simulating mesh in every run.

## 5. Honest conclusion
Chaos vehicle tuning (suspension, wheel friction/radius, torque curve, physics substepping) is a specialised pass. I am not going to keep turning knobs until a run passes — the locomotion gate is **not green** and the car walk is kept as a **diagnostic**, not a gate.

## 6. Gates that do matter
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## Files
- `Source/Decorum/Private/DecorumCar.cpp` — ground-traced spawn
- `Source/Decorum/Private/DecorumGameMode.cpp` — `ApplyCarThrottle`, diagnostics
- `Tools/place_car_pad.py`
