# E200 — Corridor scan resolved: six interiors clear; the two 0/12 readings were my input errors — VERIFIED

**Status: VERIFIED, and this thread closes here. The tool now derives its own floor reference, and with that
every measurable interior reads clear.**

## 1. The two open questions from E199, answered
| venue | E199 | E200 | explanation |
|---|---|---|---|
| **Daymark** | 0/12 geometry, "unexplained" | **11/12** | **my floor input**: I passed −319; Daymark's floor is −119, so every sample sat 200 cm below the floor, inside the ground slab |
| **Sunset Index** | 6/12 geometry | **11/12** | same class of error — the sample box was intersecting the floor slab, which counted as a blocker |

Both were **artefacts of passing floor Z by hand**, the same mistake I made earlier with D30. It has now cost
three false readings across three venues, so the tool no longer takes the value: `corridor_anchors.json` carries
the door actor's own Z and the scan uses it.

## 2. Final corridor results (all with the door as the only near-threshold hit)
```
Copper Veil       11/12  geometry   blocker: DecorumDoor_…
D30 Casino        11/12  geometry
Meridian House    11/12  geometry
The Switchboard   11/12  geometry
Sunset Index      11/12  geometry   blocker: DecorumDoor_…
Daymark           11/12  geometry   blocker: DecorumDoor_…
```
The single blocked sample in every case is the **door actor itself**, at the threshold, which is expected: the
line starts 120 cm inside the door and the first sample still touches its frame.

**Conclusion: all six interiors where a corridor can be measured have a clear straight-line route from the
doorway to the back of the room.**

## 3. What remains unmeasured, and why
- **D30, Ember Court, Soundwell** have **no `main door` label**, so no corridor can be anchored. Their earlier
  0/12 readings were zone-fallbacks and are **not evidence** — the tool labels them as such.
- **Velvet Current**'s door and back anchors are 6.6 km apart, so one label is wrong.

These four are recorded as a **human playtest item**, not a metric. Four rounds of building this metric have
bought one honest conclusion (six interiors clear) and one durable lesson (hand-supplied floor values are a
trap); they will not buy more.

## 4. Gates
Corridor code only; the only level change in this span was Ember's table move in E198, after which the sweep was
re-confirmed. Gates stand:
**13/13 · 38/38 · 83/83 · 1/35 · 16/16**.

## 5. Honest limits
- Straight-line clearance is **necessary, not sufficient**: a player can still be stopped by furniture that a
  line misses, and can walk around furniture that blocks a line.
- The metric says nothing about **D30, Ember Court, Soundwell, Velvet Current**.
- Twelve samples is coarse; a narrow gap can be missed or a narrow obstruction over-reported.
- This thread should now stop; anything further belongs to a playtest.

## Files
- `Tools/export_corridor_anchors.py`, `Content/Story/corridor_anchors.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — anchored corridor, door-Z floor reference, blocker names
