# E166 — Soundwell frontage dressed; interior verified; exterior framing still unsolved — PARTIAL

**Status: PARTIAL. The dressing is placed and nothing broke; the shop's exterior has not been photographed successfully.**

## 1. What was built
`Tools/dress_soundwell_frontage.py` adds the minimum that makes a shopfront read, derived from `venue_specs.json` so it follows any future re-site:
- **kerb** — a low strip 190 cm out from the front wall, running past both corners
- **flank returns** — left and right walls so the shop is recessed rather than standing alone
- **sign band** — a fascia above the door facing the road

4 pieces placed, tagged `decorum_soundwell_dressing` for idempotent re-runs.

## 2. Verified
```
PREMISES     13/13 PASS   ← after the kerb/flanks/sign added BlockAll collision at the door
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```
The sweep re-run matters: dressing a doorway is exactly how a door gets blocked, and it did not.

## 3. What is proven about the shell
The aimed interior capture shows the relocated Soundwell **from inside**: roof, walls, several cast members around the interior, and the interaction prompt **"E  Talk to Gee"** on screen. That is direct evidence that the shell moved, is enclosed, and the characters are reachable inside it.

## 4. What failed
Exterior framing. `-LookBack` steps the camera along the frame's local +Y, but the resulting shots either land **inside** the venue (the interior capture) or **behind it** looking at open ground and the Copper Veil frontage. Two sign conventions were tried (1500, −1500, −2600) and neither produced a clean shot of the shopfront from the street.

The likely cause is that the frame's local axes are not what I assumed for a venue after a pad change; the correct approach is to derive the camera position from the **venue's own front-wall actor bounds**, not from the frame yaw.

So: **the dressing has not been seen**. It is placed and the sweep passes; whether it looks right is unverified.

## 5. Honest limits
- No exterior screenshot of the dressed frontage — the central claim of a dressing round is therefore unproven.
- The kerb/flanks were placed from spec maths, not from what the street actually looks like there.
- `LookBack` is still in the build and currently unreliable; anyone using it should not trust its direction.
- The interior capture is framed through a roof edge and is dark; it proves containment, not composition.

## Files
- `Tools/dress_soundwell_frontage.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-LookBack`, aim-at-venue
- `requirements/shots/SoundwellFrontage_v2_E166.png` (interior, aimed)
