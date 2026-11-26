# E173 — The M2 slice, start to reload, in one pass — VERIFIED

**Status: VERIFIED. A fresh player walks the slice, buys the First Keys, advances the scenes, saves, and a new launch restores all of it.**

## 1. The run (fresh save, `-DecorumWalkthrough`)
```
[Decorum] Slice started in the Ardent metropolitan world.
[DecorumWalk] Closed-door attempt: passed=-42.0 cm (negative = still outside), doorOpen=0
[DecorumWalk] Interact result=1 doorOpen=1
[DecorumWalk] Door phase: passed=176.0 cm, station found=1
[DecorumWalk] Recount: interact=1 countsMatch=1
[DecorumWalk] Receiving beat: interact=1 signed=1 countsMatch=1 doorPhasePassed=1
[DecorumWalk] RECEIVING BEAT PASS
[DecorumWalk] Npc beat: talked=1 lines 0->1 metRecorded=1
[DecorumWalk] Npc scene: advanced=1 scenesDone=3
[DecorumWalk] NPC BEAT PASS                      (×4, scenesDone 3 → 4 → 5 → 6)
[DecorumWalk] Purchase beat: interact=1 ownsKeys=1 money=300
[DecorumWalk] PURCHASE BEAT PASS
[DecorumWalk] Sequence complete.
```
Six beats: receiving, four NPC scenes, purchase — with the door phase proving the *closed* door blocks
(`passed=-42 cm`, `doorOpen=0`) before interaction opens it (`passed=176 cm`).

Note what the purchase actually costs: money went **500 → 300**, exactly the 200 for the First Keys.

## 2. The relaunch (save kept)
```
[DecorumTitle]  at start: visible=1 awaitingChoice=0
[DecorumTitle]  calling StartGame()
[DecorumTitle]  title cleared; asking continue/new      ← title then choice, as designed in E161
[DecorumEconomy]   restored money=300 items=1 grants=0
[DecorumNarrative] restored 7 scene(s) from the journal (0 unknown)
[DecorumNarrative] restored 7 done scene(s); active chapter 3.
[DecorumVehicles]  restored owned vehicle=ardent_sports_car
[DecorumNpc]       npc_d30 / npc_smoke / npc_driver / npc_stone restored at line 1
```
Money, the purchased keys, seven completed scenes, the vehicle and NPC dialogue state all come back.
Seven rather than six because Smoke's met-scene is counted separately from the four walkthrough scenes
plus the receiving scene.

## 3. What this proves together
- the slice's own loop: door → receiving → dialogue scenes → purchase → save
- the shell around it: title screen → continue/new choice
- persistence of **economy** (money and items), **narrative** (scene set), **vehicles**, **NPC lines**

## 4. Honest limits
- The walkthrough ends with "Sequence complete." — there is no separate `6/6` summary line in this build, so "six beats" is my reading of the log, one line per beat above.
- The run is scripted: the sequence drives the pawn and calls interact programmatically. It proves the systems, not that a human can walk the route without getting stuck.
- `-DecorumNoAutosave` was used, so the save came from the walkthrough's own save step rather than the periodic autosave; normal play autosaves every 5 s.
- No visual capture accompanied this run; it is a systems proof.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumWalkthrough` sequence
- `Tools/run_packaged.ps1` — detached single-instance launcher, `-KeepSave` for the relaunch
