# E130 — Purchases are already atomic; the real bug was the restore price — VERIFIED

**Status: VERIFIED. Includes a correction to my own E129 claim.**

## 1. Correcting E129
E129 said a purchase records "money + entitlement as two commands". **That was wrong**, and I checked instead of assuming:

```
econ:purchase:dunley_keys          ← the only economy command written
(no "econ:money" / "money:spend" command exists anywhere in Source)
```
Money is **derived on restore**: `StartingMoney − Σ(purchases) + grants`. A single command means "paid but doesn't own" **cannot** happen by construction.

## 2. The real defect
The restore subtracted **today's table price**, not the price the player was actually charged:
```cpp
Money -= Item.Price;   // price from a hard-coded table
```
A rebalance therefore retroactively changes a saved player's money — buy at 200, patch to 250, reload, and the player is suddenly 50 poorer.

## 3. The fix
- `FDecorumSaveStore::GetCommandPayload(id)` and `UDecorumCoreSubsystem::GetCommandPayload(...)` — the journal's recorded payload can now be read back.
- Restore reads `"price"` from the payload and subtracts **that**; the table price is only a fallback. A divergence is logged.

## 4. Verified with a seeded journal
Wrote a save containing a purchase recorded at **150** while the table says **200**:
```
[DecorumEconomy] dunley_keys restored at its recorded price 150 (table now 200)
[DecorumEconomy] restored money=350 items=1 grants=0
[DecorumPersistence] restored scenes=0 money=350 at (0.0, 0.0, -293.4)
```
**350 = 500 − 150.** Before the fix this would have been 300, silently taking 50 from the player.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
PACKAGED SLICE   beats PASS (receiving + NPC chain)
```

## 6. Still open
- A **kill during world load** (before the journal opens) is untested.
- Price/entitlement are safe, but **grants** (`econ:grant:<reason>`) still restore at the hard-coded amount — the same defect class, not yet fixed because grants carry no price in their payload.

## Files
- `Source/DecorumCore/Public/DecorumSaveStore.h`, `Private/DecorumSaveStore.cpp` — payload query
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h`, `Private/DecorumCoreSubsystem.cpp` — exposed API
- `Source/DecorumEconomy/Private/DecorumEconomySubsystem.cpp` — restore at recorded price
- `Tools/seed_legacy_purchase.py` — the seeded-journal test
