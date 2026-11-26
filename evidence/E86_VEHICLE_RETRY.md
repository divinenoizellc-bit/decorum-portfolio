# E86 — Vehicle locomotion: improvement, still unresolved — PARTIAL

**Status: improved, NOT verified.** The car moves in most runs now, but not reliably, and the body's vertical position is unstable between identical runs.

## 1. What changed
- **Throttle is re-applied every frame** from the game mode's `Tick` while the car test drives (`bCarThrottleActive`), instead of once.
- **Rigid bodies are woken every frame** (`WakeAllRigidBodies`) because a settled Chaos body can stay asleep and ignore input.
- Measurement window extended to 6 s.

## 2. Measurements — three identical runs, same build
| Run | Distance | Verdict | Car Z at throttle |
|---|---|---|---|
| 1 | **17 cm** | FAIL | **−391.3** |
| 2 | 150 cm | PASS | −205.1 |
| 3 | 177 cm | PASS | −292.6 |

Previous configuration measured 7–25 cm; this one 17–177 cm. Better, still not reliable.

## 3. What the numbers say
The car's final Z varies from **−205 to −391** against a pad whose top is at **−359**. In run 1 the car ends **32 cm below the pad's top surface** — it has sunk into the pad. In run 2 it sits 154 cm above it. Identical inputs produce different vertical results, so the vehicle's ground contact is not settling consistently.

That is the defect now: **body/pad contact**, not input. Likely candidates: the physics asset's collision under the chassis, the pad's collision profile versus the vehicle's, or the spawn clearance interacting with the wheels' initial penetration.

## 4. What is verified
- Ownership, entering, exiting (long-standing).
- The vehicle keeps 4 wheels and a simulating mesh every run.
- Ground is now traced before spawning, so the car lands on a real surface rather than falling through the world (E71).

## 5. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CARWALK not a gate — diagnostic only, currently 2 of 3 runs pass
```

## 6. Honest position
I have spent several rounds on this and will not keep tuning until a run passes. The remaining work is a vehicle physics pass: physics-asset collision inspection under the chassis, pad collision profile, and spawn clearance with wheel penetration. That is a focused job for someone who can look at the physics asset, and it should not block the rest of the build.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — per-frame throttle + wake, 6 s window
- `Source/Decorum/Public/DecorumGameMode.h` — `bCarThrottleActive`
