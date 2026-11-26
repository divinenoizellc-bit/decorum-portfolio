# E223 — The clock runs during play and the player can see it — VERIFIED

**Status: VERIFIED. The district clock is no longer inert infrastructure: it advances while the player plays and
it is drawn on the HUD. A screenshot and a log both show it.**

## 1. What changed
- **Live advancement** — `ADecorumGameMode::Tick` accumulates real seconds and advances one game minute every
  `ClockSecondsPerMinute` (6 s), rolling days over midnight. Persistence happens every 10 game minutes rather than
  every minute, because each write touches the save store.
- **HUD readout** — the clock is drawn top-right on a dark plate (`SATURDAY 09:10`), next to the existing
  chapter panel.
- **Stall switch** — `-DecorumTimeFrozen` keeps the clock still for tests that need deterministic time.
- **`AdvanceMinutes(Minutes, bPersist = true)`** — lets the live tick write less often.

## 2. Evidence
**Log** (60 s of play):
```
[DecorumTime] SATURDAY 09:00
[DecorumTime] +1 min -> SATURDAY 09:07
[DecorumTime] +1 min -> SATURDAY 09:08
[DecorumTime] +1 min -> SATURDAY 09:09
[DecorumTime] +1 min -> SATURDAY 09:10
[DecorumTime] flow step 1 at SATURDAY 09:10
[DecorumTime] flow done: SATURDAY 09:10 (screenshot requested)
```
Ten game minutes in one real minute — the 6 s/minute rate working.

**Screenshot** — `requirements/shots/ClockHud_E223.png`: the storefront scene with the HUD reading
**`SATURDAY 09:10`** in the top-right corner, and the chapter panel in its usual place.

**Suite** — **18/18**, so the pure-arithmetic clock gate still passes after the signature change.

## 3. What this proves and what it does not
**Proves:** time passes while playing at a known rate; the player can see it; the day rolls over (in arithmetic,
per E222's test); the clock persists across restarts (E222).
**Does not prove:**
- any **gameplay effect** of time — no shop closes, no NPC moves, no lighting shifts at dusk;
- that the rate is **good design** — 6 s/minute means an in-game hour is six real minutes, which is a guess and
  should be tuned against how long a chapter actually takes to play;
- HUD behaviour at other resolutions or when the panel wraps.

## 4. Honest limits
- Day/night lighting is unchanged: the sky does not care what the clock says.
- Nothing reads `IsBusinessHours` yet.
- Time only moves forward through the tick; sleeping or waiting is not implemented.
- The persistence cadence (every 10 game minutes) means a crash can lose up to 10 game minutes of clock, which is
  cosmetic today but would matter if time gated real consequences.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — tick advancement, `-DecorumTimeFlow`, `-DecorumTimeFrozen`
- `Source/Decorum/Private/DecorumHud.cpp` — clock readout
- `Source/DecorumCore/*/DecorumTimeSubsystem.*` — `bPersist` parameter
- `requirements/shots/ClockHud_E223.png`
