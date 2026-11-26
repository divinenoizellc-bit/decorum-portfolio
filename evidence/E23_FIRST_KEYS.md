# E23 — First Keys purchase (SCN_003_06) — **VERIFIED**

**Status: VERIFIED** — the purchase loop works in-game, records durably, and restores after a reload.

## The mechanic
- `UDecorumEconomySubsystem` (DecorumEconomy): slice balance **500**, item inventory, and a durable purchase path.
  - Refuses unaffordable items · refuses duplicates · records the purchase through Core before applying it.
  - On startup it **reconstructs** balance and inventory from the journal (`econ:purchase:dunley_keys`).
- `ADecorumKeyVendor` (Stone Auto sales counter): interaction buys `dunley_keys` for **200**.

## Proof — unit test
```
Decorum.Economy.PurchaseItems → Test Completed. Result={Success}
**** TEST COMPLETE. EXIT CODE: 0 ****
```
Asserts: starts at 500 · refuses a 100,000 item and leaves the balance unchanged · buys the keys for 200 · owns them · balance 300 · refuses a duplicate and leaves the balance at 300.

## Proof — in-game, fresh save
```
[DecorumEconomy] restored money=500 items=0
[DecorumWalk] RECEIVING BEAT PASS                  (door → recount → sign)
[DecorumEconomy] purchased dunley_keys for 200; money now 300.
[DecorumVendor] Stone_Auto_Sales: item=dunley_keys price=200 purchased=1 money=300
[DecorumWalk] Purchase beat: interact=1 ownsKeys=1 money=300
[DecorumWalk] PURCHASE BEAT PASS
```

## Proof — reload (new process, same save)
```
[DecorumEconomy] restored money=300 items=1
[DecorumRestore] signature=1 recount=1 revision=3
[DecorumWalk] RECEIVING BEAT PASS                  (interact=0 — restored)
[DecorumEconomy] dunley_keys already owned.
[DecorumWalk] Purchase beat: interact=0 ownsKeys=1 money=300
[DecorumWalk] PURCHASE BEAT PASS
```
Three durable commands (recount, signature, purchase) came back; **nothing was re-applied**.

## Slice loop proven end to end (one run)
door → enter the venue → short shipment → recount the crate → sign the manifest → walk to the counter → buy the keys — then the same state reloads.

## Honest scope notes
- The vendor currently stands near the D30 lot (`DECORUM_STONE_VENDOR_R001`); it moves into the real Stone Auto premises when that venue is built.
- Prices are slice placeholders (500 starting, keys 200).
- The economy reconstruction is explicit per item id; a generic command replay is the next step for scale (M3).
- Known content debt unchanged: crate on the doorway axis (walk-around), duplicate crate package (undeletable headlessly), stale front door package.

## Files
- `Source/DecorumEconomy/Public/DecorumEconomySubsystem.h`, `Private/DecorumEconomySubsystem.cpp`
- `Source/Decorum/Public/DecorumKeyVendor.h`, `Private/DecorumKeyVendor.cpp`
- `Source/DecorumEditorTools/Private/Tests/DecorumEconomyTest.cpp`
- `Tools/place_stone_vendor.py`
