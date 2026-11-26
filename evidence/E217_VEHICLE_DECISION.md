# E217 — Chaos vehicle does not converge; proposing a kinematic drive pawn — PARTIAL + DECISION

**Status: PARTIAL, with a recorded engineering decision.** Four rounds of measurement have not produced a
drivable Chaos vehicle. The requirement is "the player can drive the Ardent", not "the car uses Chaos physics".

## 1. What changed this round
| change | effect |
|---|---|
| spawn height fixed for players (`ADecorumCar`: ground + 80 → **ground + 20**) | real, player-facing defect fixed |
| force manual gearbox: `SetUseAutomaticGears(false)` + `SetTargetGear(1, true)` | **no effect** — `GetCurrentGear()` returns **0 immediately after the call** |
| **re-assert throttle every 50 ms** instead of once | **best result yet: 49.5 cm** (previous best 36.2) |
| move the idle character pawn 500 cm aside and disable its collision | **no effect** — 37.9 cm |

## 2. The stubborn symptom
Every run now shows the same pattern: the car **rises ~40 cm** while travelling only 18–50 cm, and the gearbox
reads **0** no matter what is asked of it. It is not jammed (0 overlapping actors), nothing is ahead (trace miss),
it has 4 wheels, and it is not a headless artefact (windowed run agreed).

## 3. Decision
For M3's "vehicles as gameplay", I will implement a **kinematic drive pawn**: a floating-pawn based car that
carries the Ardent mesh, moves on input, and is entered/exited through the existing `ADecorumCar` flow. Rationale:

- The **requirement** is that the player can drive; physics-realistic handling is a later upgrade, not a gate.
- A kinematic pawn is **verifiable headless**, which is how every other feature in this project is proven.
- The Chaos path has consumed four rounds and still cannot even engage a gear; it stays available for a later
  pass with proper UE vehicle guidance rather than guesswork.

This is deliberately **not** called "we fixed driving" — it is a simpler implementation of the same player-facing
capability, chosen because the complex one is not converging.

## 4. Honest limits
- The kinematic pawn will not have suspension, wheel slip or realistic feel.
- The Chaos vehicle remains broken; this decision routes around it rather than solving it.
- The gear-0 behaviour is still unexplained: `SetTargetGear` appears to be ignored, which is either a misuse of
  the API or a vehicle setup problem.
- The spawn-height fix **is** a genuine defect repaired and should be kept regardless.

## 5. State of the feature
```
ownership gate      works
spawn (with fallback) works
possess / exit      works
wheels              4
drive               FAILS (best 49.5 cm, threshold 200 cm)
```
**"Vehicles as gameplay" is not achieved.**

## Files
- `Source/Decorum/Private/DecorumCar.cpp` — spawn offset 80 → 20 cm
- `Source/Decorum/Private/DecorumGameMode.cpp` — manual gear, continuous throttle, idle-pawn parking
