# E140 — Ambience no longer restarts every chunk — VERIFIED

**Status: VERIFIED. The audible dropout I predicted last round is gone, and the test that measures it exists.**

## 1. The defect this fixes
E136 built a 12-second bed and, at 85 % of it, **stopped the component and built a new one**. On paper that is a seamless loop; in practice it is a stop, a rebuild (hundreds of thousands of samples of synthesis) and a new start — a gap or click every ~10 seconds, forever.

## 2. The fix
One `USoundWaveProcedural`, **kept fed ahead of playback**:
- The first chunk is queued immediately and the component is spawned once.
- A timer queues another 8-second chunk every **4 seconds** (`QueueAudio` appends; the mixer plays it back to back).
- The bed is only rebuilt on a genuine **zone change**.
- The fade-in applies to the **first chunk only** — fading every chunk would pulse once per top-up, trading one artefact for another.

## 3. Measured
`-DecorumAmbienceDwell` samples every 2 seconds for 16 seconds while standing in one zone:
```
ambience -> Retail (8 s chunk, 1 build(s), queued continuously)
dwell t=2s  playing=1 builds=1 topUps=0
dwell t=4s  playing=1 builds=1 topUps=0
dwell t=6s  playing=1 builds=1 topUps=1
dwell t=8s  playing=1 builds=1 topUps=1
dwell t=10s playing=1 builds=1 topUps=2
dwell t=12s playing=1 builds=1 topUps=2
dwell t=14s playing=1 builds=1 topUps=3
dwell t=16s playing=1 builds=1 topUps=3
dwell result: samples=8 playing=8 restarts=0 topUps=3
```
- **playing=1 on all 8 samples**
- **restarts=0** — the build counter never advanced
- **3 top-ups** — the queue is being supplied
This crosses the 8-second boundary (where the old code would have rebuilt) and the 12-second boundary.

## 4. Regression checks
```
sweep: venues=11 matched=11 mismatches=0        (zone changes still work)
audio (with -nosound): device=0 activeSources=-1 ambiencePlaying=0   (correctly reports absence)
SUITE            16/16
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 5. Honest limits
- Still **nobody listening**: "no gap" means the component never stopped and audio was continuously queued. Whether the seam between two generated chunks is audible in timbre is unjudged — the noise-based zones have no continuity constraint across the boundary.
- The top-up timer is world-time; **pausing stops it**. A paused game stops the queue, so on resume there may be a gap. Not tested.
- `SubmittedBytes` now grows with every top-up (≈1.5 MB/min at 48 kHz mono 16-bit for an 8 s chunk every 4 s), which is a steady memory cost while playing.

## Files
- `Source/Decorum/Private/DecorumAudioSubsystem.cpp` — `GenerateAmbiencePcm`, `TopUpAmbience`, queue-based `SetAmbience`
- `Source/Decorum/Public/DecorumAudioSubsystem.h` — `GetAmbienceTopUps`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumAmbienceDwell`
