# E145 — Props closed at 0/146; the same probe finds 21 of 45 cast members standing inside furniture — VERIFIED (props) / MEASURED, UNFIXED (cast)

## 1. The last prop is gone
E144 left one bin against the Soundwell spine. Skipping that venue's bin closed it:
```
[PropAudit] RESULT: tested=146 buried=0 of 146
```
**Every street prop now stands in clear space**, checked in-engine with real overlap queries.

## 2. The same technique, pointed at the cast
`Tools/export_cast_boxes.py` writes the cast's boxes to `Content/Story/cast_boxes.json` (45 entries). `-DecorumCastAudit` then, per NPC: streams the cell, waits 1.2 s, and probes a **person-sized box at torso height** (35 × 35 × 70 at +90 cm) against WorldStatic, ignoring our own NPCs and the pawn.

The first run flagged 45/45 because every descriptor reports the NPC's **floor point**, so the probe straddled the ground — the same class of mistake as E143's 25 km vehicles. Raising the probe to torso height removed the ground and left real collisions.

## 3. Result
```
[CastAudit] RESULT: tested=45 buried=21 of 45
```
Grouped by what their body volume intersects:
```
6  Ember Court | table
5  LandscapeStreamingProxy_7_7_0 (3 of them also inside Velvet Current)
4  Soundwell | bench left/right  (+ Ardent_Central_Spine_00_C007)
2  Apartment | furniture 13
2  Venue | Meridian House | reception desk
1  D30 Ice | masonry, D30 Ice | fixture SM_D30_Bed_Ag...
1  Venue | Velvet Current | ...
```
**Nearly half the speaking cast stands inside a table, desk, bench or wall.** Furniture is not a wall, but a body inside a table is exactly the sort of thing that reads as broken the moment someone looks at a scene.

## 4. What this round does NOT do
**None of the 21 is fixed.** The fix is a placement pass: nudge each offender out of the actor it clips and re-run this audit until it reads 0 — the same feedback loop the props just went through (9 → 7 → 3 → 1 → 0). That is the next round's work, and the tooling for it now exists.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
PROP BURIAL      0 of 146   ← closed
CAST COLLISION   21 of 45   ← measured, not fixed
```

## 6. Honest limits
- The cast probe is body-sized, so a shoulder brushing a chair back may count. The 21 are real overlaps, but the boundary between "clipping" and "standing too close" is a judgement the tool cannot make.
- Cast boxes come from descriptors, which for NPCs collapse to the floor point; the +90 cm lift is an assumption, not a measured capsule.
- Furniture overlaps may be *intended* in some scenes (someone at a table); nothing here distinguishes a bug from a staged position.
- Only WorldStatic is tested.

## Files
- `Tools/export_cast_boxes.py`, `Content/Story/cast_boxes.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `RunCastAuditTick`, `-DecorumCastAudit`
- `Tools/dress_street.py` — bin skip for Soundwell
