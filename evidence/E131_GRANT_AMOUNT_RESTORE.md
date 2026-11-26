# E131 — Grants also restore at their recorded amount — VERIFIED

**Status: VERIFIED. Closes the defect class E130 identified.**

## 1. The remaining hole
E130 fixed purchases to restore at their recorded price but left grants crediting a **hard-coded constant**:
```cpp
Money += FinancingAmount;   // 2000, regardless of what was recorded
```
`AddFunds` had always written `"amount"` into the grant payload — the restore side simply never read it. A tuned grant would have retroactively changed a saved player's money, exactly like the purchase price did.

## 2. The fix
- Extracted `ParseIntField(payload, field, fallback)` — one implementation, used by both restore paths.
- Purchases restore `"price"`; grants restore `"amount"`; both log a divergence from today's table.

## 3. Verified with a seeded journal
Both legacy values written into one save: purchase at **150** (table 200), grant at **1500** (table 2000).
```
[DecorumEconomy] dunley_keys restored at its recorded price 150 (table now 200)
[DecorumEconomy] grant auto_financing restored at its recorded amount 1500 (table now 2000)
[DecorumEconomy] restored money=1850 items=1 grants=1
```
**500 + 1500 − 150 = 1850**, exactly as expected. The old code would have produced 2300 — a 450 difference on a save the player had already earned.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
ECONOMY          fresh save restores money=500 items=0 grants=0 (no phantom values)
```

## 5. What remains untested in the save system
- **Kill during world load**, before the journal opens.
- **Concurrent writers**: the store is documented as single-writer; a second process opening the same file is untested (the packaging archive copy did once fail because a stale process held a file — a related class of problem).

## Files
- `Source/DecorumEconomy/Private/DecorumEconomySubsystem.cpp` — `ParseIntField`, purchase + grant restore
- `Tools/seed_legacy_grant.py` — seeded-journal test
