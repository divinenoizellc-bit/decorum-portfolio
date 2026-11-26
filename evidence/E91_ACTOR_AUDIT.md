# E91 — Duplicate actor audit; the World Partition deletion trap solved — VERIFIED

**Status: VERIFIED.** A tool now reports duplicate actors, and a reliable removal path is proven end to end.

## 1. What the audit found
`Tools/actor_audit.py` (`DECORUM_AUDIT_MODE=report|clean`) groups every actor by label:
```
descriptors in level: 1252
labels: 1211   duplicated labels: 42
```
Of those 42:
- **almost every Ember Court piece was duplicated** — walls, plinth, table, chairs, piers, sign band. The venue had **double geometry**, because every rebuild of `build_ember_court.py` added a fresh set and the delete-by-label pass never persisted.
- **`Soundwell | Gee` ×2** — two Gee NPCs in the level.
- `D30 Ice | …` facade pieces ×2, `Shop | cafe_counter` ×2, `Shop | station_shop` ×2.

## 2. What the cleanup did
`destroyed=41 save=True`, then a re-probe **in the same process**:
```
descriptors in level: 1211
labels: 1211   duplicated labels: 1        ← only "Car spot | Ardent sports car" (outside scope)
```

## 3. The trap, and the working method
Two Ember Court wash lights (z = −919.1, 600 cm below the floor) **survived repeated destroy + save**:
```
destroyed=2 save=True
remaining after save: 0        ← looked fixed
… next process: 2 light(s) still there
```
The descriptor exposes the external package, which is the only durable handle:
```
actor_package = /Game/__ExternalActors__/Decorum/World/L_Ardent_Metropolitan/4/F7/E2UFTE5DPRE75ATI804W14
```
Deleting that `.uasset` **with the editor closed** removed them permanently:
```
Ember Court: 6 light(s)   ← was 8, now all at ceiling height
```
**Procedure now recorded:** destroy-and-save is a no-op for some external actors; find `descriptor.actor_package`, delete the matching file under `Content/__ExternalActors__/`, then verify with a probe in a new process.

## 4. Gates after all changes
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)
```

## 5. Remaining
- `Car spot | Ardent sports car` is still duplicated (deliberately outside the cleanup prefixes).
- The audit only reports; it does not yet delete external packages itself (that needs the editor closed, so it is a two-step job).
- Other duplicate-prone groups outside the prefixes were not audited.

## Files
- `Tools/actor_audit.py` (report + clean), `Tools/probe_lights.py`, `Tools/kill_ember_washes.py`, `Tools/inspect_desc.py`, `Tools/print_ember_packages.py`
- Shot: `Ember_final_lights.png`
