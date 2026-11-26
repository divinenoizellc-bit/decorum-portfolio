# E73 — Soundwell frontage pass — VERIFIED

**Status: VERIFIED.** The dark slab recorded in E72 is a designed storefront now, and the sweep proves the doorway is still passable.

## 1. What was built
`Tools/build_soundwell_frontage.py` covers the plain plaster front wall with the same storefront language the bank uses:
- **masonry bulkhead**, split either side of the doorway (a first attempt ran it full width and **blocked the sweep** — caught by the gate, fixed by splitting)
- **glazed bays** left and right of the opening
- **charcoal sign band** with a lit `SOUNDWELL` sign
- **four masonry piers** (door jambs + two ends)
- two 3,200 lm wash lights aimed at the sign band

`Tools/cleanup_soundwell_frontage.py` removes the previous frontage by descriptor and **verifies zero remain**, so rebuilds do not stack duplicate pieces.

## 2. Two defects found and fixed inside this pass
- **Bulkhead across the doorway** — the sweep failed immediately (`PREMISES ENTRANCE FAIL (Soundwell_Main_Door_R001)`), which is exactly what that gate is for. Split the bulkhead and the sweep went back to 5/5.
- **Mirrored sign text** — the sign faced into the building. Rotating the existing actor with `set_actor_rotation` + save **did not persist** (the known World Partition transform-write problem); the durable fix was changing the rotation in the builder itself, then rebuilding.

## 3. Proof
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```
`requirements/shots/Soundwell_final2.png` — cream piers and bulkhead, dark glazing, sign band reading **SOUNDWELL** the right way round, two parked City Sample cars in front.

## 4. Remaining
- No interior interaction or NPC yet (Gee/Seay/ROC scenes are chapter 009+).
- Glazing is unlit from inside; a venue-specific lighting pass is still to do.
- Same flat authored materials as the other halls.

## Files
- `Tools/build_soundwell_frontage.py`, `Tools/cleanup_soundwell_frontage.py`, `Tools/fix_soundwell_sign.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — view 15 reframed to the street side
- Shot: `requirements/shots/Soundwell_final2.png`
