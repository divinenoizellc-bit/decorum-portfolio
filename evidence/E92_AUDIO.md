# E92 — Audio exists: synthesised cues wired to doors, dialogue and purchases — VERIFIED (with a stated limit)

**Status: VERIFIED for the code path and asset generation. Audible output is NOT verified — every test runs `-nosound`.**

## 1. What the probe found
`Tools/probe_audio.py`:
```
/Engine/EngineSounds      2  (WhiteNoise, 1kSineTonePing)
/Engine/EditorSounds     17  (editor UI sounds)
/Game/Decorum             0
/Game/CitySampleCrowd     0
TOTAL: 19, all engine/editor test tones
```
The project had **no audio assets whatsoever**. Rather than ship silence, the game now **generates its own PCM at runtime**.

## 2. The subsystem
`UDecorumAudioSubsystem : UGameInstanceSubsystem`
- `Synthesize(Frequencies, Duration)` builds a `USoundWaveProcedural` at 48 kHz, mono: stepped frequency (so a two-note cue reads as two notes), 20 ms attack, exponential decay, ±0.35 amplitude, submitted via `QueueAudio`.
- `PlayCue()` for the three events, played with `UGameplayStatics::PlaySound2D`.
- Counters `GetSubmittedBytes()` / `GetPlayedCount()` so a headless run can prove the path executed.

| Cue | Sound | Wired at |
|---|---|---|
| `DoorThunk` | 96 → 62 Hz, 220 ms | `ADecorumDoor` when a door opens |
| `PurchaseChime` | 660 → 880 Hz, 300 ms | `ADecorumKeyVendor` on a successful purchase |
| `DialogueBlip` | 620 Hz, 50 ms | `ADecorumNpc` each time a line is served |

## 3. Proof — the walkthrough
```
[DecorumAudio] subsystem ready (48000 Hz, synthesised cues).
[DecorumAudio] cue 0 played (1 total, 21120 PCM bytes).      ← door
[DecorumWalk] RECEIVING BEAT PASS
[DecorumAudio] cue 2 played (2 total, 25920 PCM bytes).      ← dialogue
[DecorumWalk] NPC BEAT PASS  ×4
[DecorumAudio] cue 1 played (6 total, 69120 PCM bytes).      ← purchase
[DecorumWalk] PURCHASE BEAT PASS
```
The premises sweep played **7 door cues**, the cast walk **9 dialogue blips** — cue sizes grow by exactly the expected bytes each time.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS (7 door cues)
SLICE   6 beats PASS (door + 4 dialogue + purchase cue)
CAST    CAST PASS (9 blips)
```

## 5. The limit, stated plainly
Every verification run uses `-nosound`. What is proven is that PCM is generated and submitted to the audio device through the real playback path. **What is not proven is that a human hears it** — that needs a run with audio on a machine with a sound device. The tones are also synthetic placeholders, not designed sound.

## Files
- `Source/Decorum/Public/DecorumAudioSubsystem.h`, `Private/DecorumAudioSubsystem.cpp`
- `Source/Decorum/Private/DecorumDoor.cpp`, `DecorumNpc.cpp`, `DecorumKeyVendor.cpp`
- `Tools/probe_audio.py`
