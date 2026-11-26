# E179 — Fixtures moved from invisible to visible, but still not in the room — PARTIAL

**Status: PARTIAL. The measurement exists, the fixtures are now visible, and the anchor that produced
them is proven wrong for the right reason.**

## 1. Measurement first
`Tools/measure_venue_anchor.py` reports, per venue, the door actor if found, the mean centre and extent
of every actor carrying the venue's name, and the current themed fixtures. Written to
`requirements/_venue_anchor.json`.
```
Copper Veil   furniture=32  mean (-18805, 186)  extent 4003 x 1462
D30 Casino    furniture=32  mean (-22863, -8288) extent 1181 x 1462
Soundwell     furniture=50  mean (-25378, -2084) extent 7746 x 5112
Meridian House furniture=33 mean (-20453, 7470)
Daymark       furniture=32  mean (-25934, -7785)
Ember Court   furniture=52  mean (-25784, 5925)
```
No door actor matched the label filter — the doors are not labelled the way I assumed, so that anchor is
still unavailable.

## 2. Re-placement
The E178 fixtures were purged at package level (25 packages) and re-placed with `anchor=furniture`:
```
Copper Veil anchored to furniture mean (-18805, 186) over 32 actor(s)   → placed=11
D30 Casino  anchored to furniture mean (-22863, -8288) over 32 actor(s) → placed=14
```

## 3. What changed, and what did not
**Changed:** the fixtures are no longer invisible. `Anchored_CopperVeil_E179.png` shows a wooden
counter and a dark block with an NPC beside them — the bar pieces, at last in front of a camera.

**Did not change:** they are **at a doorway / outside the room**, not inside it. The furniture mean is
an average over **every actor whose label contains the venue name** — street props, benches and dressing
as well as interior furniture (Copper Veil's extent is 4003 x 1462, far wider than a room). Averaging
that lands on a threshold, not a room centre.

So anchoring moved the fixtures from the wrong place to a different wrong place, and the capture shows
exactly which.

## 4. Safety verified
The 25 fixtures carry `BlockAll` collision and now sit near a doorway, so the sweep was re-run before
anything else was concluded:
```
doors 1-7    PASS=7 FAIL=0
doors 8-10   PASS=3 FAIL=0
doors 11-13  PASS=3 FAIL=0
```
13/13. Misplaced, but harmless to travel.

## 5. Honest limits
- **No venue is differentiated.** 25 fixtures are visible at thresholds where they do not belong.
- The anchor is wrong by construction: it averages mixed label sets. The fix is a stricter set
  (interior-only labels) or the door transform, which the label filter has not found yet.
- Only Copper Veil's capture has been reviewed; D30 Casino was captured but not examined.
- The fixtures at thresholds are visually wrong; leaving them there would be worse than removing them.

## Files
- `Tools/measure_venue_anchor.py`, `Tools/purge_themed.py`, `Tools/differentiate_venue.py` (`anchor=furniture`)
- `requirements/_venue_anchor.json`, `requirements/shots/Anchored_CopperVeil_E179.png`
