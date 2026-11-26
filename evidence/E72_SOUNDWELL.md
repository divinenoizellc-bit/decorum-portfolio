# E72 — SOUNDWELL built and enterable — VERIFIED (functionally)

**Status: verified functionally; its frontage reads dark in the current lighting/material pass.**

## 1. Why Soundwell
The screenplay uses **Soundwell** from chapter 009 through 037 — live room, operations lab, assigned meeting areas, closeout area, public event night. It is the most-used venue in the script after Jabari's apartment, and it did not exist in the level.

## 2. What was built
`Tools/build_soundwell.py` places a 12 m × 9 m × 4.2 m venue on Block B's east end (local pad 4600, −2000):
- floor, ceiling, four walls (24 cm), front wall split around a **110 cm** door slot, parapet and sign band
- fitted interior: reception desk, two work benches, a locker bank
- **door actor** `Soundwell_Main_Door_R001` with `panel_width_cm` 110 (matching the slot, so the closed door still blocks)
- `SOUNDWELL` sign text and two 2,000 lm ceiling fixtures
- 13 pieces + door, `save=True`

## 3. Proof — the premises sweep now covers five doors
```
PREMISES ENTRANCE PASS (Bank_Main_Door_R007)
PREMISES ENTRANCE PASS (Cafe_Main_Door_R004)
PREMISES ENTRANCE PASS (StationShop_Main_Door_R007)
PREMISES ENTRANCE PASS (Stone_Workshop_Door_R007)
PREMISES ENTRANCE PASS (Soundwell_Main_Door_R001)   ← new
```
The door was added to `WalkDoorQueue`, so Soundwell is now part of the standing gate.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   5/5 PASS (Soundwell included)
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Honest defect
`requirements/shots/Soundwell.png` shows the frontage as a **large dark slab** — the wall pieces use the dark plaster material and the exterior has no dedicated frontage treatment or lighting. The venue is enterable and functional, but its street presence needs the art pass (masonry frontage, glazing, signage lighting) before it reads like the other shops.

## 6. Remaining
- Frontage treatment and interior lighting for Soundwell.
- No NPC or interaction inside Soundwell yet (the screenplay's Gee/Seay/ROC scenes are not built).
- Soundwell is chapter 009+ content, so its scenes are out of scope for chapter 003's slice.

## Files
- `Tools/build_soundwell.py`, `requirements/_soundwell.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — sweep entry + view 15
- Shot: `requirements/shots/Soundwell.png`
