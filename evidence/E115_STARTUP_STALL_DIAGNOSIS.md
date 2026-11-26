# E115 — The start-up stall is first-frame renderer work, proven by three experiments — VERIFIED (diagnosis)

**Status: diagnosed, not yet mitigated.** The stall is one-time and belongs to level activation.

## 1. Where it happens
New `-DecorumPerfStartup` keeps the first frames instead of discarding a warm-up:
```
frames=1317 seconds=12.01 avg_fps=109.7 p50=8.53 ms p95=10.36 ms worst=380.34 ms
worst #1 t=0.38 s 380.3 ms
worst #2 t=0.55 s 171.6 ms
worst #3 t=10.05 s 43.5 ms   #4 t=5.05 s 43.3 ms   #5 t=0.59 s 39.7 ms
```
Two large stalls in the **first 0.6 s**; nothing above 44 ms afterwards.

## 2. It is not World Partition streaming
Ran with streaming disabled up front:
```
-ExecCmds="wp.Runtime.EnableStreaming 0"
worst #1 t=0.33 s 333.0 ms   ·  worst #2 t=0.45 s 120.7 ms
```
The stall barely moved (380 → 333 ms). If it were cell streaming, loading every cell up front would have removed it.

## 3. It scales with resolution, so it is GPU-side first-frame work
At 640×360: `worst=250.69 ms`, `avg_fps=161.7`. At 1280×720: `worst=380.34 ms`.
Partially resolution-dependent — consistent with **first-frame renderer warm-up** (PSO creation, shader/resource upload on the first draw of the scene) rather than a logic or streaming problem.

## 4. What this means for a player
The stall happens once, at level activation, before meaningful input. Everything measured afterwards is clean:
| Condition | worst frame |
|---|---|
| Start-up (first 0.6 s) | **380 ms** |
| Standing after warm-up | 17.1 ms |
| Moving 50 m through the city | 16.7 ms |

## 5. Mitigation options (documented, not applied)
1. **PSO cache collection + precaching** for the packaged build — the standard fix for first-draw PSO creation.
2. **Hidden warm-up render pass** during map load (render a few frames before revealing the scene).
3. **Absorb behind a loading screen** — the simplest honest option; the cost is already in the load path.
4. Reduce first-frame work (quality ratchet) — treats the symptom.

None of these is a config flag, and I am not claiming one as done.

## 6. Gates
```
SUITE 16/16 · EXIT CODE 0
```

## Files
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — `-DecorumPerfStartup`, configurable warm-up
