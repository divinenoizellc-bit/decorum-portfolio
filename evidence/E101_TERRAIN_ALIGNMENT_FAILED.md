# E101 — Terrain alignment for kit venues: NOT solved — PARTIAL / failed round

**Status: FAILED to fix. Recorded in full so the work is not repeated blindly.**

## 1. What this round set out to do
Velvet Current's door is buried ~110 cm below the terrain outside it, so the premises sweep fails there. The plan was to have `build_venues.py` sample the ground at each pad and build the floor at that height.

## 2. What was tried, and why each attempt failed
| Attempt | Result |
|---|---|
| `SystemLibrary.line_trace_single_by_channel` | Attribute does not exist in this build |
| `SystemLibrary.line_trace_single` | Exists but **returns None** |
| `SystemLibrary.line_trace_multi` | Also returns None |
| Ground height from `StaticMeshActor` bounds within 16 m | All pads sampled to the frame floor: the **ground meshes are not loaded** when the builder runs (World Partition streams around the camera) |
| Load cells near the pad via `desc.bounds` before sampling | Still no ground found — `desc.bounds` path is unreliable here / cells still not loaded in time |
| Relocate Velvet Current (7000,−3000) | Fails at the new pad too: the terrain is above the floor there as well |
| Explicit `floor_z` override (−207.1, from the sweep's own `standing on … atZ=-209.1`) | Venue rebuilt at that height, sweep still fails — the fix needs the *approach apron* rebuilt too, not just the floor |

## 3. What the sweep did teach us (usable data)
`standing on: … atZ=` per door gives real ground heights:
```
Soundwell      −271.3      Ember Court   −319.1
Copper Veil    −319.1      Meridian House −319.1
Velvet Current −209.1   ← 110 cm above the frame floor
Bank / Cafe / Station / Workshop: −272.4, −307.1, −285.6, −356.0
```
So the district floor varies by ~150 cm and the kit cannot assume a single Z.

## 4. A second defect found while working
Every `place_casting.py` run reports a larger `removed=` count: **64** this time. Destroyed cast actors do not persist (the same World Partition trap as E99), so duplicates accumulate with each placement. This needs the descriptor/package dedupe after every placement run.

## 5. State at the end of the round
```
SUITE   14/14 · EXIT CODE 0
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
COVERAGE 81 of 83 scenes reachable (unchanged, verified)
SWEEP   8 PASS then FAIL (VelvetCurrent) → aborted
```

## 6. The fix I would apply next, concretely
1. Add a **sweep report mode** (`-DecorumGroundReport`) that walks every venue door and logs its ground Z — reusing the very code that already prints these numbers.
2. Feed those Z values into `venue_specs.json` as `floor_z` (override support already added this round).
3. Rebuild the venue **including its plinth and approach apron** at that height (the apron must reach the door from the outside terrain, which is the part still missing).
4. Quarantine any venue whose apron cannot be reconciled, and say so in the gate output.

## Files
- `Tools/build_venues.py` — ground sampler (fails), `floor_z` override (added)
- `Content/World/venue_specs.json` — `floor_z` on Velvet Current
- `Tools/probe_trace_api.py`, `probe_trace_api2.py`, `probe_trace_debug.py`, `probe_trace_multi.py` — the trace investigation
- `Source/Decorum/Private/DecorumGameMode.cpp` — all 13 doors back in the queue
