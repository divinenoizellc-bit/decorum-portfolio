# E256 — Certification hardening: controller loss, UI fallback, save integrity

**Status: three items done, all suite-proven. Suite is now 30/30.**

## 1. Losing the only controller pauses the game
A console player can unplug or switch off the only controller mid-game; leaving the world running with no way to act
is a quality-bar failure.
- `FDecorumInputHealth::ShouldPauseOnGamepadLost(had, has, alreadyPaused)` — pure rule, no device needed.
- The game mode polls once a second with `UInputDeviceSubsystem::GetMostRecentlyUsedInputDeviceId(..., Gamepad)`; when
  a pad was present and is gone it logs `[DecorumInput] the last gamepad disconnected; pausing` and calls `TogglePause()`.
- Keyboard-only players are never force-paused (the rule requires a prior gamepad).
- Tests: losing the pad pauses; already-paused is not toggled twice; one remaining pad keeps playing; keyboard-only is
  never paused.

## 2. A missing UI string renders as its key
The HUD's string table returns a built-in English fallback for known keys; an unknown key used to return an **empty
string**, which renders as a blank control. It now returns the key itself, so a missing localisation is visible and
searchable instead of invisible.
- Tests: every key the HUD uses has a non-empty pattern; an unknown key is non-empty and equals the key.
- The previous test asserted the old "returns nothing" contract and was updated deliberately.

## 3. Save integrity: a damaged journal is replaced by the previous good one
The store already wrote `<db>.prev` and a `<db>.sha` sidecar on a clean close (E211/E212) — the behaviour was never
tested. The new `Decorum.Core.SaveIntegrity` test:
1. opens a QA namespace, writes a meta value, closes (writes sidecar + backup);
2. **damages the live SQLite file in place** (XOR every 97th byte);
3. re-opens a fresh store and requires it to open, answer a meta read, and return the last clean value.
It passes, so checksum rejection and backup restore are proven rather than assumed. The test cleans its files up.

## 4. Suite
```
30/30 (0 failures)
  Decorum.Core.SaveIntegrity      corrupt-file recovery
  Decorum.Input.Health            controller-loss pause rule (4 assertions)
  Decorum.Ui.Fallback             key fallback (12 assertions)
  Decorum.Ui.SafeZone             title-safe margins (E255)
```

## 5. Honest limits
- The disconnect rule is tested as a pure function; no physical controller exists on this machine, so the poll path itself is exercised only by compilation and code review.
- The pause is triggered by **loss of the last gamepad**, not by "no input for N seconds": a player who switches to keyboard is not paused, by design.
- Save-integrity covers a byte-level corruption with an intact sidecar; a missing sidecar is handled by a different branch (record the hash once) that the test does not exercise.
- The UI fallback returns the key verbatim, which is visible but not localised text.

## 6. Remaining
- Rebuild the packaged build and re-run the gates on this code.
- Finish the pad movement/jump proof (movement component does not act on `bPressedJump` in the harness window).

## Files
- `Source/Decorum/Public/DecorumInputHealth.h`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `PollGamepadPresence`
- `Source/Decorum/Private/DecorumUiStrings.cpp` — key fallback
- `Source/DecorumEditorTools/Private/Tests/DecorumCertificationTest.cpp`
- `Source/DecorumEditorTools/Private/Tests/DecorumSaveIntegrityTest.cpp`
