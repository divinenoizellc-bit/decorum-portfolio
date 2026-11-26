# E102 — The buried doorway was duplicate actors all along; sweep 13/13 — VERIFIED

**Status: VERIFIED. Sweep 13/13, all gates green.**

## 1. Correcting E101
E101 concluded that kit venues needed terrain sampling because "Velvet Current is built 110 cm below the terrain". **That conclusion was wrong.** The venue had been rebuilt at a corrected height, but its **old copy still existed** — and the sweep found the old, buried door. The terrain numbers were real; the diagnosis was not.

## 2. What actually fixed it
`Tools/dedupe_descriptors.py` at descriptor level, packages deleted with the editor closed:
```
labels matched: 252   duplicated: 129   extras: 238
wrote 238 package path(s)
deleted=238
SWEEP → 13 PASS, 0 FAIL
```
238 extra actor packages had accumulated across the rebuilds in this and earlier rounds — venues, doors, plinths and cast copies.

## 3. The lesson, now proven three times
`destroy_actor` + `save_dirty_packages` reports success and does not persist for World Partition external actors. Only deleting `Content/__ExternalActors__/**/<package>.uasset` with the editor closed reliably removes them. **Any rebuild must be followed by this dedupe**, or the level accumulates ghost geometry that silently breaks gates:
- E91: two underground lights survived destroy+save
- E99: two Meridian doors, sweep opened one while the other blocked
- E102: 238 packages, including a buried Velvet Current

## 4. Round's other work
- Attempted to make the sweep continue past failures so it could report every venue; the first attempt **looped on the failed door** (the failure path did not advance the queue). Reverted to the aborting behaviour rather than ship a tool that hangs.
- Confirmed real ground heights from the sweep (`standing on … atZ=`): most venues at −319.1, Velvet Current −209.1, Soundwell −271.3 — useful for future terrain work, but not this bug.

## 5. Final gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   13/13 PASS
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
COVERAGE 81 of 83 scenes reachable
```

## 6. Action taken as policy
The build routine for kit venues is: build → **dedupe descriptors → delete extra packages** → verify. Anything else re-creates the ghost problem.

## Files
- `Tools/dedupe_descriptors.py` (unchanged, now part of the routine)
- `Content/World/venue_specs.json` (Velvet Current `floor_z`, harmless and kept)
- `requirements/E101_TERRAIN_ALIGNMENT_FAILED.md` — kept, with this correction recorded above it
