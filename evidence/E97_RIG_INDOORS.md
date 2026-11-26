# E97 — Shot rig works indoors; M4 venues are now showable — VERIFIED

**Status: VERIFIED.** The rig that failed inside every small room now frames them correctly, and a kit venue was photographed properly.

## 1. The two defects
**A. The rig's ring ignored the building.** `BuildGroupShot` derived its candidate distances from the subjects' spread alone, so in a 12 × 8 m room it tried cameras 10–15 m away — always outside a wall:
```
Meridian House shot failed (3 subject(s), radius 961 cm, every direction blocked)
```
Fix: a `MaxDistance` parameter on `BuildGroupShot` (default 1100 cm), and interior views pass a room-sized cap — Meridian 520 cm, Ember Court and Soundwell 640 cm.

**B. A body outside the walls dragged the centroid out of the room.** View 21 selected every NPC within 15 m of the venue centre, which included someone outside, giving `radius 961 cm`. Fix: the venue views select within **700 cm**, so the group really is the room's cast.

## 2. Proof
```
[DecorumShot] Meridian House shot: 2 subject(s), radius 180 cm, distance 288 cm, yaw 0.0
[DecorumShot] group shot: 9 subject(s), radius 422 cm, distance 676 cm, yaw 292.5   ← Soundwell
```
`requirements/shots/Meridian_House_v4.png` — inside the kit-built room: counter, tables, two cast members, the street visible through the front opening, and the `E  Talk to D30 Shop Runner` prompt.
`requirements/shots/Soundwell_cast_v2.png` — the Soundwell group now has **nine** subjects, because the data-driven cast joined the hand-authored one.

## 3. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)
```

## 4. Remaining
- Only views 16–21 use the rig; architecture views (7–10) still hand-set.
- Kit venues still have no doors and no sweep entry.
- Kit rooms are visually identical apart from size.

## Files
- `Source/Decorum/Public/DecorumGameMode.h` — `MaxDistance` parameter
- `Source/Decorum/Private/DecorumGameMode.cpp` — clamped distances, tightened venue filters
- Shots: `Meridian_House_v4.png`, `Soundwell_cast_v2.png`
