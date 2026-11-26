# E137 — Every venue resolves to its own ambience zone (11/11); two claims corrected — VERIFIED

**Status: VERIFIED. All 11 venue centres resolve to their own zone, with and without an existing save.**

## 1. Why a sweep, not a spot check
E136 tested one venue and moved 120 m away. That proved switching, not correctness. In a packed city the zone boxes can overlap, and the only way to see it is to stand in each venue and ask the resolver what it thinks.

## 2. The test
`-DecorumAmbienceTest` now visits every venue centre on a 1.25 s core-ticker loop (longer than the 1 Hz position poll), and after each move compares the resolved zone index with the venue it teleported into.

## 3. Result
```
sweep: venues=11 matched=11 mismatches=0     (fresh save)
sweep: venues=11 matched=11 mismatches=0     (existing save)
```

## 4. A test bug found on the way (not a product bug)
The first sweep reported **10/11**, with `D30->Meridian House`. The cause was my own harness: `RestorePlayerState` fires at 1.5 s and **teleported the pawn back** to the saved position after the sweep had moved it, so the resolver correctly reported where the player actually was.
Fix: the sweep is now excluded from the position restore (it moves the pawn itself). Re-run: 11/11.

## 5. A claim from E136 corrected
E136 said the spawn point falls inside **D30 Casino**. Measured against the shipped zone data, the spawn position `(-20251.2, 7305.8)` is inside **Meridian House** (`d=(-146, -160)`, half-extents 600×400). The earlier statement came from a run where the restore had not yet applied.

## 6. Notes on the data
- Zone boxes come from `venue_specs.json` dims, and match the built venues as the sweep shows.
- `D30` keeps a deliberately large box (half 2600×900) because it is a plaza-scale retail block; it is checked first, so it wins for points inside it.

## 7. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
ZONE SWEEP       11/11 with a fresh save and 11/11 with an existing save
```

## 8. One transient to note
A packaged all-cast run exited with `0xC000013A` immediately after load. Re-running gave a full pass; the cause was my own `Stop-Process` sweeping up the process from the previous step. It is recorded here because a bare crash code in the log deserves an explanation, not silence.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — per-venue sweep, restore exclusion
- `Tools/diag_zones.py` — containment diagnostic used to settle the E136 correction
