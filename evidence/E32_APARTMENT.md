# E32 — Apartment premises built procedurally — **VERIFIED (shell + entry)**

**Status: VERIFIED** — a fourth premises exists in the world, built from primitives with a gated entrance, and the player can enter it.

## Siting (measured)
`-DecorumSitingScan` probes a 25-step grid around the D30 construction frame and tests a **900×700 cm pad** at five points with the player capsule, plus a ground trace. Twelve clear pads were found; the apartment sits on the one with stable ground:

**Frame:** world (−22202.6, 3744.2, **−332.1**) — measured ground Z; yaw −98.84° (the slice construction frame).

## What was built (no external assets)
| Piece | Size (cm) | Notes |
|---|---|---|
| floor | 800 × 700 × 20 | top at ground level |
| ceiling | 800 × 700 × 20 | at 290 cm |
| back / left / right walls | 20 thick, 280 tall | closed box |
| front wall, split | 2 × 345 wide | leaves a **110 cm doorway** |
| `Apartment_Main_Door` | ADecorumDoor | gates the doorway |
| 2 rect lights | 1,200 lm @ 3,500 K · 900 lm @ 3,200 K | living + bedroom |
| NavMeshBoundsVolume | ~11 × 10 × 5 m scaled from measured brush | nav coverage |

Placed: **11 pieces** (`placed=11 door=1 lights=2 nav=1`), all tagged `DECORUM_APARTMENT_R001` / `DECORUM_APARTMENT_DOOR_R001`.

## Proof — entrance walk
```
[DecorumApartmentWalk] armed, inside direction V(X=0.99, Y=-0.15)
closed attempt passed=-42.0 cm   doorOpen=0
chosen=DecorumDoor at 87 cm      → interact=1 doorOpen=1
after open passed=656.0 cm
APARTMENT ENTRANCE PASS
```
The player is blocked by the closed door, opens it with the interact verb, and walks **6.56 m** into the unit.

## Proof — persistence (asset registry)
| Class | Delta |
|---|---|
| StaticMeshActor | **+7** (519) |
| RectLight | **+2** (46) |
| DecorumDoor | **+1** (6) |
| Packages | 916 → **932** |
All 11 new packages carry `Apartment |` labels (read from bytes).

## Honest limits
- This is a **functional shell**, not a furnished home: no furniture, no windows, no design-sheet match verification yet.
- Siting is on an open pad west of the block (provisional; the final block layout comes with the city dressing pass).
- The nav volume is placed but **interior nav pathing is not yet demonstrated** inside the unit.
- The unit is a box with a flat ceiling — no stairs, no second room.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — siting scan, generalized single-door walk
- `Tools/build_apartment.py`, `requirements\_apartment_build.json`
