# E99 — Venue identity, and duplicate actors finally killed — VERIFIED

**Status: VERIFIED.** Each kit venue now has its own name over the door, its own accent colour and its own furniture; and the duplicate-actor problem that had survived three cleanup attempts is solved at the package level.

## 1. Identity per venue
`venue_specs.json` gained `sign_text`, `accent_material` and `prop`:
| Venue | Sign | Accent | Prop |
|---|---|---|---|
| Copper Veil | COPPER VEIL | brass | barrels |
| Meridian House | MERIDIAN HOUSE | cream | reception desk + columns |
| Velvet Current | VELVET CURRENT | leather | booths |
| Sunset Index | SUNSET INDEX | navy | stage |
| Daymark | DAYMARK | light | racks |

`requirements/shots/Copper_Veil_frontage.png` — the `COPPER VEIL` sign over the opening, brass barrels inside, dark plinth apron.

## 2. Two props broke their own premises gate
- **Meridian's reception desk** sat on the walking line and stopped the sweep at 144 cm → moved off-centre (x −0.24·width) with columns widened to ±0.40·width.
- **Sunset Index's stage** was 44 cm high across the doorway → lowered to 30 cm and shifted off-centre.

## 3. The duplicate problem, solved
Two Meridian doors were present: the sweep opened one while the other still blocked it (`chosen=…2002568385` ≠ the candidate's id). The earlier audit said `destroyed=191` — and the duplicates were still there, because those actors sit in **unloaded World Partition cells** and `destroy_actor` + save does not persist for them.

New tool `Tools/dedupe_descriptors.py` groups **descriptors** (which exist whether or not a cell is loaded), writes the extra copies' `actor_package` paths, and the packages were deleted with the editor closed:
```
labels matched: 218   duplicated: 123   extras: 191
deleted=191 missing=0 skipped=0
labels matched: 218   duplicated: 0     extras: 0
```
That is the third time this class of defect appeared; this is the first time the count reached zero and stayed there.

## 4. Gates
```
SWEEP   11/11 PASS
SLICE   6 beats PASS, 0 FAIL
SUITE   14/14
CAST    CAST PASS (story=9)
```

## 5. Remaining
- Kit interiors are still sparse (counter, table, one prop, two lights).
- Signs are unlit text renderers; no logo, no colour identity beyond the accent.
- The district around the kit venues is bare ground — they stand alone.

## Files
- `Content/World/venue_specs.json`, `Tools/build_venues.py`
- `Tools/dedupe_descriptors.py`, `requirements/_dedupe_packages.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — view 22
- Shot: `Copper_Veil_frontage.png`
