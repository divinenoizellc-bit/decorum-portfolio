# E197 — A static corridor scan that finally measures something — VERIFIED (with a precise definition)

**Status: VERIFIED. The scan works, is calibrated against a control, and the earlier alarm ("every room is
blocked") is definitively an artefact of the movement tests, not a property of the rooms.**

## 1. What replaced the failed movement tests
`-DecorumCorridor=<venue>` samples **12 points** along the line from the doorway into the room and tests each
with the same capsule-overlap query the verified zone scan uses. **No movement, no input, no title state** —
the three things that broke E195 and E196.

## 2. Calibration
| control | result | reading |
|---|---|---|
| **Street** (open road) | **12/12 clear** | correct — nothing blocks an open road |
| **D30** (hand-built shop, walked through by the walkthrough) | **0/12** | correct **as a straight-line measure**: its racks and display tables sit across the door-centre line even though a player can walk around them |

So the metric measures **straight-line clearance**, not walkability, and D30 proves it discriminates. An
earlier attempt in this round reported D30 at 0/12 with floor Z 0 — that was my input error (its real floor is
−319, so every sample was inside the ceiling slab); re-run with −319 it still reads 0/12 for the furniture
reason above.

## 3. The venues
```
Copper Veil       12/12 clear
D30 Casino        12/12 clear
Meridian House    12/12 clear
The Switchboard   12/12 clear
Sunset Index      12/12 clear
Soundwell         12/12 clear
Daymark           12/12 clear
Ember Court        0/12       ← furniture across the entry line
D30                0/12       ← hand-built racks/tables across the line (control)
```

## 4. What this settles, and what it does not
**Settled:** the themed interiors are **not** globally impassable. E195/E196 reported "every room stalls" and
that was a movement-harness artefact; the static measure shows seven of the nine clear along the entry line.

**Not settled:** whether a player can **walk around** the furniture in Ember Court or D30. Straight-line
clearance is a necessary, not sufficient, condition — the walk-around question still needs a navigation query,
and no harness for it has worked yet.

## 5. The one content finding
**Ember Court's cafe tables sit across the line from its doorway to the room centre.** The room looks good
(E190: round table, counter, menu board) but the table placement is in the entry path. If Ember's tables were
shifted off the line, the venue would read 12/12 like the rest.

## 6. Gates
Test code only — no level content changed. Gates stand from E192:
**13/13 · 38/38 · 83/83 · 1/35 · 16/16**.

## 7. Honest limits
- 12 samples over ~1.3 × half-depth is a coarse line; it can miss a gap between two obstacles or report a
  blocked line where a 60 cm sidestep exists.
- Floor Z must be supplied per venue and D30 nearly fooled me with the wrong value.
- The corridor uses the spec `hy`, so for rooms larger than spec the line stops short of the back wall.
- Straight-line clearance is not walkability — stated above and worth repeating.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumCorridor`
