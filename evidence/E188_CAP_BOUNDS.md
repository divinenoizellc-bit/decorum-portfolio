# E188 — Sizing the ceiling: the wall union roofed the street, the bound fixed it — VERIFIED

**Status: VERIFIED. The caps now cover their rooms and leave the district sky open.**

## 1. The tempting mistake
E187 capped rooms from `venue_specs.json` ×1.06 and a corner of sky remained. The obvious fix was to use the
room's **own walls** (`Venue | <name> | wall left/right/back`) instead of the spec. It ran, and produced:
```
Copper Veil       4235 x 1314 cm  (plate 4434)
Velvet Current    6992 x 3300 cm  (plate 7731)
Meridian House    3042 x 2321 cm
```
`WallCap_Velvet_Current_E188.png` shows the consequence: a **7731 cm soffit over the street**, turning an
open district into a covered arcade. A roof over the district is a far worse fault than a corner of sky.

Cause: the wall label filter also caught **frontage and street actors** carrying the venue name, so the
union became the whole block.

## 2. The bound
The cap is now the venue's **spec footprint × 1.25** — large enough to close the visible gap, small enough
never to roof a neighbour. Re-placed all ten:
```
[VenueCeil] placed=10 skipped=0
```
`Bounded_Velvet_Current_E188.png` shows the result: the shop's own soffit overhead, and the **street beyond
still open to the sky** with trees, buildings and a motor sign visible through the opening.

## 3. Verified
```
PREMISES   13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST   38/38 chapters · 83/83 scenes · PASS
```
Caps remain `BlockAll` at 430 cm, and no doorway is disturbed.

## 4. Honest limits
- A room larger than 1.25 × its spec **still shows sky at its corners**; the bound is a deliberate
  compromise, not a solution.
- The wall union is computed and logged but **not used**, so the per-room size is still an estimate.
- The caps are flat plaster with no beams or fittings.
- The Street view was captured before the bound and **not re-shot afterwards**; this round's street evidence
  is therefore from the roofed build, not the fixed one.
- Ember Court and The Switchboard remain unreviewed from inside.

## Files
- `Tools/cap_venues.py` (bounded cap), `Tools/purge_ceilings.py`
- `requirements/shots/WallCap_Velvet_Current_E188.png` (roofed — the mistake),
  `Bounded_Velvet_Current_E188.png` (fixed), `Bounded_Copper_Veil_E188.png`
