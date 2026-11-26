# E34 — Stone workshop rebuilt as a playable interior — **VERIFIED · 8/8 PREMISES ENTERABLE**

**Status: VERIFIED.** The workshop interior exists outside the sealed Wayne masonry, contains the authored lift and fitout, and all four Block B/workshop entrances pass in one sweep.

## Why a rebuild instead of a cut
The authored workshop sits **inside the Wayne block's masonry** (`SM_Wayne_masonry` at distance 0 on both axes). Rather than cut through another block's wall, the workshop was rebuilt as its own shell on a clear pad and the **authored content was relocated into it**, keeping the original relative layout:
- lift frame → local (−300, 0)
- fitout → local (+380, 0)  *(the authored frames are ~680 cm apart)*

## What stands now
| Element | Spec |
|---|---|
| Frame | world (−26385.6, 2876.8, −365.9); yaw −98.84° |
| Shell | 1600 × 900 × 600 cm, 110 cm bay door |
| Apron | 600 cm platform in front |
| Lights | 2 × 2,200 lm @ 4,200 K, radius 1,500 |
| Nav | bounds volume covering the bay |
| Content | lift frame / platform / ramps + reception joinery / rear workstations / tire rack |

`placed=18` pieces, saved.

## Proof — four entrances, one sweep
```
Bank_Main_Door_R004      standing on ground Z=-319.1 → PREMISES ENTRANCE PASS
Cafe_Main_Door_R004      standing on ground Z=-319.1 → PREMISES ENTRANCE PASS
StationShop_Main_Door_R004 standing on ground Z=-319.1 → PREMISES ENTRANCE PASS
Stone_Workshop_Door_R004 standing on ground Z=-365.9 → PREMISES ENTRANCE PASS
```
Each door: closed blocks the player (`passed=-42.0`), the interact verb opens it, and the player walks through.

## Bugs fixed in this round
1. **Door panel vs bay width:** a 240 cm bay opening left a passable 130 cm beside a 110 cm door panel — the player walked through the gap. Permanent fix needed: make the door panel width configurable (currently fixed at 110 cm via mesh scale).
2. **Pad placement collision:** the workshop's first site put its approach inside the café footprint (the pawn stood on the café's ceiling). Premises must be checked for footprint + approach overlap, not just ground level.

## Debt
- Workshop attempts R001–R003 remain in the world (buried/mis-assembled duplicates) — undeletable headlessly.
- The workshop interior is **shell + authored fixtures only** (no tools, benches, vehicle).
- The door panel is fixed at 110 cm; bays need a width parameter.

## Files
- `Tools/build_stone_workshop.py`, `requirements/_stone_workshop.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — 4-door sweep queue
