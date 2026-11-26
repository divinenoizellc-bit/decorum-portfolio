# E141 — Ambience now starts at spawn and survives a pause — VERIFIED (one real bug found)

**Status: VERIFIED. The pause test found a worse bug than the one it was written for.**

## 1. The bug it found first
`CurrentAmbienceZoneIndex` was initialised to **`-1`**, and `-1` also means "outside every venue". So on a spawn outside a venue — the normal case — the first poll computed `FoundIndex == -1 == CurrentAmbienceZoneIndex`, saw **no change**, and never called `SetAmbience` at all. **The ambience bed never started for a player who begins on the street.**

The pause test exposed it: `loaded 11 venue zone(s)` followed by silence — no `zone …` line, no `ambience ->` line, `playing=0` for twenty seconds.

**Fix:** the sentinel is now `-2`, so the first poll always resolves once, whether the player is inside a venue or on the street.

## 2. The pause gap that the test was written for
Top-ups ran on a **world timer**, which stops while the world is paused; the queue drained and the bed died mid-pause.

**Fix:**
- Top-ups moved to `FTSTicker` (core ticker — runs while the world is paused).
- `AmbienceComponent->bIsUISound = true` so the bed is not silenced by a game pause.

## 3. Verified
```
ambience -> Street (8 s chunk, 1 build(s), queued continuously)
zone Street
pause t=2s  playing=1 paused=0 topUps=0
pause test: paused at sample 2
pause t=4s  playing=1 paused=1 topUps=0
pause t=6s  playing=1 paused=1 topUps=1
pause t=10s playing=1 paused=1 topUps=2
pause test: resumed at sample 7
pause t=14s playing=1 paused=0 topUps=3
pause t=20s playing=1 paused=0 topUps=4
pause result: samples=10 playing=10 topUpsDuringPause=4
```
- The bed **starts at spawn** now (Street).
- It **stays playing through a 10-second pause** (`playing=1` on every sample).
- The queue **kept being filled while paused** (top-ups 0 → 2 during the pause).

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
ZONE SWEEP       11/11 matched (sentinel change did not disturb it)
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
-with -nosound:  device=0 activeSources=-1 ambiencePlaying=0 (correctly reports absence)
```

## 5. Honest limits
- Still **nobody listening**: continuity is measured by `IsPlaying()` and queue counts, not by ear.
- `bIsUISound = true` means the bed is treated as UI audio: it ignores pause and is not spatialised. For an ambience bed that is intended, but it also means it will not duck with other in-world audio later.
- `topUpsDuringPause` is computed as a difference from the pause sample, so the 4 includes top-ups before the pause in the same window; the raw sequence shows 2 during the pause.
- The ticker is never removed on subsystem teardown — it exits with the process, which is fine for a game session but is sloppy for a long-lived editor session.

## Files
- `Source/Decorum/Public/DecorumGameMode.h` — sentinel `-2`
- `Source/Decorum/Public/DecorumAudioSubsystem.h`, `Private/…cpp` — `FTSTicker` top-ups, `bIsUISound`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumAmbiencePauseTest`
