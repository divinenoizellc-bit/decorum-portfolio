# E167 — Soundwell framed from the street: the shell exists and reads dark — VERIFIED (visible) / look OPEN

**Status: VERIFIED that the relocated shop exists, is enclosed and is approachable from the street. Its appearance is poor and that is now an explicit, evidenced judgement rather than a guess.**

## 1. The framing that worked
Four candidates were captured at ±700 and ±1000 from the venue centre along the frame's local axis.
- **−700 / −1000** frame **Copper Veil** — the neighbouring venue, so the camera was on the wrong side.
- **+700** frames **Soundwell**: seen in `requirements/shots/SwFrame_pos700_E167.png`.

The axis assumption in E166 was right; the distance was not. 700 cm from centre puts the camera on the pavement looking at the shopfront.

## 2. What the shot shows
- the shop **shell** with a projecting roof / awning
- **several cast members** standing beneath it, in the doorway zone
- dark masses either side — the **flank returns** added in E166, and city geometry behind
- open pavement in front, with the venue's own shadow cast across it

So the re-site is real, the dressing is present, and the characters are where they should be.

## 3. What the shot also shows, plainly
**The frontage is in deep shadow and reads as a black slab.** The flank returns are unlit dark masses, the sign band is not distinguishable, and the shop looks like an unlit box rather than a storefront. This is the honest assessment E166 could not make because it had no exterior view.

That is a lighting/material problem, not a placement problem: the shop faces away from the sun at this time of day and nothing emulates a shop's own illumination. The right next step is a lit fascia and a warm interior spill, which is what makes a storefront read at street level.

## 4. Gates
The build is unchanged since E166 (only camera code changed, and it is packaged):
```
PREMISES     13/13 PASS
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```

## 5. Honest limits
- One exterior angle only, and it is backlit; a sunward angle might read much better and has not been tried.
- The dark masses could be my flank returns or city geometry — the shot does not distinguish them.
- No lighting was added; the shop has no sign of its own light sources.
- `-LookBack` still needs a hand-picked distance per venue; it is not automatic.

## Files
- `requirements/shots/SwFrame_pos700_E167.png`, `SwFrame_neg700_E167.png`
- `Source/Decorum/Private/DecorumGameMode.cpp` — aim-at-venue framing
