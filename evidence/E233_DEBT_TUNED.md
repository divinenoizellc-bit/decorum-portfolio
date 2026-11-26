# E233 — One loan path, a defensible rate, and overdue proven in play — VERIFIED

**Status: VERIFIED. The three follow-ups E232 named are done, and the debt system now has a rate someone could
defend and a consequence that fires in the running game.**

## 1. One path, not two
The teller's old one-time gift fallback is **removed**. The desk now only lends or accepts repayment:
```
if (Economy->HasLoan()) { RepayLoan(money); return paid > 0; }
if (TakeLoan(...))     { return true; }
return false;
```
A player either borrows or repays; there is no state in which the bank silently gifts money.

## 2. A rate with reasoning, not a guess
`DailyInterestPercent` is **2%/day** (was 5%), with the argument recorded in the header:
- 5%/day on the $2000 offer cost **$100 a day** and doubled the debt in about two weeks — a payday-lender trap
- 2%/day over the desk's 5-day term is a **~10% cost of credit**, which a story can plausibly attach to and a player
  can repay from a couple of days' work
- overdue doubles it to **4%/day**
`DefaultDailyInterestPercent` is a named constant, and the suite pins both it and the doubling.

## 3. Overdue, exercised in play (not just arithmetic)
```
[DecorumOverdue] loan=2000 dueDay=6 day=1 rate=2
[DecorumEconomy] day 7 began; interest 80, balance 2080
[DecorumOverdue] after overdue day: balance=2080 day=7 effectiveRate=4
[DecorumOverdue] OVERDUE PASS (balance grew from 2000 to 2080)
```
The loan is due on day 6; jumping the clock to day 7 charges **80** — exactly `2000 × 4%`, the doubled rate.

## 4. Regression
```
SUITE 22/22
SLICE PURCHASE BEAT PASS · money=300 · Sequence complete.
```

## 5. Honest limits
- The rate is now **defensible but still invented**: no play-test has measured whether a player can earn $2000 in
  five in-game days, so the term may be impossible rather than generous.
- Removing the gift path means a player who **cannot** repay has no relief valve; the debt simply grows.
- Overdue still has **no other consequence** — no bank refusal, no dialogue, no collection. The only cost is more
  interest.
- The overdue harness jumps the clock directly; a player reaching day 7 by playing has not been observed.
- `LoanDueDay` is stored but the desk's prompt never shows it — a player cannot see when the rate doubles.

## 6. Next
Surface the due day in the bank prompt (`due day 6 — 2 days left`), which is the last piece of information a player
needs to make a decision the system already models.

## Files
- `Source/Decorum/Public/DecorumBankTeller.h`, `Private/…cpp` — one path
- `Source/DecorumEconomy/*/DecorumEconomySubsystem.*` — 2%/day, named default
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumOverdueTest`
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — rate pinned
