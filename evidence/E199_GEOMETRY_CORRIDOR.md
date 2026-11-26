# E199 — Corridor scan rebuilt on the rooms' own door and wall actors — VERIFIED (with source labels)

**Status: VERIFIED as a measurement with a stated provenance. Four themed venues read 11/12 on their real
geometry, one reads 6/12, one reads 0/12 unexplained, and three cannot be anchored at all.**

## 1. What changed
The sample line no longer comes from `ambience_zones`. `Tools/export_corridor_anchors.py` writes each venue's
**real** `Venue | <name> | main door` and `wall back` world centres into
`Content/Story/corridor_anchors.json`, and the scan walks from 120 cm inside the door to short of the back
wall. Every result now prints its source:
```
[Corridor] RESULT <venue> clear=N/12 source=geometry|zone-fallback
```
A `zone-fallback` number can no longer be mistaken for geometry-backed evidence — the failure mode of E197.

## 2. Anchor availability, stated plainly
```
anchored        Copper Veil · D30 Casino · Meridian House · The Switchboard ·
                Sunset Index · Daymark · Velvet Current(bad: 6.6 km apart → unusable)
no door label   D30 · Ember Court · Soundwell     → zone-fallback, numbers not evidence
```

## 3. Results
```
Copper Veil       11/12   geometry
D30 Casino        11/12   geometry
Meridian House    11/12   geometry
The Switchboard   11/12   geometry
Sunset Index       6/12   geometry
Daymark            0/12   geometry
Ember Court        0/12   zone-fallback  (not evidence)
D30                0/12   zone-fallback  (not evidence)
```

## 4. What the numbers say
- **11/12 in four venues is consistent and probably the door frame.** The one blocked sample sits at the
  threshold in every case; the rest of the line is clear. That is a plausible, repeatable signature rather
  than four coincidences.
- **Sunset Index 6/12**: half the line is obstructed — its listening counter and record bins sit across the
  door-to-back line.
- **Daymark 0/12**: geometry-backed and wholly blocked, which does **not** match its frames (E193 showed a
  clean shop floor). Either its `wall back` actor centre is inside the wall so the samples run into masonry, or
  the room genuinely has an obstruction across the entry. **Unexplained; not concluded.**

## 5. Honest limits
- The metric still cannot prove **walkability** — it proves **straight-line clearance** at 12 points.
- `Daymark 0/12` is the open question and must not be reported as "blocked" — it may be a bad anchor.
- Three venues have **no measurable line at all** because their doors are labelled differently.
- Velvet Current's anchor pair is 6.6 km apart, so one of its labels is wrong; that venue is unmeasurable.
- 12 samples over each room's span is coarse.

## 6. Gates
Corridor code only — no level content. Gates stand from E192:
**13/13 · 38/38 · 83/83 · 1/35 · 16/16** (the sweep was re-confirmed 13/13 in E198 after Ember's re-placement).

## Files
- `Tools/export_corridor_anchors.py`, `Content/Story/corridor_anchors.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — anchored corridor with source label
