# E155 — Title screen — VERIFIED (visual + state); gates partially re-verified

**Status: VERIFIED for the title itself. Packaged gate re-runs were interrupted by an external console signal this session and are reported as a gap, not as passes.**

## 1. What was missing
A new player launched straight into the world with a chapter panel in the corner — no title, no moment of arrival, no way to know the game had begun.

## 2. What was built
- `ADecorumGameMode::bTitleVisible` (default true) with `IsTitleVisible()` and `StartGame()`.
- The HUD draws a full-screen title over the live world: **DECORUM**, subtitle **A CITY THAT KEEPS ITS RECEIPTS**, and **PRESS E OR GAMEPAD A TO BEGIN**.
- First press of **E** (`Interact`) or **gamepad A** (`ChoiceConfirm`) calls `StartGame()` and hands control to the player.
- Strings come from `ui_strings.json` (15 keys) with fallbacks, so the title is localisable like everything else.
- **Harness modes start with the title hidden** (`-Decorum…` flags), so all self-tests still run; `-DecorumTitleShot` and `-DecorumTitleTest` are exempted.

## 3. Verified
Visual evidence — `requirements/shots/TitleScreen_v2_E155.png` shows the title over the dimmed D30 street, with the bench, planters and storefront visible behind it.

State transition, from a packaged run:
```
[DecorumTitle] at start: visible=1 awaitingChoice=0
[DecorumTitle] calling StartGame()
[DecorumTitle] game started by the player
```
The first version rendered the prompt as a literal `\u24B8` escape; replaced with ASCII text and re-captured.

## 4. Two self-inflicted problems, both recorded
1. The harness exclusion initially hid the title for **every** `-Decorum` flag — including `-DecorumTitleTest`, so the test measured `visible=0`. Exempted the two title flags.
2. An early capture attempt used a stale exe because a repackage failed with `Error_UATNotFound`; the timestamp check caught it (this is now the **third** time that check has saved a false result).

## 5. The gap
After the final repackage (`exe 13:48:47` > source `13:47:06`, confirmed fresh), packaged runs began exiting with:
```
LogCore: Engine exit requested (reason: ConsoleCtrl RequestExit)
```
That is an **external console control event**, not a crash — the engine logs no fault. It affects *every* packaged run in this session regardless of mode, and several launch strategies (`Start-Process`, `cmd /c`, `start /wait`, `start /min`) were tried; one clean title test got through before it resumed.

**Therefore:** the premises sweep (13/13), packaged all-cast (38/38 · 83/83) and the suite were last verified on the **previous** build (E154), and were **not re-verified on this one**. The suite *was* re-run just now in the editor: 16/16 passing. The cast/ambience/save code was not touched this round — only HUD drawing, a bool, two input branches and two string keys — but "not re-verified" is the honest status.

## Files
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — title state, `StartGame`, harness exclusion, `-DecorumTitleTest`
- `Source/Decorum/Private/DecorumHud.cpp` — title overlay
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — E / pad A start
- `Source/Decorum/Private/DecorumUiStrings.cpp`, `Content/Story/ui_strings.json` — title, subtitle, start_prompt
- `requirements/shots/TitleScreen_v2_E155.png`
