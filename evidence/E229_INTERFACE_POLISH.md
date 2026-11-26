# E229 — Refusals keep their affordance, the log tells the truth, and the money path works — VERIFIED

**Status: VERIFIED for the three fixes E228 named. The round also exposed a suspicious price unit that should be
looked at before anyone trusts the economy's numbers.**

## 1. Three fixes
| issue from E228 | fix |
|---|---|
| a refusal dropped the `E` affordance, hurting discoverability | refusals render as **`E   CLOSED - STONE AUTO opens 09:00`** — the thing still looks interactive |
| the harness logged "prompt at 20:00" even at 09:00 | the log now prints the **actual clock string** |
| the funds refusal was never exercised | new `-DecorumFundsTest`, plus a QA-only `SetMoneyForQa` hook |

## 2. The money path, proven
```
[DecorumFunds] record SCN_003_01 = 1 … 003_05 = 1
[DecorumFunds] money=0 price=200 refusal="NOT ENOUGH - this costs $2.00"
[DecorumFunds] FUNDS PASS
```
Recording the chapter chain **in order** was required: a bare `SCN_003_05` is refused because its prerequisites are
missing — which is itself a good sign that the story gate is real.

## 3. A number that looks wrong
`price=200` renders as **`$2.00`**. The Ardent's keys costing two dollars is not a believable price, so either
`PriceCents` is not in cents, or the item is mispriced. **The formatter is doing what it was told; the unit is
suspect.** Recording it here rather than silently "fixing" the display, because the real answer changes gameplay.

## 4. Suite
```
21/21
```

## 5. Honest limits
- `SetMoneyForQa` **bypasses the journal** on purpose and logs a warning; it is a harness hook, not a feature. It is
  reachable from Blueprint, which is a small cheat surface until it is editor-guarded.
- No screenshot was taken for the funds line — the evidence is the log only.
- The price-unit question above is **open**, and the economy tests do not check realism.
- The `E   <refusal>` form is proven by code inspection and the earlier screenshot pipeline, not re-shot this round.
- Receiving desk, count station and bank teller still refuse silently.

## 6. Next
Either resolve the price unit (is the key purchase $2.00 or $200.00?) and fix whichever side is wrong, or stop
polishing the interface and start **economy depth** — repayment and interest — which will force the units question
to be answered properly.

## Files
- `Source/Decorum/Public/DecorumKeyVendor.h` … `DescribeRefusal`
- `Source/DecorumEconomy/Public/DecorumEconomySubsystem.h`, `Private/…cpp` — `SetMoneyForQa`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — `E` prefix on refusals
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumFundsTest`, corrected log label
