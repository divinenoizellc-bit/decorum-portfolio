# E112 — Frame-time baseline measured in the packaged game — VERIFIED

**Status: VERIFIED (A10 closed). The number is real, and it exposes one honest problem.**

## 1. How it was measured
Chart output (`-fpschart`) needs a clean process exit, and killing the process loses it. Instead a small `-DecorumPerf` mode samples actual frame deltas in `ADecorumGameMode::Tick` for 12 seconds and logs p50/p95/worst, then exits by itself.

Run: **packaged** exe, 1280×720, real RHI (no `-NullRHI`).

```
[DecorumPerf] sampling frame times
LoadMap: L_Ardent_Metropolitan   1.748 s
[DecorumPerf] frames=1236 seconds=12.01 avg_fps=103.0
              p50_ms=9.15 p95_ms=11.47 worst_ms=328.97
```

## 2. What the numbers say
- **p50 9.15 ms** and **p95 11.47 ms** → the game typically runs at 87–109 fps at 720p on this machine. The renderer is not struggling.
- **worst 328.97 ms** → a single third-of-a-second stall. That is a **World Partition streaming hitch** while cells load, not a frame-time problem. It is exactly the kind of defect that shows up only when a real renderer runs.
- **Map load 1.75 s** in the package versus 0.97 s headless, as expected once shaders and textures are actually loaded.

## 3. Honest limits of this measurement
- 12 seconds is a short sample; it cannot characterise a full session.
- 1280×720, one machine, one GPU — not a platform target.
- The hitch is **recorded, not fixed**. Fixing it is streaming work (cell layout, preloading, streaming sources), not a flag.

## 4. M5 now
All ten PC-side items have evidence; see `requirements/M5_EVIDENCE_SUMMARY.md`. Console certification remains **blocked** on dev kits and platform SDKs.

## 5. Gates
```
SUITE   16/16 · EXIT CODE 0
M5 A1–A10   evidence recorded in M5_EVIDENCE_SUMMARY.md
```

## Files
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — `-DecorumPerf`
- `requirements/M5_EVIDENCE_SUMMARY.md`
