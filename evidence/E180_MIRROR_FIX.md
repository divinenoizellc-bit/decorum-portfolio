# E180 — The layout was mirrored all along; one theme blocked its own door and was removed — PARTIAL

**Status: PARTIAL, with one real gain (D30 Casino reads as a casino) and one honest loss (Copper Veil's
theme removed because it blocked the door).**

## 1. The actual bug, found by reading labels
E178/E179 failed because I guessed label names. `dump_labels_near.py` printed what the level really calls
things:
```
Venue | Copper Veil | floor        (-18217,   88, -329)  w=1210   ← the spec pad IS the room centre
Venue | Copper Veil | main door    (-18504,  133, -214)  h= 210   ← door is on world -X
Venue | Copper Veil | wall back    (-17822,   27, -104)  w=1091   ← back wall is on world +X
Venue | Copper Veil | counter      (-18187,  284, -281)
Venue | Copper Veil | table        (-18077, -156, -283)
```
World +X corresponds to frame-local **−Y**. My layout put its "back shelf" at local **+Y** — which is
the doorway. **Every fixture had been placed at the threshold, mirrored.** That single sign error
explains E178 (invisible) and E179 (visible but at a threshold).

## 2. The fix
`MIRROR_FIX` in `differentiate_venue.py` flips local Y for every piece. Re-placed:
`Copper Veil/bar placed=11`, `D30 Casino/casino placed=14`.

## 3. What the gate then caught
The fixtures are now inside the rooms — and the bar counter now sits **across Copper Veil's doorway**:
```
doors 1-7  → PASS=6 FAIL=1
PREMISES ENTRANCE FAIL (CopperVeil_Main_Door_R001)
```
A shop theme that blocks the shop is a regression. Rather than argue with it, Copper Veil's 11 fixtures
were removed at package level, the build re-packaged, and the gate re-run:
```
doors 1-7 PASS=7 · doors 8-10 PASS=3 · doors 11-13 PASS=3   → 13/13, 0 failures
```

## 4. What survives and reads
D30 Casino keeps its 14 casino fixtures. `CasinoMirrored_E180.png` shows **"D30 CASINO"** on the facade,
the **"E  Open door"** prompt, and **two gaming tables flanking the entrance** with the blockout desks
behind. That venue now announces what it is.

## 5. Honest limits
- **Copper Veil is undifferentiated again** — its theme was removed, correctly, because it blocked a door.
- The surviving casino tables sit **at the entrance/porch**, not deep inside the room: placement still has
  no door-clearance rule, which is now the obvious next fix — the door label is known
  (`Venue | <name> | main door`), so clearance can be measured from it instead of guessed.
- Only D30 Casino's look is verified; the eight other venues have no theme at all.
- Two venues' worth of this work has now been spent on placement mechanics rather than content.

## Files
- `Tools/dump_labels_near.py`, `Tools/differentiate_venue.py` (`MIRROR_FIX`), `Tools/purge_themed_venue.py`
- `requirements/shots/CasinoMirrored_E180.png`, `Mirrored_CopperVeil_E180.png`
