# E164 — Soundwell re-sited by measurement: the room is standable; its cast has not followed yet — PARTIAL

**Status: PARTIAL. The venue is moved and proven standable, with sweep and story intact. Six characters remain at the old site because their transform writes did not persist.**

## 1. Finding a site instead of guessing
`-DecorumRelocateSearch=<venue>` probes 16 candidate footprints (8 compass directions × 500 m and 900 m) with a 3×3 body grid each, in one run.

```
Soundwell + 500/900 m in every direction : 0/9 clear, 16 of 16 candidates
Street    + 500/900 m                    : 9/9 clear in 6 of 16 candidates
```
The old district is saturated; the street district has open ground. **Street + (500, 0)** was chosen → target `(-20682, 549)`.

## 2. The move
- `venue_specs.json` Soundwell pad `(4600, -2000)` → `(-76.9, 3494.1)` (frame-local equivalent).
- `ambience_zones.json` Soundwell centre → `(-20682, 549)`.
- `lift_venue.py` (now a full 3-axis translate) moved **27 shell actors** by `(6148, 3777)`.
- A second pass caught what the label prefixes missed: **18 frontage pieces and street props** (`Soundwell frontage | …`).
- Cast: a targeted pass moved **6 characters** (`Seay`, `Sponsor rep`, `Blaze`, `Gee`, `Roc`, `Lauren`) to the new area.

## 3. Verified
```
ZONE SCAN     Soundwell points now report CLEAR at (-20382, 149), (-20082, 149), (-21282, 349), (-20982, 349) …
              (the venue had 0/25 clear before)
PREMISES      13/13 PASS — the door still works at the new site
ALL CAST      38/38 chapters · 83/83 scenes · PASS
```

## 4. What did not work
The six characters' moves **did not persist**: `save_packages=True` was reported, but the cast audit still lists them at their old coordinates `(-26998, -3535)` etc. inside `Ardent_Central_Spine_00_C007`.

That is the same class of problem as the player start (E142) but with a different actor type: setting an NPC's transform on the loaded instance marks nothing that the external-actor package saves. The likely fix is to re-run the characters' **placement tools** against the updated `venue_specs.json` (they are find-or-move now, so no duplicates), and to update the PAD constants those tools hard-code for Soundwell.

Cast audit therefore remains **7 of 35** on this build.

## 5. Honest limits
- Only 16 candidate footprints were probed (two radii, eight directions); a better site may exist outside that set.
- The new site is open street — a shop standing on pavement will look different from its old recessed frontage, and that has not been reviewed visually.
- The venue's nav bounds and any sign actor were moved only if their labels matched the three prefixes; nothing checked that explicitly.
- The sweep passing means the door is reachable, not that the shop reads correctly from the street.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumRelocateSearch`
- `Tools/lift_venue.py`, `Tools/move_soundwell_remainder.py`, `Tools/move_soundwell_cast.py`, `Tools/apply_soundwell_move.py`
- `Content/World/venue_specs.json`, `Content/Story/ambience_zones.json`
