# E81 — Every character view now uses the rig — VERIFIED

**Status: VERIFIED.** Views 4, 5, 6 and 16–18 compute their cameras; no character shot is hand-aimed any more.

## 1. What changed
- Views **4** (dialogue HUD), **6** (portrait) now frame Smoke via `BuildGroupShot`; the dialogue timers are unchanged.
- View **5** now frames the **chapter-003 cast** (three NPCs) instead of a second angle of Smoke.
- The old relative camera remains only as a logged fallback.

## 2. Three rig defects found and fixed in this pass
| Defect | Evidence | Fix |
|---|---|---|
| Only the centroid was tested, so a subject could stand between camera and group | `view5_cast.png` — one NPC filled the left half | **per-subject visibility**: every subject's head must trace clear |
| Portrait distance floor of 180 cm cropped heads | `view6_portrait3.png` — head cut at the top | **340 cm portrait distance** when the spread is tiny |
| A clear sightline did not mean a clear camera position | `view6_portrait4.png` — camera buried in a wall | **40 cm sphere overlap test** at the camera |

## 3. Final decisions
```
view 4  1 subject, distance 340 cm, yaw 45.0
view 5  3 subjects, distance 670 cm, yaw 45.0
view 6  1 subject, distance 340 cm, yaw 45.0
view 17 5 subjects, distance 596 cm, yaw 67.5
view 18 3 subjects, distance 670 cm, yaw 22.5
```
`requirements/shots/view6_portrait5.png` — Smoke fully in frame with the shop around her.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   6 beats PASS
```

## 5. Remaining
- Composition is still "first valid angle": a large pillar or desk can dominate a frame (`view6_portrait5.png` has a dark pillar at the right edge).
- Architecture views 7–10 still use hand-set cameras.
- No vertical framing control (camera height is fixed relative to the subject).

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — per-subject visibility, portrait distance, camera clearance, views 4/5/6
- Shots: `view6_portrait5.png`, `view5_cast5.png`, `view17_cast5.png`
