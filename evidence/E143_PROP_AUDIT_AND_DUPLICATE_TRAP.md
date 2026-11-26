# E143 — Prop overlap audit: built, then found unreliable; plus a duplicate-prop trap — PARTIAL

**Status: PARTIAL. The props are placed, persisted and verified; the overlap audit exists but its data source cannot answer the question.**

## 1. The duplicate trap, hit again
`dress_street.py` was meant to be idempotent by deleting previous props before spawning. In a World Partition level **that deletion does nothing**: `get_all_level_actors()` only returns *loaded* actors, and the props were unloaded external actors. The second run reported `removed 0` and spawned a **second set** — 308 props in the level.

`destroy_actor` cannot fix this (already proven in E102). The working path, again, is the descriptor:
1. `cleanup_street_props.py` reads **descriptors**, matches an explicit label set (`bench seat`, `lamp post`, …) so City Sample street furniture (`post 03`, `box 07`) is **not** touched, writes the 154 `actor_package` paths.
2. Those packages were deleted with the editor closed: **154 removed, 0 missing**.
3. The tool gained a **descriptor guard**: if any `DecorumStreet |` actor already exists it aborts instead of spawning.
4. Labels now carry the venue (`DecorumStreet | D30 | bench seat`) so they are unique and auditable.
5. Saving uses `save_dirty_packages` in addition to `save_current_level` — the same external-actor lesson as the navmesh (E118) and the player start (E142). `save_current_level` returned **False**; the packages save returned **True**.

Verified after a fresh editor load:
```
PropCount: {'DecorumStreet | ': 154, 'Street | ': 45}
```
154 ours, 45 City Sample props preserved.

## 2. The overlap audit
`audit_prop_overlaps.py` compares prop boxes (§descriptor bounds) against every other actor, reporting BURIED (prop centre inside another box) and COVERED (another centre inside the prop).

It immediately produced nonsense: **buried=199 of 199**, with every prop "inside" a parked vehicle whose descriptor box measured **25 210 × 36 688 × 25 210 m**. Blueprint actors whose components are not loaded report placeholder boxes, so the check was measuring fiction.

Filtered and re-run:
- skip bounds > 3000 m → 396 descriptors skipped, buried fell to 132/154
- also skip lights/volumes/fog/probes → buried 34/154, and every remaining case is decorative: `Soundwell frontage | wash right`, `Ember Court | coffer centre`, `Central Ardent | Island3_ShadeTree bark`, `D30 Ice | charcoal`.
- Tightening prop placement (street offset 420 → 200 cm) did **not** reduce it (132 → 139 before the light filter), which is further evidence the number reflects the bounds data, not geometry.

**Conclusion: descriptor bounds cannot answer "is this prop inside that wall".** The audit needs loaded actors and real component bounds — i.e. a session with the cells streamed in, not a headless editor. The tool is kept as a fast first pass, with that limitation written into it.

## 3. What is actually verified
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS      (154 props block no doorway)
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
PROP COUNT       154 ours + 45 City Sample preserved
PERSISTENCE      verified through descriptors on a fresh editor load
```

## 4. Honest position
The street is dressed and nothing is broken, but **I cannot currently prove that no prop is buried inside city geometry**. A capture from spawn (E142) shows props standing correctly on the pavement; a per-prop proof needs a playing session.

## Files
- `Tools/dress_street.py` — venue-scoped labels, descriptor guard, external-actor save
- `Tools/cleanup_street_props.py` — descriptor-based, City Sample props excluded
- `Tools/audit_prop_overlaps.py` — bounds audit + documented limitation
- `requirements/_street_cleanup.json` — the 154 packages removed
