# E113 — The 329 ms stall was start-up, not gameplay — VERIFIED

**Status: VERIFIED. Steady-state frame times are clean; the stall belongs to first load.**

## 1. What changed
`-DecorumPerf` now **(a)** discards a 6-second warm-up before sampling and **(b)** logs the five worst frames with their timestamps, so a stall can be attributed to start-up (t≈0) or to runtime streaming (mid-sample).

## 2. Measurements (packaged, 1280×720, real RHI)
| Run | avg fps | p50 | p95 | worst |
|---|---|---|---|---|
| E112, no warm-up | 103.0 | 9.15 ms | 11.47 ms | **328.97 ms** |
| E113, 6 s warm-up | **108.5** | **9.10 ms** | **10.68 ms** | **17.11 ms** |

Worst frames from the clean sample:
```
#1 t=9.02s 17.1 ms   #2 t=9.56s 15.5 ms   #3 t=4.02s 15.4 ms
#4 t=5.61s 14.5 ms   #5 t=10.63s 13.5 ms
```
Scattered across the sample at 13–17 ms: ordinary frame variance, no stall.

## 3. Conclusion
The 329 ms frame was **first-load work** — streaming the initial cells plus shader/PSO warm-up — not gameplay. Once the game is running, the worst frame in twelve seconds is 17 ms (≈58 fps floor) with p95 at 10.7 ms (≈94 fps).

## 4. What is NOT fixed
The start-up stall still exists (~330 ms during the first seconds). Fixing it is preloading/precaching work:
- PSO precaching / a dedicated warm-up pass at level load,
- streaming preload of the spawn cell's ring,
- or accepting it as a load-screen moment (it is behind map load, 1.7 s).

It is documented rather than papered over.

## 5. Also not measured
The perf sample stands still. **Streaming while walking** has not been measured — a moving benchmark is the honest next step if in-play hitching is suspected.

## 6. Gates
```
SUITE   16/16 · EXIT CODE 0
```

## Files
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — warm-up + worst-frame timestamps
