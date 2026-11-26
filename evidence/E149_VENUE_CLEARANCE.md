# E149 — Venue clearance measured: two venues have **no standable space at all** — VERIFIED (partial map)

**Status: VERIFIED for the venues measured. Six of eleven could not be measured and that gap is stated, not hidden.**

## 1. The question
E148 left six clipping NPCs in Soundwell and blamed venue siting, without proof. Before moving anything, the real question: **is there any position inside these rooms where a person could stand?**

## 2. The tool
`-DecorumZoneScan=<venue> -ScanFloorZ=<z>` walks a **5×5 grid** across the venue footprint (from `ambience_zones.json`) at body height, teleporting to each point, letting the cell stream, and running the same `BoxOverlapActors` body probe used by the cast audit. It reports `clear` vs `blocked` and names the blocker.

## 3. Result — the rooms that are physically impossible
```
Soundwell          clear=0  blocked=25 of 25
Daymark            clear=0  blocked=25 of 25
```
Soundwell's blockers alternate between `Ardent_Central_Spine_00_C007`, `Ardent_Central_Public_Apron_C007`, `ParkedSM | vehicle01`, and its own `Soundwell | lockers` — the room is inside the city block, with vehicles in it.

For comparison, the venues that work:
```
Street             clear=23  blocked=2  of 25
D30                clear=17  blocked=8  of 25
D30 Casino         clear=17  blocked=8  of 25
```

## 4. What this means
The six Soundwell cast members cannot be fixed by moving them within the room — **there is nowhere to move them to**. The options are structural:
- move the Soundwell shell (and its door, sign, nav bounds, props, cast) clear of the spine, or
- carve the spine, or
- accept the venue as a cutaway that the player never stands inside.

That is a level-design decision with knock-on effects on the premises sweep and the story's station positions, not something to do blind at the end of a round.

## 5. Measurement gap
Six venues returned no result inside the 2-minute window (`Ember Court`, `Copper Veil`, `Meridian House`, `Velvet Current`, `Sunset Index`, `The Switchboard`). The scan does complete for others in under a minute, so this is a failure of the harness, not of the venues — most likely the process being stopped before the ticker finished, or a stall after teleporting. They are **unmeasured**, not clear.

## 6. Gates (this build)
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
CAST AUDIT       10 of 35 clipping (unchanged)
```

## 7. Honest limits
- A 5×5 grid is coarse: a venue could have a clear patch between sample points.
- The scan probes at one height band (30–100 cm above the floor); a raised stage or a step is invisible to it.
- Only WorldStatic counts; parked vehicles are StaticMeshActors so they are included, which is correct here.
- `Daymark`'s zero is consistent with the earlier finding that its props were under the terrain — that venue's floor sits below the landscape.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `RunZoneScanTick`, `-DecorumZoneScan`
