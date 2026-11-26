# E232 — The bank lends and repays, overdue costs double, and two persistence bugs surfaced — VERIFIED

**Status: VERIFIED, and the round found two real bugs in durable state that only a two-run test could expose.**

## 1. What changed
- **The teller is a loan desk.** `Interact` now borrows (`TakeLoan`, 5-day term) when no loan exists, and repays
  `min(money, balance)` when one does. `DescribeOffer()` gives the prompt:
  `E   Take a loan ($2000, 5 days)` / `E   Repay the loan ($2000 left)`.
- **Overdue costs double.** `EffectivePercent(base, overdue)` and `IsOverdue(DayNow)`; `ChargeDailyInterest(DayNow)`
  uses the doubled rate once the due day has passed.

## 2. Two bugs the two-run test found
**Bug 1 — the loan credit was not journalled.** Run 1 left `money=2500, loan=2000`; run 2 restored
`balance=2000` but `money=500`. The player would owe the debt and lose the money. Fixed by crediting through
`AddFunds` with a unique reason (`loan_<day>_<amount>`), so the grant is a journal command.

**Bug 2 — restore replayed exactly one hard-coded grant.** The restore path only looked for
`econ:grant:auto_financing`, so any other grant was recorded and never replayed. Fixed generically:
`UDecorumCoreSubsystem::GetCommandIdsWithPrefix` + a loop that replays **every** `econ:grant:` command and credits
its recorded amount. This fixes the loan and every future grant.

## 3. Evidence
```
run 1  [DecorumBank] borrowed=1 money=2500 loan=2000 dueDay=6            BORROW PASS
run 2  [DecorumEconomy] restored loan balance=2000 due day 6
       [DecorumEconomy] grant loan_1_2000 restored (2000)
       [DecorumEconomy] restored money=2500 items=0 grants=1
       [DecorumBank] repaid 2000, balance 0, money 500                  REPAY PASS
```
Suite **22/22** (including `on time keeps the base rate`, `overdue doubles the rate`, `overdue interest on 2000 is
200`), and the M2 slice still buys its keys: `PURCHASE BEAT PASS money=300`, `Sequence complete.`

## 4. Honest limits
- The **overdue path was not exercised at runtime** — only through pure assertions. Raising the rate when the day
  passes is tested in arithmetic, not in play.
- **5%/day doubling to 10%/day is punitive to the point of being a design error.** A $2000 loan costs $200 a day
  overdue. This number has never been tuned against chapter length and is almost certainly wrong for a narrative game.
- The teller's **old one-time financing grant remains as a fallback** (the `AddFunds` branch), so a player could still
  receive a gift rather than a loan in some state — the two paths should be reconciled.
- Repayment pays what you can afford; a player with no money cannot progress the debt down, and no bank reaction is
  modelled.
- The QA money hook is still used by harnesses.

## 5. Next
Reconcile the gift/loan paths in the teller, tune the interest to something defensible (and record the reasoning),
and exercise overdue in play — set the clock past the due day in a harness and show the doubled charge.

## Files
- `Source/Decorum/Public/DecorumBankTeller.h`, `Private/…cpp`
- `Source/DecorumEconomy/*/DecorumEconomySubsystem.*` — overdue, journalled credit, generic replay
- `Source/DecorumCore/*/DecorumCoreSubsystem.*` — `GetCommandIdsWithPrefix`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumBankPersist`
