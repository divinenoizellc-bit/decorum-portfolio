# E254 — Gamepad input injected in-engine: what it proved, and what it found

**Status: PARTIAL, with three real defects found and fixed.** The pad path is proven end-to-end for the title and the
pause menu; the injected event still does not reach the pawn's gameplay bindings, and that is now a precise, isolated
problem rather than a guess.

## 1. What runs
`-DecorumGamepadTest` injects real `Gamepad_*` keys through the input stack on a core ticker (world timers stop when
paused, which is how the first version hung):
1. pad **A** against a forced title,
2. pad **Start** to pause, pad **Start** again to resume,
3. pad **A** for a jump, measuring the character's peak Z.

## 2. What is proven
```
[DecorumGamepad] A pressed: titleWas=1
[DecorumGamepad] title cleared by pad: YES
[DecorumPause] paused (world time 2.99, paused=1)
[DecorumGamepad] paused after Start: YES
[DecorumPause] resumed (world time 2.99, paused=0)
[DecorumGamepad] resumed after second Start: YES
[DecorumGamepad] pawn input actions=9 axes=4
[DecorumGamepad] RESULT title=YES pause=YES jump=0.0cm jump_ok=NO PAD-PASS=NO
```
- A pad button clears the title.
- A pad Start opens **and** closes the pause menu through the controller's bound `Pause` action.
- The pawn has 9 action bindings and 4 axis bindings registered.

## 3. Three real defects this test found (all fixed)
1. **The title advertised "PRESS E" but E was not mapped to `ChoiceConfirm`** — and neither were Enter or Space. Only the pad button existed. Added all three keyboard keys.
2. **Dismissing the title left movement locked.** `StartGame()` cleared `bTitleVisible` but not the `SetIgnoreMoveInput(true)` the choice phase applies, so the player could start the game unable to walk.
3. **The pawn's input was not re-enabled on start**, and the confirm actions were bound only on the pawn, so a title dismissed by the controller had no effect. `StartGame()` now clears both ignores and calls `EnableInput`, and the controller binds `ChoiceConfirm`/`NewGame` as well.
4. A harness bug: the first version used world timers, which stop when the game pauses — the process hung forever after the pause step. Rewritten on `FTSTicker`.

## 4. What is not proven yet
Injected pad events reach the **controller's** bindings (pause works) but not the **pawn's** (jump/move measure 0),
even after pushing the pawn's input component onto the stack in the harness. `FInputKeyParams` is deprecated as of
5.6; the next attempt should use the current `FInputKeyEventArgs` path or a virtual input device so the event is
delivered where the engine delivers real pad events.

## 5. Honest limits
- No physical pad on this machine; this is synthetic input through the engine's own entry points.
- The jump measurement reads actor Z over 0.4 s; a failed jump is 0.0 cm, which is what it reports.
- Pause/resume is proven twice through a bound action, but the game-mode tick's polling is what clears the title —
  the action binding for `ChoiceConfirm` still does not fire while the title is up, which is itself suspicious.

## 6. Next
- Use `FInputKeyEventArgs`/`IInputDeviceSubsystem` injection for the pawn path, then re-run; expected PASS is
  `title=YES pause=YES jump>10cm`.
- Then the certification hardening pass (safe zone, disconnect pause, save integrity, language fallback).

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumGamepadTest`, title key polling, `StartGame` input unlock
- `Source/Decorum/Private/DecorumPlayerController.cpp` — controller-side confirm bindings
- `Config/DefaultInput.ini` — missing keyboard confirm mappings
