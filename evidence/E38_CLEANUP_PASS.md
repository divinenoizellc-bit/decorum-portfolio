# E38 — World cleanup pass + full regression gate — **VERIFIED**

**Status: VERIFIED.** Stale actors removed permanently, exactly one door per premises, and all three verifications green in the same round.

## 1. Cleanup performed (now possible thanks to E37's capability)
Inventory of custom actors: **23** across doors, crates, vendors, NPCs, receiving stations, nav volumes.

Removed **8 stale actors** (all 8 package files deleted with the editor closed, so the removal persists):
| Removed | Why |
|---|---|
| `Blue_Current_public_Door` | stale probe door behind solid glazing (x=0) |
| `Blue_Current_receiving_Door` | sealed service gate, unreachable |
| `Cafe_Main_Door` | first attempt door at (−24673, 3778) |
| `Cafe_Main_Door_R002` | attempt at (−25738, 3438) |
| `Cafe_Main_Door_R003` | attempt at (−22356, 2406) |
| `D30_Ice_Entrance_Main` | stale front door (frontage is sealed) |
| `Stone Auto | sales counter (keys, reception)` | sealed inside Wayne masonry |
| `D30 Ice | shipment crate` (on-doorway one) | stood in the doorway axis |

## 2. Door inventory after cleanup — exactly one per premises
```
D30_Ice_Service_Entrance      at (-22309,   785)
Blue_Current_public_Door_Main at (-22622,  7390)
Cafe_Main_Door_R004           at (-22702,  2810)
Bank_Main_Door_R007           at (-26902, -1091)
Stone_Workshop_Door_R007      at (-27324,  3023)
StationShop_Main_Door_R007    at (-26649,  -118)
Apartment_Main_Door           at (-22548,  3798)
```
**13 doors → 7.** No stale doors remain.

## 3. One knock-on fix: the crate
Removing the on-doorway crate exposed that the surviving crate's **line of sight was blocked by the new D30 fixtures** (`CountStation … facing=0.94 sightClear=0` → refused). The crate was relocated to the **dock beside the rear door** (D30-local −260, 1960) — which is also where a shipment would actually be counted.

## 4. Verification — all three green in this round
```
SUITE GATE
  Found 12 automation tests · all Result={Success} · EXIT CODE: 0

D30 SLICE LOOP
  Count corrected at D30_Receiving_Desk: delivered 11 → 12
  RECEIVING BEAT PASS  (interact=1 signed=1 countsMatch=1 doorPhasePassed=1)
  NPC BEAT PASS ×4
  PURCHASE BEAT PASS   (ownsKeys=1 money=300)

4-DOOR SWEEP
  Bank_Main_Door_R007 · Cafe_Main_Door_R004 · StationShop_Main_Door_R007
  Stone_Workshop_Door_R007 → PREMISES ENTRANCE PASS ×4
```

## 5. Effect on the world
- Map descriptors: **1,182 (peak) → 1,034** entries after the cleanup series — the world is measurably smaller and cleaner.
- Remaining intentional actors: 7 doors · 4 NPCs · 1 crate · 1 receiving desk · 2 key vendors (lot-bay + fallback) · nav volumes · 22 D30 fixtures.
- The cleanup method is now a repeatable tool: `inventory_custom_actors.py` / `inventory_doors.py` → `cleanup_stale_select.py` → package deletion with the editor closed.

## 6. Open
- Interiors unfurnished outside D30 (22 authored fixtures).
- Screenplay branches (e.g. "IF JABARI SIGNS ANYWAY").
- Dialogue line progress is runtime-only (not restored across sessions).
- Rendering still unverified (`-NullRHI`): no screenshots yet.

## Files
- `Tools/inventory_custom_actors.py`, `inventory_doors.py`, `cleanup_stale_select.py`
- `Tools/export_crate_targets.py`, `place_d30_count_station.py` (dock placement)
- `requirements/_door_inventory.json`, `_actor_inventory.json`
