# E183 — Interior review: the framing failed, but the overlap audit found the real problem — VERIFIED (audit)

**Status: VERIFIED as a measurement. It shows that "placed" is not "fits": 25 of 66 themed pieces
intersect furniture that was already in the room.**

## 1. The capture attempt, and why it failed
Four venues were shot from inside with `-DecorumLookAtVenue=<venue> -LookBack=330`. The camera is always
aimed at the venue's pad centre, so standing inside the room often points it at a wall:
`Inside_SunsetIndex_E183.png` is a blank wall with two wooden boxes at the edges. That is a **harness**
limitation, not a venue problem — interior framing needs its own flag (stand at a chosen point, aim at a
chosen point) rather than the street-facing look-at.

Rather than spend the round on framing, the round measured the thing the frames were meant to check.

## 2. The audit
`Tools/audit_theme_overlap.py` compares every themed piece's bounds against every other low actor in the
level (walls and shell excluded), and reports counts per venue:
```
Copper Veil        7 pieces,  5 intersecting
D30 Casino        14 pieces,  6 intersecting
Meridian House     4 pieces,  4 intersecting   ← every piece
Ember Court       15 pieces,  0 intersecting   ← clean
The Switchboard    9 pieces,  6 intersecting
Sunset Index       7 pieces,  3 intersecting
Soundwell         7 pieces,  0 intersecting   ← clean
Daymark            7 pieces,  1 intersecting
```
**25 of 66 = 38% of themed pieces are inside existing furniture.**

## 3. What this means
The door guard stopped the worst failure (blocked entrances) and the sweep is green, but nothing checks
whether a piece has **floor to stand on**. A stool inside a display rack is invisible in a door-way
screenshot and harmless to the sweep, yet wrong in the room.

The fix is the same shape as the door guard: an **occupancy test** at placement — refuse a piece whose
footprint intersects existing furniture bounds, the way pieces are already refused near doors.

## 4. What is genuinely good
Ember Court (15 pieces) and Soundwell (7 pieces) are **completely clean** — 22 pieces placed with no
intersection at all. That proves the approach works when the room has space for it.

## 5. Honest limits
- The audit counts **bounding-box** intersections, which over-reports (an L-shaped room can "intersect" a
  box that only touches its bounds).
- It only compares against actors labelled `Venue | …` or `Decorum…`; anything else is ignored.
- No visual confirmation of any theme from inside yet — the framing problem is unresolved.
- Gates were not re-run this round because no level content changed (only probes); the last verified
  state remains **13/13**, from E182.

## Files
- `Tools/audit_theme_overlap.py`
- `requirements/shots/Inside_MeridianHouse_E183.png`, `Inside_EmberCourt_E183.png`,
  `Inside_SunsetIndex_E183.png`, `Inside_Soundwell_E183.png`
