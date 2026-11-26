# E61 — Blue Current drink, apartment save point, workshop lift — VERIFIED

**Status: VERIFIED.** The last three premises without a mechanic now each do something, and their state survives a reload.

## 1. What was built
| Premises | Mechanic | Durability |
|---|---|---|
| Blue Current | counter sells `flat_white` for 30 | purchase journal + known-item restore |
| Apartment | **bed = manual save point** (forced `SavePlayerState`) | player position/yaw in the save store |
| Stone Workshop | **working lift** raises/lowers 180 cm | meta key `workshop:lift:<id>` |

## 2. Proof — runtime, two processes
```
run 1: restored money=500 → blue_current bought=1 money 500 → 470
       bed saved=1 at (-22074.0, 4007.5, -238.0)
       lift toggled → raised
run 2: restored money=470 items=1        ← drink purchase survived
       [DecorumLift] stone_workshop_lift restored raised
       blue_current bought=0 money 470 → 470   ← cannot buy twice
       bed saved=1 · lift restored then toggled
```
A third run after the fix shows `restored money=470 items=1`, `restored lowered` (the lift remembers its last position) and the drink refused.

## 3. Bugs found and fixed on the way
- `DecorumBed.cpp` ambiguous conditional (build error) — rewritten with explicit branches.
- The first Blue Current placement **never saved** (the script crashed before `save_dirty_packages`), so the actor did not exist at runtime — re-placed with save proof.
- `flat_white` was missing from the economy's known-item table, so the drink purchase did not restore and could be bought twice — added.
- The mechanics walk initially found no actors because World Partition had not streamed those districts; it now travels first, waits, then interacts.

## 4. Gates
```
SUITE   13/13 · EXIT CODE 0
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 5. Every premises now has a function
D30 Ice (chapter play space) · Bank (financing) · Café (coffee) · Filling Station (snack) · Blue Current (flat white) · Stone sales lot (keys) · Apartment (save point) · Stone Workshop (lift).

## 6. Remaining
- Items still have no effect (no consumption).
- Lift has no car on it; bed saves but there is no sleep/time-of-day system.
- All geometry still placeholder except the authored archive sets.

## Files
- `Source/Decorum/Public/DecorumBed.h`, `Private/DecorumBed.cpp`
- `Source/Decorum/Public/DecorumLift.h`, `Private/DecorumLift.cpp`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — interaction + prompts
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumRemainingWalk`
- `Source/DecorumEconomy/Private/DecorumEconomySubsystem.cpp` — `flat_white` restore
- `Tools/place_bed_lift.py`, `Tools/place_blue_counter.py`
