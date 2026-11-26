# E79 — Group-shot rig: the framing defect is retired — VERIFIED

**Status: VERIFIED.** Camera framing is computed from the subjects and occlusion-tested, not hand-guessed.

## 1. The defect this replaces
Three consecutive rounds logged the same problem: characters half out of frame, cameras inside geometry, the wrong side of a building. The cause was always the same — I hand-picked `From`/`To` coordinates per view.

## 2. The rig
`ADecorumGameMode::BuildGroupShot(Subjects, OutFrom, OutTo, OutLog)`:
1. **Centroid** of the subjects and their **spread radius**.
2. Camera distance from the radius: tries `1.6×`, `1.3×`, `1.05×` and a 320 cm floor, clamped to 300–1100 cm — nearer first, because a room-sized shot beats a wall-blocked one eleven metres outside the building.
3. **16 directions** (22.5° steps) × 4 distances, with a **line trace** from each candidate camera to the group's heads; subjects are ignored by the trace.
4. Logs the decision (`n subjects, radius, distance, yaw`) so the framing is auditable.
5. View 17 gathers every NPC within 15 m of Soundwell and calls it.

## 3. Proof
```
[DecorumShot] group shot: 4 subject(s), radius 373 cm, distance 597 cm, yaw 45.0
```
`requirements/shots/Soundwell_cast_rig2.png` — all four characters in frame, the reception desk, benches and lit ceiling visible, nothing clipped.

The first attempt is also worth recording: it reported `every direction blocked` because a 3× radius distance put the camera outside the walls. That is exactly the failure the old hand-picked cameras had been hiding.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — 6 beats PASS
```

## 5. Remaining
- The rig picks the first clear angle, not the most flattering one (no composition rules).
- Only view 17 uses it so far; the other views still use hand-set cameras.
- Characters remain blockout primitives — the shot is now honest about them.

## Files
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — `BuildGroupShot`, view 17
- Shot: `requirements/shots/Soundwell_cast_rig2.png`
