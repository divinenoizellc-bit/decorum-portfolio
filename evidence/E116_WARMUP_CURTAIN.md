# E116 — Start-up stall moved behind a curtain; player's first visible frame 380 ms → 27 ms — VERIFIED

**Status: VERIFIED. The mitigation works, and it introduced a regression that I caught and fixed in the same round.**

## 1. Why the curtain did nothing at first
The arm condition was `WalkModeName.IsEmpty()`, and the header had:
```cpp
FString WalkModeName = TEXT("BLUE CURRENT");   // non-empty default
```
Every normal start therefore looked like the blue-current walk. Found by checking the compiled DLL for the log string, then reading the declaration — the code was present and correct, the condition was never true.

## 2. The mitigation
On a normal start (no harness), the game holds a **black curtain for 1.4 s** and denies movement input while the renderer does its first-draw work:
```
[DecorumWarmup] curtain up for 1.4 s while the renderer settles
```
The HUD draws the curtain and returns before anything else, so the stall is experienced as a short black screen rather than a freeze over the world.

## 3. Measured effect on what the player actually sees
`-DecorumPerfReveal` samples only from the moment the curtain lifts.
| | worst visible frame |
|---|---|
| Before (E115) | **380 ms** at t=0.38 s |
| After (this round) | **27.0 ms** |
| | avg 115.3 fps · p50 8.59 ms · p95 9.81 ms |

Roughly a **14× improvement** in the worst frame the player ever sees. The 380 ms of work still happens — it is simply no longer visible.

## 4. The regression it caused, and the fix
First packaged run after the curtain: **slice PASS=5 FAIL=1**. The curtain armed during `-DecorumWalkthrough` (that mode does not set `WalkModeName`) and hid the first beat. Fixed by excluding **every** harness mode explicitly:
```
DecorumWalkthrough, DecorumAllCastWalk, DecorumPremisesWalk, DecorumCastWalk, DecorumShot,
DecorumOrderTest, DecorumCarWalk, DecorumGeeWalk, DecorumPerf, DecorumPerfStartup, DecorumTalk=
```
Re-verified after repackage:
```
packaged slice PASS=6 FAIL=0
curtain armed during walk? 0
```
The lesson is recorded because it is the same failure pattern as the earlier self-tests: a global visual change silently altering harness timing.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED SLICE   6/6 PASS, 0 FAIL
CURTAIN          armed on normal start, never during a harness
```

## 6. What is still not fixed
The 380 ms of first-draw work itself. A curtain hides it; PSO cache collection and a preload ring would reduce it. Documented in E115 as still open.

## Files
- `Source/Decorum/Public/DecorumGameMode.h` — `WalkModeName` default fixed, `IsCurtainVisible`, `-DecorumPerfReveal`
- `Source/Decorum/Private/DecorumGameMode.cpp` — curtain arming + harness exclusion
- `Source/Decorum/Private/DecorumHud.cpp` — curtain draw
