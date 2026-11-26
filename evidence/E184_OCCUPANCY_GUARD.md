# E184 — Occupancy guard works; the rule refuses instead of adapting — VERIFIED with a clear cost

**Status: VERIFIED. Zero themed pieces intersect furniture. But two venues lost their theme entirely,
which is the honest price of the rule as implemented.**

## 1. What was added
`differentiate_venue.py` now tests each piece's footprint against every existing low actor (walls, shell
and other themed pieces excluded) before spawning, exactly as it already tested the doorway (E181).

Two passes were needed:
1. **10 cm tolerance** — 10 pieces refused, but the audit still measured **15 overlapping**, because the
   audit counts *touching* as intersecting while the guard allowed a 10 cm margin. The two disagreed.
2. **Zero tolerance** — guard and audit now use the same rule.

## 2. The result
```
Copper Veil        placed=2   (was 7)
D30 Casino         placed=8   (was 14)
Meridian House     placed=0   (was 4)
Ember Court        placed=15  (unchanged — the room had space)
The Switchboard    placed=3   (was 9)
Sunset Index       placed=4   (was 7)
Soundwell          placed=7   (unchanged)
Daymark            placed=6   (was 7)
```
Audit after the change:
```
Copper Veil 2 · D30 Casino 8 · Ember Court 15 · The Switchboard 3 ·
Sunset Index 4 · Soundwell 7 · Daymark 6      → 0 intersecting in every venue
```
**45 pieces, zero intersections.** The measurement that motivated this round is fully resolved.

## 3. The cost, stated plainly
The rule **refuses** a piece at its designed position; it does not try another position. So in rooms
already full of furniture the theme mostly disappears:
- **Meridian House's bank is now empty** — all 6 pieces refused. The venue is undifferentiated again.
- Copper Veil keeps only 2 of its 9 bar pieces, The Switchboard 3 of 10.

That is a safer but poorer outcome than the previous 45 clean + 25 overlapping mix. Correctness up,
differentiation down.

## 4. Verified
```
PREMISES   13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST   38/38 chapters · 83/83 scenes · PASS
```
45 pieces across eight interiors, no doorway broken, no furniture intersected.

## 5. What the next iteration needs
A **candidate-offset search**: for each piece, try a small set of alternative offsets (e.g. ±60, ±120 cm
along the room's free axis) and place it at the first position that clears both the door and the
furniture. That keeps the safety rules while recovering the pieces the strict rule throws away — which is
how Meridian House gets its teller line back.

## 6. Honest limits
- Zero intersection does **not** mean well composed: pieces may be in odd places within a valid gap.
- Meridian House and (mostly) Copper Veil and The Switchboard are effectively unthemed now.
- Still no interior screenshot: the camera framing problem from E183 is unresolved.
- The guard tests **bounds**, so a diagonal piece may be refused where it would actually fit.

## Files
- `Tools/differentiate_venue.py` (occupancy guard, zero tolerance), `Tools/audit_theme_overlap.py`
