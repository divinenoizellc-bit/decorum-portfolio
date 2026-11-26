# E160 — Cues follow the volume, and zero means silence — VERIFIED

**Status: VERIFIED by a staged volume test. The audio settings story is now complete.**

## 1. The gap
E159 scaled the ambience bed only. The door thunk, the purchase chime and the dialogue blip still played at **full volume** no matter what the setting said — and at 0 % the bed went silent while cues kept firing.

## 2. What changed
`PlayCue` now:
- returns early with `cue N muted (volume 0)` when the scale is zero — silence rather than ignoring the setting;
- plays at `max(0.05, VolumeScale)` otherwise, so cues follow the master setting but never vanish at very low non-zero values.

## 3. Verified — `-DecorumMuteTest` stages the volume
```
[DecorumMute] at volume 1.00 cue played
[DecorumAudio] cue 2 muted (volume 0)
[DecorumMute] at volume 0.00 cue should be muted
[DecorumMute] at volume 0.50 cue played
```
Three volume states, three correct outcomes: audible, muted, audible-and-scaled.

## 4. Gates
```
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
EDITOR SUITE     16/16
```

## 5. Honest limits
- Still **nothing listened to**: the mute is proven by a log line and the skip path, the scaling by the parameter passed to `PlaySound2D`.
- Cues and the bed share one master scale; there is no per-bus mix (dialogue vs effects vs music).
- The 5 % floor on cue volume is a guess — a cue at 1 % setting may still be louder than intended.
- The setting lives in the save, so a new game starts at 100 % again.

## Files
- `Source/Decorum/Private/DecorumAudioSubsystem.cpp` — cue scaling + mute path
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumMuteTest`
