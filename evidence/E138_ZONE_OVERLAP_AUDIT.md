# E138 — Zone overlap audited offline and in-engine; resolver made deterministic — VERIFIED

**Status: VERIFIED. One overlap exists, it is measured, and the resolver now resolves it physically instead of by file order.**

## 1. Offline audit (exhaustive, cheap)
`Tools/audit_zone_overlap.py` tests every pair of venue boxes and every venue's own area against file order:
```
venues: 11
overlapping pairs: 1
  D30 x Street   overlap 1636 x 1039 m
first-match coverage:
  Street  37% of its own area resolves to an earlier venue
```
So exactly one overlap exists, and **more than a third of the Street's box was being claimed by D30 purely because D30 comes first in the file**.

## 2. The fix
The resolver no longer takes the first containing box. It takes the **nearest centre among all containing boxes**, ties broken by order:
```cpp
const float DistanceSquared = FVector2D::DistSquared(FVector2D(Location.X, Location.Y), Zone.Center);
if (DistanceSquared < BestDistanceSquared) { … }
```

## 3. In-engine audit
The sweep now also reports every overlapping pair and how three sample points inside the shared rectangle resolve:
```
overlap D30 x Street spans 1636 x 1039
  (-23172,120)  D30=1320 Street=2036 -> nearest D30
  (-22364,630)  D30=1822 Street=1185 -> nearest Street
  (-21556,1139) D30=2593 Street=699  -> nearest Street
sweep: venues=11 matched=11 mismatches=0
```
The two audits agree on the pair and on the geometry, and the resolution follows the distance.

## 4. A process lesson worth recording
A run appeared to show no overlaps at all. The cause was **a stale packaged binary**: the executable was timestamped 08:41 while the source had been edited at 08:50, because a repackage had been started before the edit. Comparing `exe` and source timestamps before trusting a run is now part of the routine — the same mistake would have produced a confident, wrong "no overlaps found".

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
ZONE SWEEP       11/11 matched
OVERLAP AUDIT    offline and in-engine agree: 1 pair (D30 x Street)
```

## 6. Still true
- Boxes are 2D: a first-floor balcony and the street below resolve the same way.
- The D30 box is plaza-scale by design; the overlap is inherent to the venue layout, not a data error.
- Audibility of the resulting bed is still unverified (all runs are `-nosound`).

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — nearest-centre resolver, `LogAmbienceOverlaps`
- `Tools/audit_zone_overlap.py`, `Tools/cmp_zone_json.py`, `Tools/diag_zones.py`
