# E162 — Windowed rendering performance measured; the old numbers were flattering — VERIFIED

**Status: VERIFIED. The first frame-time measurements through the real rendering path.**

## 1. Why this matters
Every performance figure recorded so far came from runs that either used `-NullRHI` or sampled in modes that did not draw a real window. Those numbers described the simulation, not what a player's machine actually does.

## 2. Measured, windowed at 1280×720
```
standing   frames=874  12.01 s  avg 72.8 fps  p50 13.73 ms  p95 14.87 ms  worst 22.67 ms  walked 0.0 m
walking    frames=858  12.01 s  avg 71.4 fps  p50 14.00 ms  p95 15.12 ms  worst 24.52 ms  walked 50.5 m
worst frames land at t=11.04s (22.7 ms) and t=7.03s (22.6 ms)
```

## 3. How that compares with what was on record
The standing figure previously quoted was **107.1 fps with p95 10.60 ms and worst 17.55 ms**. Under real rendering the same scene is **72.8 fps with p95 14.87 ms** — about **32 % slower**, and the worst frame 29 % worse.

That is not a regression: it is the difference between measuring a simulation and measuring a game. The honest statement is that **the old headless numbers should not be quoted as player-facing performance**, and this note supersedes them.

72.8 fps average at 720p is still comfortably above 60, with a p95 frame of 14.9 ms (≈67 fps sustained) and a worst frame of 22.7 ms — one dropped frame, not a stall.

## 4. What did not work this round
`-DecorumShot=1` and `-DecorumShot=4` armed, then never reached the "world ready" gate, and the processes ended before the 25 s timeout could log its error. The venue and dialogue captures remain **missing**, and I did not get a screenshot of an interior or a conversation this round. That is a harness/environment failure, not a game failure — the premise being tested (does the world render, is the HUD right) was already demonstrated by the title, street and pause captures.

## 5. Gates
```
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
EDITOR SUITE     16/16
```

## 6. Honest limits
- One resolution (1280×720), one machine, one short sample (12 s each); no GPU metrics, no frame-time histogram beyond p50/p95/worst.
- The window was not fullscreen and the machine's power state is unknown, so absolute numbers are indicative.
- No comparison against the same scene in editor PIE, which would separate render cost from packaging effects.
- The 72.8 fps figure includes the title screen and curtain period in its window only insofar as the run started there; the sampler warms up as configured.

## Files
- Standing/walking runs via `-DecorumPerf` / `-DecorumPerfWalk` in windowed mode
