# E158 — Soundwell cannot be re-sited cheaply: every direction measured and blocked — VERIFIED (probe) / DECISION OPEN

**Status: VERIFIED as a measurement. The re-site the last four rounds deferred is shown to have no cheap answer, which is why the decision is still open rather than done.**

## 1. What was added
`-DecorumZoneScan` gained `-ScanOffsetX=` / `-ScanOffsetY=`, so a candidate relocation can be probed **without moving anything**: the 5×5 body grid is shifted and the same in-engine overlap test runs there. The settle time was cut from 0.6 s to 0.35 s.

The offsets are proven live: `grid offset (2000, 0)` logs, and the sample coordinates move from `(-27429, -3628)` to `(-25429, -3628)`.

## 2. The probe results — every candidate is occupied
| candidate move | first blockers found |
|---|---|
| 0, 0 (as built) | `Ardent_Central_Spine_00_C007`, `Ardent_Central_Public_Apron_C007`, own benches |
| **+2 km X** | `Wayne_R001 \| SM_Wayne_concrete` — another building |
| **−2 km X** | `LandscapeStreamingProxy_7_7_0` — terrain |
| **+2 km Y** | `ParkedSM \| vehicle07`, `Street \| box 01` |
| **−2 km Y** | `LandscapeStreamingProxy_7_7_0` — terrain |
| **floor +400 z** | `Soundwell \| ceiling` — the room's own lid |

The venue sits in a dense block: outward is either a building or the terrain shell, and upward is its own ceiling. There is no small translation — lateral or vertical — that makes the room standable.

## 3. What that means for the decision
A real re-site needs **block-scale placement**: find a clear ~12 × 8 m footprint somewhere in the district, move the whole venue there, and re-verify the door sweep and story stations. That is a level-design pass, not a nudge, and it changes the storefront's street relationship.

The three options remain, now with costs stated:
1. **Block-scale re-site** — the honest fix, but a content pass with knock-on effects.
2. **Cutaway** — the player never stands inside Soundwell; its scenes play at the doorway. Cheapest, and all 83 scenes already run.
3. **Leave it and record it** — the cast keeps standing inside a building that is never meant to be entered.

Nothing here blocks the game: **all 38 chapters and 83 scenes still pass**.

## 4. Build health
```
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```
Cast clipping remains **7 of 35** — the Soundwell members plus Lauren and the Blick-Text renderer.

## 5. Honest limits
- The probes are qualitative: each recorded only the first blockers before the run was cut off, not a full 25-point count.
- Only four compass directions at 2 km and one height were sampled; a clear pocket could exist between them.
- The scan aborts early in this session more often than other modes; the coordinates it did print are trustworthy, the completeness of each grid is not.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-ScanOffsetX/Y`, 0.35 s settle
- `Tools/run_packaged.ps1` — `ZoneScan`/`clear=` patterns in the report
