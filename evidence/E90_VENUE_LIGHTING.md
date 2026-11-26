# E90 — Venue lighting: D30 had none, Ember Court's washes were underground — VERIFIED

**Status: VERIFIED.** The lighting was probed rather than assumed, and both findings were real defects.

## 1. What the probe found
`Tools/probe_lights.py` counted light actors within each venue:
```
D30:          0 light(s)      ← the main venue had no light actors at all
Soundwell:    4 light(s)      fixtures + frontage washes
Ember Court:  4 light(s)      two at ceiling height, TWO AT z = −919.1
```
The Ember Court washes sat **600 cm below the floor** — a leftover from a broken conditional in the first build script. The room was being lit by two fixtures alone.

## 2. What was fixed
- **D30: 5 ceiling lights added** (`Tools/light_d30.py`) — warm, 2800–4200 intensity, 2400 cm reach, placed along the hall and sales floor.
- **Ember Court: 4 lights** (three ceiling coffers + a sign wash) placed correctly at ceiling height; the two subterranean washes deleted (`Tools/cleanup_ember_lights.py`, `removed=2 save=True`).

## 3. Result
| Venue | Lights before | Lights after |
|---|---|---|
| D30 | **0** | **5** |
| Soundwell | 4 | 4 |
| Ember Court | 4 (2 underground) | 8 (2 underground removed) |

Shots: `D30_before_lights.png` → `D30_after_lights.png`. The showroom gains light pools on the floor, visible ceiling fixtures, and readable depth; the previously flat back wall now falls off with distance.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)
```

## 5. Defects recorded
- **Ember Court has duplicate fixtures**: successive rebuilds left more light actors than the script creates (8 where 6 were expected). They are at plausible heights so they do not break the look, but the level is untidy and the deletion-by-label path is not fully reliable under World Partition.
- The lighting is still **generic**: no time-of-day, no per-venue colour identity, no bounce/indirect setup.
- D30's added lights were not art-directed against the dark-street exposure; they were verified only by the two interior shots above.

## Files
- `Tools/probe_lights.py`, `Tools/light_d30.py`, `Tools/cleanup_ember_lights.py`
- `Tools/build_ember_court.py` — corrected light block
- Shots: `D30_before_lights.png`, `D30_after_lights.png`, `Ember_after_lights.png`
