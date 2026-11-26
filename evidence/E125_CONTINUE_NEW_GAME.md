# E125 — Continue / new game at launch — VERIFIED (logic + disk state)

**Status: VERIFIED by packaged runs. The on-screen prompt's rendering was not captured visually this round — its state machine is proven by logs.**

## 1. Why this was needed
Until now the game always resumed and the **only way to start over was deleting the SQLite file by hand**. A gold build needs the choice, and it must not destroy a story by accident.

## 2. What was built
- **`UDecorumCoreSubsystem::HasSave()` / `StartNewGame()`** — new game **archives** the journal next to itself (`Decorum_player.sqlite.<timestamp>.bak`) and opens a fresh store in the same namespace. Nothing is deleted.
- **`UDecorumNarrativeSubsystem::ResetProgress()`** and **`UDecorumEconomySubsystem::ResetMoney()`** — a clean slate (money back to the 500 baseline).
- **`ADecorumGameMode`** — `bAwaitingChoice` blocks movement and look while the choice is up; `ChooseContinue()` / `ChooseNewGame()` resolve it; new game also returns the pawn to the `PlayerStart`.
- **HUD** — a near-opaque panel with `CONTINUE — E` and `NEW GAME — N` (both strings live in `ui_strings.json`, so they are localisable).
- **Input** — `E` (existing Interact) continues, new `N` action starts over.
- **`-DecorumChoose=continue|new`** — answers the prompt for headless tests. Harness modes never see the prompt at all.

## 3. Verification (packaged build)
| Test | Result |
|---|---|
| No save present | **0 choice lines** — no prompt |
| `-DecorumChoose=continue` with a 9-scene save | `story found: continue (E) or new game (N)` → `restored 9 scene(s)` · `active chapter 23` → `continue: story kept` |
| `-DecorumChoose=new` with the same save | `NEW GAME: archived=1` · `progress reset for a new game` · archive `Decorum_player.sqlite.20261123_062811.bak` **on disk** · fresh `Decorum_player.sqlite` recreated |
| All-cast harness run | No choice lines — harnesses are exempt |

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 5. Honest gaps
- **The prompt was not photographed.** The HUD code is compiled and its state machine is verified, but the panel needs a windowed capture to be seen — next round.
- The choice appears **after** loading the map (the world is already up behind the panel), not on a separate title screen. That is fine for this build; a real title screen is content work.
- Reload mid-conversation is still untested (E124 note).

## Files
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h`, `Private/DecorumCoreSubsystem.cpp`
- `Source/DecorumNarrative/…NarrativeSubsystem.{h,cpp}` · `Source/DecorumEconomy/…EconomySubsystem.h`
- `Source/Decorum/Private/DecorumGameMode.cpp`, `DecorumHud.cpp`, `DecorumPlayerCharacter.cpp`
- `Config/DefaultInput.ini` (`NewGame` = N) · `Content/Story/ui_strings.json`
