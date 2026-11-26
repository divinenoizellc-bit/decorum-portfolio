# E45 — Facade design pass: the premises are buildings now — **VERIFIED**

**Status: VERIFIED with a frame.** The three Block B premises have composed storefronts and read as architecture from the street.

## 1. What was built (23 pieces per premises)
Each facade is now composed rather than a blank panel:
- **piers** — edge piers and mid piers flanking the door, so the wall reads as structure
- **two glazed window bays** — sill (`M_D30_masonry`) below, glass (`M_D30_glass`) in the opening, lintel above (230–280 cm)
- **parapet band** across the roof line in the premises' accent material
- **signage plate** on the parapet with the venue name in light type
- **per-premises identity**: bank = navy parapet, café = wood, filling station = charcoal
- door opening unchanged at 110 cm, so every entrance proof still holds

## 2. Proof — the frame
`requirements/shots/Bank_storefront.png`:
- **MERIDIAN BANK** on the parapet, centred over the entrance
- two large **glazed bays** with visible glass tint and framing
- centre **door opening** with the interior visible behind it
- **FILLING STATION SHOP** on the next premises
- D30 Ice and Stone Motor Works further along, awnings, roof planting, road with a yellow line

## 3. Proof — everything still works
```
SWEEP   Bank_Main_Door_R007 · Cafe_Main_Door_R004 · StationShop_Main_Door_R007
        Stone_Workshop_Door_R007 → PREMISES ENTRANCE PASS ×4
SUITE   Found 12 automation tests → all Success → EXIT CODE: 0
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
```

## 4. Honest remaining polish
- Facade walls still read **near-white** under the 6,000 lux sun; the palette needs a slightly deeper masonry or a lower sun for contrast.
- No interior fit-out behind the bank/café/station windows (the frames show an empty lit box).
- No door surrounds/frames, no step thresholds, no address numbers, no awnings on these premises.
- The workshop and apartment still use their original shells (no storefront pass yet).
- The street itself is bare: no sidewalks, kerbs, street furniture, parked cars in these frames.

## 5. Next
1. Interior fit-out for bank/café/station (counters, shelving, seating) — the same authored-material approach.
2. Workshop and apartment facade/interior pass.
3. Street furniture and sidewalks along the Block B frontage.
4. Colour grade: deepen the masonry or drop the sun so pale surfaces have value separation.

## Files
- `Tools/build_premises_blockb.py` — composed facade (piers, glazing, parapet, sign plate, accents)
- `Source/Decorum/Private/DecorumGameMode.cpp` — view-3 camera widened to frame a storefront
- `requirements/shots/Bank_storefront.png`
