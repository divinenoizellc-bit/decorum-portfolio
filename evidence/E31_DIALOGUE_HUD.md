# E31 — Dialogue presenter + subtitle HUD — **VERIFIED (state path)**

**Status: VERIFIED** — every NPC line now flows to the player controller's dialogue presenter, the HUD draws it, and the path is proven in-game and by test.

## What was built
1. **`UDecorumDialoguePresenter`** — speaker, line, serial; serial bumps per new line so a HUD can tell a new line from a redraw.
2. **`ADecorumPlayerController::ShowDialogue`** — owns the presenter, replaces the line.
3. **`ADecorumHud`** — canvas-only subtitle plate (dark plate, cyan speaker, white line) at the bottom of the screen. No widgets or textures required.
4. **NPCs** write their spoken line through the controller; the game mode now sets `PlayerControllerClass` and `HUDClass` so the path exists in a real session.

## Proof — unit test
```
Decorum.Dialogue.Presenter → Result={Success} → EXIT CODE: 0
```
Asserts: presenter created on first line · speaker/line stored · serial bumps per line · a second line replaces the first.

## Proof — in-game (four speakers, one run)
```
[DecorumDialogue] Smoke: Count it against this. If it match, sign it. If it don't, come get me. (serial=1)
[DecorumDialogue] Delivery Driver: Shipment's in. Count it before I go. (serial=2)
[DecorumDialogue] Stone: You still counting other people's boxes? (serial=3)
[DecorumDialogue] D30: You're on the floor today. (serial=4)
```
With the receiving and purchase beats still passing in the same run.

## Honest limits
- The presenter/HUD **state path** is proven; the **rendered pixels are not** — the harness runs with `-NullRHI`, so no screenshot evidence exists. A windowed run is required to see the plate.
- Lines persist until replaced; there is **no timed dismissal, no skip, no voice audio** yet.
- The HUD is a C++ canvas HUD, not a UMG widget — the widget pass comes with the UI module work.

## Files
- `Source/Decorum/Public/DecorumDialoguePresenter.h`, `Private/DecorumDialoguePresenter.cpp`
- `Source/Decorum/Public/DecorumHud.h`, `Private/DecorumHud.cpp`
- `Source/Decorum/Public/DecorumPlayerController.h`, `Private/DecorumPlayerController.cpp`
- `Source/Decorum/Private/DecorumNpc.cpp`, `Private/DecorumGameMode.cpp`
- `Source/DecorumEditorTools/Private/Tests/DecorumDialoguePresenterTest.cpp`
