# E44 — Materials on the procedural premises — **MATERIALS VERIFIED, facade design open**

**Status: materials VERIFIED programmatically. The facades still read as plain walls — that is now a design gap, not a binding bug.**

## 1. What was done
The three Block B premises (bank, café, filling station) were **rebuilt from scratch with authored materials** assigned at spawn — the same technique that worked for the light rig, because editing world-partition actors in place does not persist.

- floor → `M_D30_floor`
- exterior walls → `M_D30_masonry`
- ceiling → `M_D30_plaster`
- apron / paving → `M_D30_masonry`
- plus **facade signage** for each premises (`MERIDIAN BANK`, `CORNER CAFE`, `FILLING STATION`)

Old shells deleted first (60 packages), so there is **no duplicate build**.

## 2. Proof — materials actually bound
Probe of the rebuilt actors:
```
Filling Station Shop | wall_back  material=M_D30_plaster   (before masonry switch)
Corner Cafe | wall_left           material=M_D30_plaster
Meridian Bank | floor             material=M_D30_floor
Meridian Bank | wall_back         material=M_D30_plaster
Meridian Bank | apron             material=M_D30_masonry
```
All five samples carry authored materials (no default-white material anywhere). The shell was then rebuilt again with **masonry** on the exterior walls.

## 3. Proof — the premises still work
```
SWEEP     Bank_Main_Door_R007 · Cafe_Main_Door_R004 · StationShop_Main_Door_R007
          Stone_Workshop_Door_R007 → PREMISES ENTRANCE PASS ×4
SLICE     RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
```

## 4. What the frames show — and what they do not
`requirements/shots/Premises_signage2.png` — the district facade line: **"D30 Ice"** and **"STONE MOTOR WORKS"** signage, awnings, roof planting, a yellow road line, and the corner café's sign now reading left-to-right. The rebuilt premises appear as **blank pale walls** with door openings.

Honest reading of that image:
- the material **is** masonry/plaster, both near-white in this strong daylight;
- there is **no fenestration** (no windows, no glazing, no door frames) on the procedural premises;
- signage sits **low and slightly clipped** by the parapet;
- the view-3 camera does not frame the bank itself.

So the rebuild is technically correct and visually still a white box *because a blank box is what it is* — it needs facade design, not another material swap.

## 5. Next (facade design pass)
1. Window bands: split the front wall into piers + a glazed band (reuse `M_D30_glass`), with a sill and lintel.
2. Signage at parapet height, sized to the facade, with a backing plate.
3. Per-premises colour identity (awarded from the palette: navy for the bank, wood for the café, olive/steel for the station).
4. Re-shoot a street-level view that actually frames each premises.

## Files
- `Tools/build_premises_blockb.py` — materials + three premises
- `Tools/spawn_premises_signs.py` — facade signage
- `Tools/probe_premises_materials.py` — material verification
- Shots: `Bank_exterior_lit.png`, `Premises_signage.png`, `Premises_signage2.png`
