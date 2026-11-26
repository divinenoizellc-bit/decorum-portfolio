# E234 — The bank tells the player when the rate doubles — VERIFIED

**Status: VERIFIED. The last information gap in the debt system is closed: the desk prompt states the balance,
the due day, the days remaining, and — once late — that it is overdue and at what rate.**

## 1. What the player sees
```
day 1   E   Repay $2000 - due day 6 (5 days left)
day 4   E   Repay $2000 - due day 6 (2 days left)
day 7   E   Repay $2000 - OVERDUE by 1 day (rate 4%/day)
```
and before borrowing:
```
E   Take a loan ($2000, 5 days at 2%/day)
```

## 2. How it is built
`ADecorumBankTeller::FormatLoanPrompt(Balance, DueDay, DayNow, BasePercent)` is a **pure static**, so every wording
case is testable; `DescribeOffer()` supplies the live values from the economy and clock.

## 3. Evidence
**Suite 22 → 23** — `Decorum.Ui.LoanPrompt`:
```
future due date counts days left      E   Repay $2000 - due day 6 (2 days left)
single day reads day not days         E   Repay $2000 - due day 6 (1 day left)
due today warns about tomorrow        E   Repay $2000 - due today (doubles tomorrow)
overdue states the doubled rate       E   Repay $2000 - OVERDUE by 2 days (rate 4%/day)
```
**Runtime**, three clock states in one run: `DUE-PROMPT PASS`.

## 4. Honest limits
- The prompt still appears only if the **teller wins interaction selection**; the E227 ranking helps but no test
  covers the bank's desk specifically.
- **Overdue still has no consequence beyond the rate.** The prompt now warns, but nothing else happens — no refusal,
  dialogue or collection.
- The **"due today" wording is unit-tested only**; no runtime run has landed exactly on the due day.
- The overdue line hard-codes `BasePercent * 2`; if the multiplier ever moves into the economy, the two will drift.
- **Log evidence only** — no screenshot of the desk prompt.
- The rate/term numbers a player reads are still untuned (E233).

## 5. State of the economy thread
Time costs something, the cost is visible, the debt survives restarts, and every refusal now explains itself. That is
enough to close the economy for M3. Remaining economy work — collection, consequence, tuning against real play
length — belongs to M4/M5 where content can exercise it.

## Files
- `Source/Decorum/Public/DecorumBankTeller.h`, `Private/…cpp` — `FormatLoanPrompt`, `DescribeOffer`
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — `Decorum.Ui.LoanPrompt`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumDuePrompt`
