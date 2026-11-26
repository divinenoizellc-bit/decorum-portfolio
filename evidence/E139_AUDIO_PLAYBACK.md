# E139 — The ambience is actually playing on the audio device — VERIFIED

**Status: VERIFIED that a bed plays on a real device. Still not verified that it sounds good.**

## 1. What was unproven
E136/E137 proved that PCM was generated and zones switched — all runs used `-nosound`. "The game has ambience" was therefore a generation claim, not a playback one.

## 2. This environment does have audio
Running without `-nosound`:
```
LogAudio: Display: Creating Audio Device:  Id: 1, Scope: Shared, Realtime: True
LogAudioMixer: Display: Sample Rate: 48000
```
So the hardware is available and the question was answerable.

## 3. What was added
- `UDecorumAudioSubsystem::IsAmbiencePlaying()` — whether the ambience `UAudioComponent` reports playing.
- `HasAudioDevice()` / `GetActiveSourceCount()` via `FAudioDeviceHandle` (the engine returns a handle, not a pointer — the first attempt assumed a pointer and failed to compile).
- The ambience sweep now logs a single status line at the end.

## 4. Verified in the packaged build
```
audio: device=1 activeSources=1 ambiencePlaying=1
sweep: venues=11 matched=11 mismatches=0
ambience builds: 10
```
- `device=1` — the main audio device exists.
- `activeSources=1` — the mixer is mixing one source.
- `ambiencePlaying=1` — the component reports playing.

Generation → **playback** is now proven end to end.

## 5. Also caught this round
A repackage silently failed (`Error_UATNotFound`) leaving a **stale exe**, so an earlier run again reflected old code. The exe-vs-source timestamp check from E138 caught it; after a clean repackage (`exe 09:06` vs source `09:04`) the run showed the new status line.

## 6. Honest limits
- **Nobody listened.** Playing ≠ pleasant: level, timbre, phasing, and whether the 12 s restart is audible are unjudged.
- `activeSources=1` proves one source; it does not prove the *correct* bed was the one playing at that instant.
- The device was created in a headless (`-NullRHI`) session; a real windowed session may pick a different endpoint.

## 7. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
AUDIO            device=1 activeSources=1 ambiencePlaying=1
```

## Files
- `Source/Decorum/Public/DecorumAudioSubsystem.h`, `Private/…cpp` — playback/device queries
- `Source/Decorum/Private/DecorumGameMode.cpp` — status line in the sweep
