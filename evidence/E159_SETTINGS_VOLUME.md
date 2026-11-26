# E159 — Volume setting: adjustable in the pause menu, persisted across restarts — VERIFIED

**Status: VERIFIED end to end, including persistence proven by a two-launch test.**

## 1. The gap
The ambience started playing two rounds ago and there was **no way to turn it down**. The pause menu offered resume and quit only.

## 2. What was built
- `UDecorumAudioSubsystem::SetVolumeScale(0..1)` — applies to the live ambience component (`0.18 × scale`) and to every future bed it spawns.
- `ADecorumGameMode::AdjustVolume(±0.1)` — clamps 0..1, applies immediately, and **persists to the save** via `SaveMetaString("settings_volume")`; restored on startup via `LoadMetaString` and applied.
- Input: `-` / `=` and **D-pad down/up** (`VolumeDown`/`VolumeUp`).
- Pause menu shows `VOLUME  -  /  +  60%`, from `ui_strings.json`.
- `Tools/run_packaged.ps1` gained `-KeepSave` so a restart can be tested without wiping the save — which is exactly what invalidated my first persistence attempt.

## 3. Verified — two launches
```
run 1 (-DecorumVolumeTest):  volume at start=1.00 → volume=0.60 → after adjust=0.60
run 2 (-KeepSave, TitleTest): restored volume=0.60
                              [DecorumAudio] volume scale -> 0.60
```
The change is written to the save and applied on the next launch before the ambience starts.

Visual: `requirements/shots/PauseVolume_E159.png` shows `VOLUME - / + 60%` in the pause menu — and that 60 % is the **persisted** value, not the default.

## 4. A test bug found and fixed
The first persistence check "failed": run 2 came back at 1.00. The cause was my own launcher — it deletes `*.sqlite*` before every run to guarantee clean state, so the setting was wiped between launches. Added `-KeepSave`; the test then passed. **A persistence test that clears its own fixture proves nothing**, and that is worth remembering.

## 5. Gates
```
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
EDITOR SUITE     16/16
```

## 6. Honest limits
- Only the **ambience bed** is scaled, not the cues (door, chime, blip) — those still play at full volume. A real mixer needs per-bus control.
- Volume steps are fixed at 10 %; no fine control, no mute toggle.
- The setting lives in the **save**, so starting a new game resets it to 100 %.
- Nothing about the audio was listened to; the scale is verified by log values and the component multiplier, not by ear.

## Files
- `Source/Decorum/Public/DecorumAudioSubsystem.h`, `Private/…cpp` — `SetVolumeScale`
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/…cpp` — `AdjustVolume`, restore, `-DecorumVolumeTest`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp`, `Config/DefaultInput.ini` — bindings
- `Source/Decorum/Private/DecorumHud.cpp`, `Content/Story/ui_strings.json` — pause line
- `requirements/shots/PauseVolume_E159.png`
