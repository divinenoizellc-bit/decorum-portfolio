# E181 — A theme that cannot block its own door — VERIFIED

**Status: VERIFIED. The door-clearance rule works, both themes are placed, and the sweep is 13/13 with
them in the level.**

## 1. Two sign errors that had been cancelling each other
E180 introduced `MIRROR_FIX` (flip local Y) on the reasoning that world +X was frame-local −Y. Recomputing
the frame mapping shows the opposite: **local +Y maps to world +X**, which is the room's depth. So the
original orientation was right and `MIRROR_FIX` was itself backwards — it pushed fixtures *toward* the
doorway, which is why the door guard then started refusing them.

That is now recorded in the tool: `UNMIRROR` restores the original orientation and explains the mistake in
place, so it cannot be re-introduced by copying the old comment.

## 2. The guard
`differentiate_venue.py` now looks up the doorway by its real label (`…. main door`) and refuses any piece
whose centre falls inside **180 cm + half the piece's footprint** of the door centre. It logs each refusal
by name.

With the orientation corrected:
```
Copper Veil  door at (-18504, 133)
             refused counter       (521 cm)
             refused counter top   (532 cm)
             refused stool 1/2     (203 cm)
             placed=7 skipped=4
D30 Casino   door at (-22861, -8298)
             placed=14 skipped=0
```

## 3. Verified
```
PREMISES   13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
```
The E180 regression — the bar blocking `CopperVeil_Main_Door_R001` — is fixed **properly** this time: the
fixtures stay, and the pieces that would have blocked are refused by rule rather than deleted by hand.

Visual: `Guarded_CopperVeil_E181.png` shows **"COPPER VEIL"** above the facade, the **"E  Open door"**
prompt at a clear threshold, and inside the room a **timber back-bar with brass bottle rows** placed by
the theme.

## 4. Honest limits
- The front **counter is refused** by the guard, so Copper Veil currently reads as a back-bar and bottle
  run without its serving counter. That is correct behaviour, not a finished bar.
- Fixture counts now differ per venue (7 vs 14) because the guard is geometry-driven — good for safety,
  but it means themes are not identical builds and each needs its own look check.
- Only **2 of 10 venues** have a theme; the other eight are still the shared shell.
- Placement is still one camera angle of verification; the bar has not been seen from inside the room.
- The guard uses door **centre** distance, not a swept path — a piece could still overhang a doorway edge.

## Files
- `Tools/differentiate_venue.py` (door guard + `UNMIRROR`), `Tools/dump_labels_near.py`
- `requirements/shots/Guarded_CopperVeil_E181.png`, `Guarded_D30Casino_E181.png`
