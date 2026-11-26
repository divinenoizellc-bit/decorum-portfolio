# E144 — Prop burial measured in-engine: 9 → 1 of 147 — VERIFIED, one known defect left

**Status: VERIFIED that the audit works and that 146 of 147 props stand clear of geometry. One bin against the Soundwell spine remains, located exactly.**

## 1. Why the static audit could not answer this
E143 showed descriptor bounds are placeholder-scale for unloaded blueprints (a parked car measured 25 km). The question needs **loaded actors**, so the test moved into the game.

## 2. How it works
`Tools/export_prop_boxes.py` writes the props' boxes to `Content/Story/street_props.json` (staged with the screenplay). `-DecorumPropAudit` then:
1. teleports the player to each venue so its cell **streams in**,
2. waits 1.5 s,
3. runs a real `BoxOverlapActors` against **WorldStatic** at each prop's core (40 % of its extent, so touching a neighbour is not a false positive),
4. ignores our own props and the pawn, and logs every overlap with the actor that owns it.

## 3. The convergence — this is the useful part
```
run 1: buried=9/154   Soundwell 5 (inside Ardent_Central_Spine_00_C007)
                      Ember Court 4 (inside its own wall_front_left/right)
run 2: buried=7/154   Ember Court fixed by a 380 cm nudge; Daymark 4 appeared, inside the landscape
run 3: buried=3/154   Daymark fixed with a 180 cm height lift; Soundwell down to 3
run 4: buried=1/147   Soundwell's blocked side dropped (147 props); one bin left
run 5: buried=1/147   bin reach reduced 320 → 120 cm, still inside (moved only 31 cm)
```
Every flag named the actor it was inside, which is what made the fixes targeted rather than guesswork.

## 4. What is proven
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
PROP BURIAL      1 of 147 (was 9, then 7, then 3)
```

## 5. The one that remains
```
[PropAudit] BURIED Soundwell | bin at (-28315, -3543, -267) in [Ardent_Central_Spine_00_C007]
```
The Ardent central spine building runs hard against Soundwell's west frontage; the bin's own outboard reach passes into it even after being pulled 200 cm in. The intended fix is to skip the bin for that venue (as its west side is already skipped), which costs one prop. I stopped instead of starting a sixth package cycle, so this is recorded as **known, located, unfixed** rather than quietly dropped.

## 6. Honest limits
- The overlap test uses the prop's **core**, not its full box: a prop could be half-inside a wall and pass.
- Only **WorldStatic** is tested; dynamic actors (vehicles, NPCs) are not considered.
- It samples one moment per venue; streaming that arrives late is not retried.
- The audit trusts `street_props.json`; if props move, it must be re-exported (two-step, easy to forget).

## Files
- `Tools/export_prop_boxes.py`, `Content/Story/street_props.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `RunPropAuditTick`, `-DecorumPropAudit`
- `Tools/dress_street.py` — per-venue nudge, height lift, side skip, bin reach
