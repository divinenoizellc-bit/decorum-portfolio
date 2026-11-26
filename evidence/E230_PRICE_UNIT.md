# E230 — The price unit is settled: money is whole dollars — VERIFIED

**Status: VERIFIED. The suspicion E229 recorded is resolved, the code now says what it means, and the M2 slice's
purchase is unchanged.**

## 1. The decision
Money and prices are **whole currency units (dollars)**, which is what the gameplay already did:
`500 − 200 = 300` after buying the keys. The only thing that was wrong was the **name** (`PriceCents`) and the
**formatting** (`$%lld.%02lld`), which printed `$2.00` for a $200 item.

## 2. What changed
| before | after |
|---|---|
| `ADecorumKeyVendor::PriceCents = 200` | **`Price = 200`** |
| `FormatFundsRefusal(200)` → `$2.00` | **`$200`** |
| prompt `E   Buy the keys (200)` | **`E   Buy the keys ($200)`** |
| `PurchaseItem(ItemId, PriceCents)` | **`PurchaseItem(ItemId, Price)`** |

No gameplay number changed — `200` was always the amount subtracted. Only the meaning is now legible.

## 3. Evidence
```
[DecorumFunds]  money=0 price=200 refusal="NOT ENOUGH - this costs $200"     FUNDS PASS
[DecorumWalk]   Purchase beat: interact=1 ownsKeys=1 money=300                PURCHASE BEAT PASS
[DecorumWalk]   Sequence complete.
SUITE 21/21
```
The slice is the check that matters: the price is still deducted once, and the player still ends with $300.

## 4. Honest limits
- **The whole codebase now assumes whole dollars**, but a real economy usually wants cents to avoid rounding errors
  on interest and tax. Choosing dollars is a simplicity decision, not a proven-correct one, and it constrains the
  interest model that is next.
- `Price` is a plain property: nothing validates that a price is positive or sane, so a data error can still set it
  to 1 or 1,000,000.
- No regression test asserts the *purchase* price beyond the slice walkthrough.
- Prices are per-vendor properties; a central price table does not exist yet.

## 5. Next
Repayment and interest — the reason the units question mattered. With the clock in place, a loan can have a due day
and interest can be charged on day rollover. The interest model must be explicit about rounding **because** money is
whole dollars: a 5% rate on $200 is $10 exactly, but $33.33 would need a rule.

## Files
- `Source/Decorum/Public/DecorumKeyVendor.h`, `Private/DecorumKeyVendor.cpp`
- `Source/DecorumEconomy/*/DecorumEconomySubsystem.*`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — `($%lld)` prompt
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — updated wording assertions
