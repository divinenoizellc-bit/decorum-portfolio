# E134 — Pause now stops world time, and the panel still draws — VERIFIED

**Status: VERIFIED. Closes the two gaps E133 left.**

## 1. The gaps
E133's pause only blocked input: **the world kept simulating**. And the pause binding was not marked to run while paused, so with a real engine pause the player could not have resumed.

## 2. What changed
- `UGameplayStatics::SetGamePaused(this, bPausedByUser)` — a genuine engine pause, not just input suppression.
- `Controller->SetTickableWhenPaused(true)` — the controller keeps ticking so its input can be processed.
- `PauseBinding.bExecuteWhenPaused = true` — `Esc` / `Start` works while the world is frozen.
- The test harness now schedules its follow-up on `FTSTicker` (the core ticker), because **world timers do not run while paused** — the test would otherwise deadlock waiting for a timer that can never fire.

## 3. Verified in the packaged build
```
[DecorumPause] paused (world time 6.00, paused=1)
[DecorumPause] menu capture: …/PauseMenu.png (world clock frozen at 6.00)
[DecorumPause] after 8.0 s of real time the world clock is 6.00 (was 6.00, delta 0.000)
[DecorumPause] save-and-quit: saved=1 at V(X=-20251.24, Y=7305.77, Z=-224.95)
process exit code = 0
```
- `paused=1` — the engine reports the world paused.
- **delta 0.000** across two seconds of real time — time genuinely stopped.
- Save-and-quit still completed **while paused**, proving the core ticker path works.
- Capture `requirements/shots/PauseMenu_paused_E134.png` — the panel renders over the frozen world, so the player is not stuck staring at nothing.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 5. Honest limits
- **Pause while driving the car is untested.** The binding lives on `ADecorumPlayerController`, which persists across pawn changes, so the code path is pawn-independent — but that is reasoning, not evidence.
- Pausing stops time for **everything tickable**, including the countdown of any future timed content; if timed gameplay is added, it must use real-time clocks where pausing should not apply.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `SetGamePaused`, ticker-based test, frozen-clock logging
- `Source/Decorum/Private/DecorumPlayerController.cpp` — `bExecuteWhenPaused`
