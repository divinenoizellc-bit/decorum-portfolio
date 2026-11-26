# E26 — Stone Auto content assembled — **ASSEMBLY VERIFIED (reception access OPEN)**

**Status: content placed + collidable + registry-verified. The reception counter's approach is NOT yet clear, so the purchase beat deliberately remains on the proven lot counter.**

## What was placed (11 pieces across 5 construction indices)
| Folder | Frame (cm) | Pieces |
|---|---|---|
| Stone_Lift_R001 | (−24034.80, −3480.05, −209.11) | Lift frame · platform · ramps |
| Stone_Fitout_R001 | (−24139.32, −4151.97, −209.11) | Reception joinery · rear workstations · tire rack |
| Stone_Site_R001 | (−24145.91, 1010.39, −319.11) | Lot ground · fixtures · markings |
| Stone_East_Bypass_R001 | (−24145.91, 1010.39, −319.11) | Bypass ground |
| Stone_Access_R001 | road_origin frame | Road_C007 |

All placed at their own index frame/yaw with `DECORUM_STONE_ASSEMBLY_R001` and `BlockAll`. Exact triangle collision applied to **11/11** meshes.

## Proof — placement
- Script log: `placed=11 missing=[]`, `save -> True`
- Asset registry: StaticMeshActor **501 → 512** (+11); external-actor packages **904 → 916** (+12, including the new Stone counter)
- Label probe: packages carry `Stone Auto | ...` labels

## What also happened
- A second key vendor was placed at the Stone reception frame: `(-24139.3, -4152.0, -164.1)`, tag `DECORUM_STONE_VENDOR_R002`.

## What FAILED and is therefore NOT claimed
The full slice loop was run with the reception counter preferred, and it **failed**:
```
RECEIVING BEAT PASS
Purchase beat: interact=0 ownsKeys=0 money=500
PURCHASE BEAT PASS → FAIL
```
The reception counter sits inside the workshop shell where the approach is not clear (the harness could not reach it; the interaction verb found no candidate with line of sight). The preference was reverted so the **proven lot counter** keeps the slice loop green — reconfirmed:
```
RECEIVING BEAT PASS
[DecorumEconomy] purchased dunley_keys for 200; money now 300.
PURCHASE BEAT PASS
```

## Open items (explicit)
1. **Stone reception approach** — clear the wall/geometry path to the reception counter, then re-point the purchase beat at R002 and prove it.
2. **Workshop entrance + door** — Stone has no authored door probes; the entrance must be found by scan (the proven method) and a door placed.
3. Stone **site/lot** is placed but not yet walked; the Dunley Merit (the actual car) is not placed from the vehicle content.

## Files
- `Tools/place_stone_auto.py`, `Tools/set_stone_auto_collision.py`, `Tools/place_stone_vendor_r002.py`, `Tools/probe_stone_paths.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — vendor preference (lot counter proven, reception pending)
