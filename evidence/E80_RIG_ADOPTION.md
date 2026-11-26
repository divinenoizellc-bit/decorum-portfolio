# E80 — The group-shot rig adopted; it found a real bug — VERIFIED

**Status: VERIFIED.** Three views now frame themselves, and adopting the rig exposed that one NPC had been standing inside furniture since he was placed.

## 1. Views now on the rig
| View | Subjects | Result |
|---|---|---|
| 16 | Gee alone | `1 subject(s), radius 0 cm, distance 180 cm, yaw 0.0` |
| 17 | Soundwell cast | `4 subject(s), radius 373 cm, distance 597 cm, yaw 45.0` |
| 18 (new) | D30 chapter-003 cast | `3 subject(s), radius 419 cm, distance 670 cm, yaw 22.5` |

## 2. Two bugs the rig exposed
- **A downward camera is the wrong angle indoors.** The first version put the camera 175 cm above the group looking down; reception desks blocked every sightline. Fixed by aiming at head height with the camera at eye level.
- **Gee was standing inside the reception desk.** He had been placed at the desk's own footprint (local y −2165 against a desk spanning −2235…−2145), so every line to him was blocked *and* he was unreachable. Moved to −2095, behind the desk, and re-verified: `GEE SCENE PASS` with `talk=1` on all three interactions.

## 3. Proof
`requirements/shots/rig_Gee2.png` — Soundwell interior with the desk, benches and four characters in frame, the interaction prompt reading `E  Talk to Gee`.

## 4. Gates
```
GEE WALK   step 0/1/2 talk=1 · GEE SCENE PASS
SUITE      14/14 · EXIT CODE 0
SWEEP      Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE      6 beats PASS
```

## 5. Remaining
- Views 4, 5, 6 (dialogue shots) still use the older hand-relative camera inside the dialogue block; they are coupled to the interaction flow and were not changed.
- Interior architecture shots (8, 9, 10, 7) still use hand-set cameras.
- The rig picks the first clear angle, not the best composition.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — eye-level aiming, longer distance list, views 16/17/18
- `Tools/place_gee.py` — corrected position
- Shot: `requirements/shots/rig_Gee2.png`
