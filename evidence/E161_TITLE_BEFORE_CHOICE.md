# E161 — A rendered windowed session, and the title-order bug it exposed — VERIFIED

**Status: VERIFIED. The first real rendered captures found a sequencing bug that headless runs had hidden.**

## 1. Why this round existed
Every run so far was `-NullRHI -nosound`. The game had never been looked at through the actual rendering path since the title screen landed, so I ran windowed, sounded captures.

## 2. What the rendered captures exposed
With a save on disk, the game showed the **continue/new-game panel immediately — the title screen never appeared**. Headless logs could not show that: the title test starts from a fresh save.

So the two paths were inconsistent:
- no save → title
- save → choice panel, no title

## 3. The fix
The choice no longer replaces the title; it is **deferred until after** it:
- `bChoicePendingAfterTitle` is set at start when a save exists;
- the HUD shows the title (it hides only for `-DecorumTitleShot`);
- pressing E or pad-A calls `StartGame()`, which either shows the choice ("title cleared; asking continue/new") or hands over control when there is nothing to ask.

## 4. Verified
Rendered capture with a save present — `requirements/shots/R4_TitleAfterSave_E161.png`: **DECORUM / A CITY THAT KEEPS ITS RECEIPTS / PRESS E OR GAMEPAD A TO BEGIN** over the dimmed street. Previously the same situation showed the choice panel.

State machine, from a packaged run:
```
[DecorumTitle] at start: visible=1 awaitingChoice=0
[DecorumTitle] calling StartGame()
[DecorumTitle] game started by the player
[DecorumTitle] after start: visible=0
```

## 5. Gates
```
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
EDITOR SUITE     16/16
```

## 6. Honest limits
- The venue-interior capture failed (`-DecorumShot=3` produced nothing); only the title and street states were captured with rendering.
- The frame-rate check I intended in windowed mode did not happen this round; the standing numbers are still from the earlier packaged profile runs.
- Two sound-on runs were made but nothing was listened to; sound-on only means the audio device was opened.
- The title test itself uses a fresh save, so it exercises the no-save branch; the save-present branch is evidenced by the screenshot, not by a state test.

## Files
- `Source/Decorum/Public/DecorumGameMode.h` — `bChoicePendingAfterTitle`
- `Source/Decorum/Private/DecorumGameMode.cpp` — deferral in `StartGame`
- `requirements/shots/R4_TitleAfterSave_E161.png`
