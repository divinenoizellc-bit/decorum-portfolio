# E148 — Two root causes found: one global floor, and every run doubling the cast — VERIFIED (12 → 10)

**Status: VERIFIED for both fixes. Ten NPCs still clip, six of them because of the Soundwell/spine siting decision.**

## 1. Root cause one: one floor constant for eleven venues
`place_casting.py` placed every NPC at `FLOOR_Z = -319.1` — the **D30** floor. Each venue has its own:
```
Velvet Current  floor_z = -207      ← cast placed 112 cm BELOW its floor, inside the ground
Soundwell       floor_z = -319
D30             floor_z = -319
```
Fix: the venue's own `floor_z` is now used.
```
before:  Cast | K.E  z=-319   Cast | Content Lead  z=-319
after:   Cast | K.E  z=-207   Cast | Content Lead  z=-207
```
Two of the twelve clipping NPCs left the list purely from this.

## 2. Root cause two: re-placing the cast doubled it, every time
`place_casting.py` removes old NPCs with `destroy_actor` after loading each descriptor's actor. In a World Partition level that **does not delete the external-actor package**, so the descriptor survives and the next run spawns a second copy. Each run was netting `removed=22 placed=22` while the level actually grew:
```
after one re-place: [CastExport] wrote 57 entries (cast=44)  ← 22 old + 22 new
```
This is the same trap as the props (E143) and it is the origin of the duplicates cleaned in E147.
Fix: `cleanup_cast.py` lists the table-driven `Cast | …` packages; they are deleted with the editor closed (**44 removed**), then one placement run produces exactly 22. Verified: **35 entries (cast=22, named=9, npc=4)**.

## 3. Result
```
before this round: 12 of 35 clipping
after:             10 of 35 clipping
```
Remaining, with causes:
```
6  Soundwell cluster (Seay, Sponsor rep, Gee, Roc, Blaze, Lauren) inside Ardent_Central_Spine_00_C007
1  Cast | Clay under LandscapeStreamingProxy at (-25447, -7895)
1  Ember Court | Corey inside "Ember Court | table"
1  NPC | Delivery Driver inside "D30 Ice | plaster"
1  Cast | Blick - Text inside "Apartment | furniture 13"
```
Six of ten are one decision: **Soundwell's interior overlaps the city's central spine**, so its cast stands inside a city building. That is a venue-placement decision, not a code fix.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
CAST CLIPPING    10 of 35 (was 12)
CAST TOTAL       35 unique, 0 duplicates
```

## 5. Honest limits
- Placement still cannot avoid an actor that **covers the whole venue** (the spine spans ~11 km; D30's wood piece spans 22 × 24 m). The obstacle test treats those as blockers everywhere, hence the "no clear slot" fallbacks.
- Clay sits at z=-319 in a venue whose floor may differ; the per-venue fix only applies to NPCs the table tool places, not to hand-placed ones (their tools hard-code their own z).
- Dedupe/cleanup is destructive by design: it removes whole actor packages. It is safe only because the placement table regenerates them deterministically — worth stating plainly.

## Files
- `Tools/place_casting.py` — per-venue `floor_z`
- `Tools/cleanup_cast.py` — package-level cast removal
- `requirements/_cast_cleanup.json` — 44 removed packages
