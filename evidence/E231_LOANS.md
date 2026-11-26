# E231 — Loans with daily interest, charged by the clock — VERIFIED

**Status: VERIFIED. M3's first system where time costs something: a loan accrues interest on each day rollover and
can be repaid.**

## 1. What exists
`UDecorumEconomySubsystem`:
- `TakeLoan(Amount, TermDays, DayNow)` — refused if one is outstanding; credits the money; sets a due day
- `RepayLoan(Amount)` — pays `min(request, money, balance)` and returns what was actually paid
- `ChargeDailyInterest()` — adds `ComputedInterest(Balance, DailyInterestPercent)` (default 5%/day)
- `ComputedInterest(Balance, Percent)` — **pure static**, **rounded up**: `(Balance × Percent + 99) / 100`
- loan state (`loan_balance`, `loan_principal`, `loan_due_day`) persisted through Core's meta table
- the game mode charges interest **when the day changes** (`ClockLastDay`), so the clock drives the debt

## 2. The rounding rule, stated
Money is whole dollars (E230), so a fraction of a dollar must resolve one way. **Round up**: a $1 debt at 5%/day
owes **$1**, not $0 — otherwise small debts would never accrue and the bank would be lending for free.

## 3. Evidence
Suite — `Decorum.Economy.Loans`, **21 → 22**:
```
no balance, no interest            0
zero rate, no interest             0
5% of 200                          10
5% of 33                           2   (ceiling of 1.65)
a 1 dollar debt still accrues       1
20% of 500                          100
```
Runtime, integration through the clock:
```
[DecorumLoan] taken=1 money=1000 balance=500 dueDay=6
[DecorumEconomy] day 2 began; interest 25, balance 525
[DecorumEconomy] day 3 began; interest 27, balance 552
[DecorumLoan] repaid=552 balance=0 money=448
[DecorumLoan] LOAN PASS
```
Two day rollovers, two charges (25 then 27 — the second reflects interest on interest), then full repayment.

## 4. What this does not do
- **No consequence for the due day.** `LoanDueDay` is recorded and surfaced in logs, but nothing happens when it
  passes: no default, no penalty, no bank reaction.
- **No way for a player to take or repay a loan.** The bank teller does not offer either; only the harness and
  Blueprint calls reach these functions.
- **No UI.** A player cannot see a balance or a due date.
- **Interest only accrues while playing** and only when the day changes in the tick; a save left for a week accrues
  nothing.
- **Persistence of the loan is unproven** — it is written to meta, but no restart test yet reads it back.

## 5. Honest limits
- The 5%/day rate is arbitrary; at that rate a $500 loan doubles in about two weeks, which may be far too punitive
  for a narrative game and has not been tuned against chapter length.
- One loan at a time; no principal/term enforcement beyond the due day.
- The QA money hook (`SetMoneyForQa`) was used to set a clean baseline, so this proves the loan maths, not a player
  journey.
- Interest is charged in whole days only; there is no per-hour accrual.

## 6. Next
Give the due day teeth and the player a door: bank teller offer → `TakeLoan`, a repayment station → `RepayLoan`,
and a **late-payment consequence** so `LoanDueDay` means something. Then prove loan persistence across a restart.

## Files
- `Source/DecorumEconomy/Public/DecorumEconomySubsystem.h`, `Private/…cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — day-rollover charging, `-DecorumLoanTest`
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — `Decorum.Economy.Loans`
