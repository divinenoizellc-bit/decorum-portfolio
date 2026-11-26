# E114 — In-play streaming measured; my first attempt was invalid and I caught it — VERIFIED

**Status: VERIFIED (corrected measurement).**

## 1. The invalid attempt
I added `-DecorumPerfWalk` and reported a clean number. Then I added the distance counter as a check and it printed:
```
walked_m=0.0
```
`AddMovementInput` does nothing without an input path, so the pawn never moved — the "walking" sample was a **standing** sample wearing a different label. The performance number was real; the *claim* attached to it was not.

**This is recorded rather than quietly fixed**, because it is exactly the kind of false evidence the project forbids.

## 2. The fix
The perf walk now translates the pawn itself with a swept move (~4.2 m/s walking pace):
```cpp
PerfWalker->SetActorLocation(From + Forward * PerfStep, true, nullptr, ETeleportType::None);
```
The point of the measurement is World Partition streaming, and a swept translate through the city exercises it.

## 3. Corrected measurements (packaged, 1280×720, real RHI, 6 s warm-up)
| Condition | avg fps | p50 | p95 | worst | distance |
|---|---|---|---|---|---|
| Startup included (E112) | 103.0 | 9.15 ms | 11.47 ms | 328.97 ms | 0 |
| Standing (E113) | 108.5 | 9.10 ms | 10.68 ms | 17.11 ms | 0 |
| **Moving (E114)** | **114.6** | **8.63 ms** | **10.14 ms** | **16.71 ms** | **50.4 m** |

Worst frames while moving are scattered (`t=4.02 s 16.7 ms`, `1.90 s 15.4 ms`, `9.01 s 15.2 ms`, `4.52 s 15.2 ms`, `9.89 s 13.5 ms`).

**Reading:** crossing 50 m of the city streams cells without a stall. p95 stays at 10.1 ms (≈99 fps). The only large stall observed anywhere is start-up (E113).

## 4. Limits
- 50 m in a straight line from the spawn, ~4.2 m/s; not a tour of every district.
- Still one machine, 720p.
- A shorter path may avoid heavy cells; this does not prove the whole city is hitch-free.

## 5. Gates
```
SUITE 16/16 · EXIT CODE 0
```

## Files
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — `-DecorumPerfWalk`, distance counter
