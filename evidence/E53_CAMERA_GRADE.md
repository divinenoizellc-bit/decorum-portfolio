# E53 — Camera colour grade + indoor/outdoor exposure split — VERIFIED

**Status: VERIFIED.** The district and the interiors are both correctly exposed now, and the route that actually works is identified.

## 1. The route that works: camera post-process, not a volume
A Python-placed `PostProcessVolume` was proven in E52 to have **no effect on the render** regardless of its settings. Camera post-process settings always apply, so the grade lives on `ADecorumPlayerCharacter::FollowCamera`:

- `AutoExposureBias` — **−2.0 outdoors**, **−0.4 indoors**, interpolated at 2.0/s
- histogram auto-exposure, **engine-default brightness range** (an explicit 0.25–4.0 range blew the exterior out — tested and reverted)
- saturation ×1.04, contrast ×1.06, bloom 0.25

## 2. Indoor detection
Each tick the pawn traces **700 cm straight up**; a hit means a roof overhead → indoor exposure. The log confirms the grade is applied on spawn (`Camera grade applied (exposure bias -2.0)`).

## 3. Proof — both spaces in one round
- `requirements/shots/Bank_frontage_final2.png` — blue sky gradient, dark asphalt, saturated yellow line, cream facades with dark glazing and window frames, street furniture (lamps, bollards, bench, planter, bin), signage crisp.
- `requirements/shots/D30_interior_final3.png` — warm terracotta tile, wood-and-brass display cases with glass tops and product, garment display, chairs, lit ceiling fixtures, daylight in the rear doorway.

Neither is blown out; neither is crushed. This closes the grade defect that E52 left open.

## 4. What was tried and rejected (recorded so it is not retried)
| Attempt | Outcome |
|---|---|
| PP volume 13–16 EV, then 9–12 EV | no effect at all |
| Sun 6,000 → 2,500 lux, sky 0.35 → 0.18 | marginal |
| Bias −2 on camera (uniform) | exterior good, **interior too dark** |
| Bias −1 + wide 0.25–4.0 histogram range | **exterior blown** |
| **Bias split −2 / −0.4 on camera, default range** | **both correct** ✔ |

## 5. Gates
```
SUITE   12/12 · EXIT CODE 0
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 6. Remaining
- The exposure split is location-based, not artistically graded per venue; a real grade pass would tune per-premises looks.
- No motion blur/DoF/AA polish decisions recorded.
- Street still has no parked cars beyond the retained instances.

## Files
- `Source/Decorum/Public/DecorumPlayerCharacter.h`, `Private/DecorumPlayerCharacter.cpp` — camera grade + roof-probe split
- Shots: `Bank_frontage_final2.png`, `D30_interior_final3.png`
