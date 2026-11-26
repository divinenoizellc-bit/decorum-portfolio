# E127 — The continue/new-game choice is answerable on a pad — VERIFIED (bindings + test + capture)

**Status: VERIFIED. Closes the gap E126 found.**

## 1. The gap
E125 shipped the choice bound to keyboard `E` (continue) and `N` (new game) only. A pad player could reach every other interaction (E110) but **could not get past the first screen** — the choice blocks input until answered.

## 2. What was added
```
+ActionMappings ChoiceConfirm = Gamepad_FaceButton_Bottom   (A / Cross)
+ActionMappings NewGame       = N + Gamepad_FaceButton_Left (X / Square)
```
`ADecorumPlayerCharacter::ChoiceConfirmPressed()` calls `ChooseContinue()` when the prompt is up and does nothing otherwise, so the same button is harmless during play (it is not `Jump`'s binding).

Keyboard bindings are untouched: `E` still continues through the existing Interact handler.

## 3. Proof
**Bindings asserted in code** — `Decorum.Input.GamepadBindings` gained two assertions:
```
TestTrue("ChoiceConfirm is bound to a gamepad button", …)
TestTrue("NewGame is bound to a gamepad button", …)
SUITE 16/16 · EXIT CODE 0
```
**Seen on screen** — `requirements/shots/ChoicePanel_pad_E127.png`:
```
CONTINUE  —  E  or  A
NEW GAME  —  N  or  X
```
Both labels come from `ui_strings.json`, so localisation carries the pad hints too.

## 4. Packaged re-verification
Repackage exit code 0, then the packaged all-cast walk: **38/38 chapters · 83/83 scenes · ALL CAST PASS**.

## 5. Honest limit
The test proves the **mappings exist** and the handler is bound; no physical controller was available to press A or X. That limitation is the same as E110 and is not glossed over.

## Files
- `Config/DefaultInput.ini` — `ChoiceConfirm`, `NewGame` pad keys
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp`, `Public/…h` — `ChoiceConfirmPressed`
- `Source/DecorumEditorTools/Private/Tests/DecorumInputTest.cpp` — two assertions
- `Content/Story/ui_strings.json` — labels mention both inputs
