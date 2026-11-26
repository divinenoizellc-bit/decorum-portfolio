# E249 — Choice panel photographed, and a conversation interrupted mid-way resumes at the same line

**Status: VERIFIED (packaged for the screens, editor and packaged for the reload).** Two audit items were open on
*evidence*, not on implementation: the continue/new-game panel had never been photographed after the title work, and
`npc:<id>:line` persistence had never been exercised across a relaunch.

## 1. Choice panel
The title harness gained a mode: `-DecorumTitleShot=choice` photographs the title, calls the same `StartGame()` the
player's key press calls, waits one frame, photographs the choice panel, then quits.
```
[DecorumTitleShot] captured …/Title_Shot.png
[DecorumTitleShot] captured …/Choice_Shot.png (awaitingChoice=1)
```
- `requirements/shots/Title_E249.png` — opaque **DECORUM · A CITY THAT KEEPS ITS RECEIPTS · PRESS E OR GAMEPAD A TO BEGIN**.
- `requirements/shots/Choice_E249.png` — **CONTINUE — E or A** / **NEW GAME — N or X**, both opaque and centred.

## 2. Mid-conversation reload
No new persistence code was needed: `ADecorumNpc::Interact` already writes `npc:<id>:line` on every line and
`BeginPlay` already restores it. What did not exist was a test. Two harness modes now drive the pair:

```
run A  -DecorumTalkReload=3        → [DecorumTalkReload] before save: npc=npc_d30 line=48
run B  -DecorumTalkReloadCheck     → [DecorumNpc] npc_d30 restored at line 48
                                     [DecorumTalkReload] after reload: npc=npc_d30 line=48
```
Same NPC, same line index across a full process restart. Other cast members restored their own lines in the same run
(`npc_stone restored at line 45`, `npc_clay 15`, `npc_passenger 15`), so the path is general rather than special-cased.

## 3. Honest limits
- The harness calls `Interact()` directly; it does not prove a **player key press** mid-conversation survives a reload, only that the recorded index does.
- Only `npc_d30` was driven by the harness; the other restores are observed, not exercised.
- The **line text on screen** is not restored — the index resumes, the HUD does not replay the last line.
- The line number is large (48) because earlier walk harnesses advanced the same conversation; the proof is equality across the relaunch, not the absolute number.
- The choice panel is photographed after a scripted `StartGame()`, not after a real key press (the input path is covered by earlier input tests, not by this shot).

## 4. Next
- Package and re-run every gate on the final code (the harness additions themselves do not change gameplay, but the package should match the tree).
- Record the genuinely blocked audit items (console certification, rigged character art, manual navigation bake) with their reasons and leave them documented.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumTitleShot=choice`, `-DecorumTalkReload=<n>`, `-DecorumTalkReloadCheck`
- `requirements/shots/Title_E249.png`, `requirements/shots/Choice_E249.png`
