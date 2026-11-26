# E33 — Block B premises — **ENTRANCE PROOFS NOW VERIFIED**

**Status: VERIFIED** — bank, café and filling-station shop are built on level pads and all three entrances are proven in one run.

## The two real bugs found (and fixed)
1. **Siting ignored the approach.** The first scans tested only a pad footprint; the ground 250–600 cm in front of a pad can sit metres higher, so buildings ended up buried in a bank with the player standing on the hillside above. The scan now probes a **sixth point 700 cm in front** and rejects pads whose ground spread is > 30 cm.
2. **The builder added unrotated local offsets to world positions** while rotating each cube. The building was assembled on the wrong axes: walls misaligned, and the door landed **400 cm off** — which is why a capsule could stand on a ceiling 300 cm above the floor. Offsets are now rotated by the frame yaw (the apartment builder's `world()` pattern).

## Final sites (all level at the district floor, −319.1)
| Premises | Pad (world cm) | Size |
|---|---|---|
| Meridian Bank | (−22586.9, 1273.9) | 1000 × 800 × 280 |
| Corner Cafe | (−22356.3, 2756.1) | 800 × 700 × 280 |
| Filling Station Shop | (−21598.8, 1120.2) | 700 × 600 × 280 |

Each: 12 pieces (floor, apron, ceiling, 3 walls, 2 front segments, door, 2 lights, nav volume), torn down and rebuilt with `_R004` door ids.

## Proof — one sweep, three entrances
```
door=Bank_Main_Door_R004   standing on Cube atZ=-319.1 → closed -42.0 → interact=1 → passed=294.5 → PREMISES ENTRANCE PASS
door=Cafe_Main_Door_R004   standing on Cube atZ=-319.1 → closed -42.0 → interact=1 → passed=252.2 → PREMISES ENTRANCE PASS
door=StationShop_Main_Door_R004 standing on Cube atZ=-319.1 → closed -42.0 → interact=1 → passed=209.9 → PREMISES ENTRANCE PASS
```

## Honest debt
- Earlier attempts (R001–R003) remain in the world as **buried/mis-assembled duplicates** — they cannot be deleted from a headless editor. They must be cleaned in a streaming session.
- The apron slabs are flat platforms, not site-graded ground: visible steps at their edges on sloped terrain.
- All three units are **empty shells** (no interiors, counters, furniture) — furnishing is a later pass.

## Files
- `Tools/build_premises_blockb.py` — rotated offsets, apron, R004 ids
- `Source/Decorum/Private/DecorumGameMode.cpp` — approach-aware siting scan, surface diagnostic, abort-on-fail sweep
