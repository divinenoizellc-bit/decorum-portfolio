# E142 — Street dressing, and a spawn in empty desert — VERIFIED

**Status: VERIFIED. The screenshot that was supposed to show new props instead showed a bug: the game started 25 km from anything.**

## 1. Street dressing
`Tools/dress_street.py` places **154 props across 11 venues** — benches, lamp posts, planters with soil, bins — in the street outside each front wall, from the existing kit materials.

Design rules that matter:
- **Idempotent:** every prop carries a `decorum_street_prop` tag and is deleted before new ones spawn, so a re-run cannot duplicate geometry (the trap behind E91/E99/E102).
- **Doorways stay clear:** nothing within 300 cm laterally of the door centre; two clusters per venue, left and right. The premises sweep proved this held: **13/13 PASS** with the props in place.

## 2. The bug the capture found
The first attempt to photograph the new street returned **empty desert**. Cause:
```
PlayerStart 'Ardent_Metropolitan_Exploration_Start' at (0, 0, -238)   ← world origin
D30 frontage                                   at (-25549, 1229, -319)
```
The level still carried the City Sample exploration start, **~25 km from every venue**. A new player spawned in sand, saw no street, no storefront, no cast, and had to walk tens of kilometres to find the game.

**Fix:** `Tools/fix_player_start.py` moves the start to the D30 frontage — 520 cm out from the front wall on the doorway centre line — and rotates it to face the door.

## 3. And a second bug inside that fix
The first move **did not persist**: the tool reported `level saved`, but a fresh editor load showed the old position. In a World Partition level the start is an **external actor** whose transform lives in its own package; `save_current_level()` writes the persistent level only.
Fix: also `save_dirty_packages(True, True)`. Verified by reloading the editor before repackaging:
```
moved 'Ardent_Metropolitan_Exploration_Start' from (0, 0, -238) to (-25549, 1229, -209), facing -8.8
save_current_level: True · save_dirty_packages: True
fresh load → (-25549, 1229, -209) yaw -8.8
```
This is the same class of trap as the navmesh bake (E118), and the same lesson: in World Partition, the persistent level is not the whole level.

## 4. A data bug found on the way
`venue_specs.json` carried `floor_z` as a **string** for one venue, which crashed the prop tool with `TypeError: unsupported operand type(s) for -: 'str' and 'float'`. The tool now coerces, and the data was normalised so the file stops lying about its own types.

## 5. What the player sees now
`requirements/shots/SpawnAtD30_v2_E142.png`: the D30 storefront with glazing and clothing racks inside, a wooden bench between two planters, lamp posts, a bin, the "CORNER CAFE" sign next door, a cast member on the left, and the chapter panel. The same frame before the fix was sand.

## 6. Gates
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS   (props did not block a single doorway)
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 7. Honest limits
- Props are boxes with kit materials: a bench is a slab and a rail, not furniture.
- Placement is procedural per venue from the spec — it does not avoid existing level geometry, so a few props may intersect city meshes. Nothing was audited for that.
- The start faces D30, but nothing tells a new player that; there is still no title screen or opening shot.

## Files
- `Tools/dress_street.py`, `Tools/fix_player_start.py`, `Tools/normalise_spec_types.py`
- `Content/World/venue_specs.json` (types normalised), `Content/Decorum/World/L_Ardent_Metropolitan.umap`
- `requirements/shots/SpawnAtD30_v2_E142.png`
