# E60 — Café and filling station are functional shops — VERIFIED

**Status: VERIFIED.** Two more premises stop being scenery: they sell goods through the same durable economy path the keys use.

## 1. What was built
- The vendor class is now **generic**: each instance carries `VendorId`, `ItemId`, `PriceCents` and a `DisplayLabel` used by the prompt (`E   Buy a coffee (25)`).
- **Story gating is scoped**: only the keys are gated on THE INVITE; ordinary goods are not.
- **Economy restore generalised** to a known-item table (`dunley_keys` 200 · `coffee` 25 · `snack` 15) so every purchase is reconstructed from the journal.
- Placed counters: **café** (`cafe_counter`, coffee 25) and **filling station** (`station_shop`, snack 15).

## 2. Proof — runtime, two processes
```
run 1 (fresh save)
  [DecorumEconomy] restored money=500 items=0 grants=0
  [DecorumEconomy] purchased coffee for 25; money now 475.
  [DecorumVendor] cafe_counter: item=coffee price=25 purchased=1 money=475
  (station snack then takes it to 460)

run 2 (new process, same save)
  [DecorumEconomy] restored money=460 items=2 grants=0     ← both purchases survived
  [DecorumVendor] cafe_counter: item=coffee price=25 purchased=0 money=460
  [DecorumShopsWalk] cafe_counter bought=0 owns=1 money 460 -> 460
```

## 3. Gates
```
SUITE   13/13 · EXIT CODE 0
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 4. What this changes about the premises
| Premises | Now |
|---|---|
| D30 Ice | chapter 003 play space + authored fitout |
| Meridian Bank | financing desk (E59) |
| **Corner Cafe** | **sells coffee, durable** |
| **Filling Station Shop** | **sells a snack, durable** |
| Stone Workshop | authored lift + fitout (no mechanic yet) |
| Apartment | home interior (no mechanic yet) |
| Blue Current | authored coffee bar (no mechanic yet) |
| Stone sales lot | keys vendor (story-gated) |

## 5. Remaining
- Items have no use yet (coffee/snack are inventory entries only; no consumable effect).
- No stock/quantity limits — each item sells once per save because the economy refuses duplicates.
- Workshop, apartment and Blue Current still have no interaction of their own.

## Files
- `Source/DecorumEconomy/Private/DecorumEconomySubsystem.cpp` — known-item restore table
- `Source/Decorum/Public/DecorumKeyVendor.h`, `Private/DecorumKeyVendor.cpp` — DisplayLabel, scoped story gate
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — prompt uses the vendor's label/price
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumShopsWalk`
- `Tools/place_shop_counters.py`
