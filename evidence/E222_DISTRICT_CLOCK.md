# E222 — The district clock exists, runs, and survives a restart — VERIFIED

**Status: VERIFIED. M3's first infrastructure system after vehicles: one authoritative in-game time, tested at
three levels (pure arithmetic, suite gate, runtime + persistence).**

## 1. What was built
`UDecorumTimeSubsystem` (DecorumCore):
- `Day` (1 = the player's first Saturday) and `MinuteOfDay`
- `AdvanceMinutes()` with midnight rollover, forwards **and** backwards
- `GetClockString()` → `SATURDAY 09:05`
- `IsBusinessHours()` → 09:00–19:00 by default, configurable
- persistence through Core's meta table (`time_day`, `time_minute`)
- **pure statics** (`ApplyMinutes`, `FormatClock`, `WithinBusinessHours`) so the logic is testable without a game
  instance

## 2. Three levels of evidence
**(a) Suite gate — `Decorum.Time.Clock`** (suite grew 17 → **18**):
```
day rolls over at midnight          day 1 -> 2, 23:30 + 45 min = 00:15
two full days advance the counter    day 3 + 48 h -> day 5, same time of day
going back past midnight             day 2 - 30 min -> day 1, 23:40
formatting                           day 1 = SATURDAY, day 2 = SUNDAY, day 8 = SATURDAY
business hours                       09:05 inside, 20:00 outside
```
**The test immediately caught a real bug:** day 1 formatted as `FRIDAY 09:05` — the day-of-week arithmetic was
off by one. Fixed to `(Day + 6) % 7`. This is the first time in this project that a new subsystem was corrected by
an automated test before ever running in the game.

**(b) Runtime**:
```
[DecorumTime] SATURDAY 09:00
[DecorumTime] at start: SATURDAY 09:00 (businessHours=1)
[DecorumTime] +90 min -> SATURDAY 10:30
```

**(c) Persistence across a fresh process**:
```
[DecorumTime] SATURDAY 10:30      ← second process, save kept
[DecorumTime] at start: SATURDAY 10:30 (businessHours=1)
```

## 3. What this does and does not do
**Does:** keep one authoritative time; advance it on demand; answer "are shops open?"; survive reload.
**Does not:**
- advance on its own during play (no gameplay tick wired yet),
- appear in the HUD,
- drive NPC schedules, lighting or economy hours,
- model anything finer than minutes or further than a day counter.

## 4. Honest limits
- `IsBusinessHours` uses whole hours; 08:59 vs 09:00 is fine but minutes past closing are not modelled.
- Day-of-week is derived arithmetically, so it cannot express a scripted "today is a holiday".
- The persistence test proves round-trip through Core meta, not through a corrupted-save recovery path.
- The HUD does not show the clock, so a player cannot see this system yet.

## Files
- `Source/DecorumCore/Public/DecorumTimeSubsystem.h`, `Private/DecorumTimeSubsystem.cpp` (new)
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` (new, suite gate)
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumTimeTest` / `-DecorumTimeAdvance`
