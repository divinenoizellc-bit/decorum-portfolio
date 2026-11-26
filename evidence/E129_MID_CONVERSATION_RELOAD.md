# E129 — Killing the game mid-conversation: saves stay atomic, no scene duplicates — VERIFIED

**Status: VERIFIED. Also fixes a test bug that had been reporting false failures.**

## 1. The scenario
A player is talking to an NPC (a scene has just been recorded, dialogue lines are being delivered) and the process dies — power cut, crash, Alt-F4. What survives, and what happens on the next launch?

## 2. What survived a hard kill
Killed the packaged game six seconds after `-DecorumTalk=npc_roc` started. The journal then held **exactly**:
```
story:met:npc_roc
scene:SCN_009_01:done
```
Two commands, **no partial writes, no duplicates** — the store's per-command transaction holds under a kill.

## 3. What happened on the next launch
```
[DecorumNarrative] restored 1 scene(s) from the journal (0 unknown)
[DecorumNarrative] restored 1 done scene(s); active chapter 9.
[DecorumNarrative] scene done: SCN_008_02 (2 total)
[DecorumTalkTest] npc=npc_roc talk=1 scenes=3 recorded=1 story=2 → TALK PASS
```
The resumed session restored the recorded scene, derived chapter 9, and talking again advanced the character to his **next** scene — it did not re-record `SCN_009_01`. Journal afterwards: three commands, **duplicates: []**.

## 4. The test bug this exposed
The first run reported **`TALK FAIL` despite `story=1`** — a scene had clearly been recorded. Cause: `RunTalkTest` checked `FDecorumCastingTable::ScenesForNpc(...)` — only the data-driven table — while the game records through `FDecorumSceneChain::ScenesForNpc(...)`, which merges the hard-coded chain with that table. For characters whose chain is hand-authored (`npc_roc` → `SCN_009_01`), the check could never see the scene it had just recorded.

**Fixed:** the test now uses the same source the game uses. It reported `TALK PASS` on the re-run.

This matters beyond one test: any earlier `TALK FAIL` in the record for such a character was a **false negative**, not a gameplay defect.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
JOURNAL          no duplicate command ids after kill + resume
```

## 6. What is still not covered
- Killing during **world load** (before the journal opens).
- Killing during a **purchase** transaction (money + entitlement are two commands; both are idempotent by id, but the pair is not atomic).

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `RunTalkTest` uses `FDecorumSceneChain::ScenesForNpc`
- `Tools/inspect_save4.py` — dumps the command journal and checks for duplicates
