# E89 — Second conversations, chapter 020 closed, chapter 009 ordered — VERIFIED

**Status: VERIFIED.** A character can now carry more than one scene, which closed chapter 020 without inventing a person who does not exist in the screenplay.

## 1. The mechanism
`FDecorumSceneChain::ScenesForNpc(NpcId)` returns **every scene an NPC can carry, in story order**. `TryAdvance` now walks that list and takes the first scene that is not already done (instead of a single fixed scene).

- `npc_los` → `{ SCN_020_01 (THE FIRST USE), SCN_020_02 (WHAT THE ROOM IS FOR) }`
- Every other NPC still returns exactly one scene.

Talking to Los a second time advances the second scene. This is the screenplay's own shape — the characters negotiate over multiple meetings.

## 2. Chapter 009 ordering
`SCN_009_02` now requires `SCN_009_01`, so WHAT CHANGED cannot be recorded before the apartment brief. The Gee walk was updated to record the Roc conversation first rather than weakening the rule.

## 3. Proof — cast walk, nine scenes
```
SCN_009_01 (1) roc        SCN_010_01 (2) sponsor     SCN_010_02 (3) seay
SCN_017_01 (4) corey      SCN_017_02 (5) preme
SCN_020_01 (6) los        SCN_020_02 (7) los ← second meeting
SCN_023_01 (8) brewer     SCN_023_02 (9) tone
[DecorumCastWalk] roc=1 seay=1 sponsor=1 preme=1 corey=1 los=1 tone=1 brewer=1 story=9
[DecorumCastWalk] los2=1
[DecorumCastWalk] CAST PASS
```

## 4. Proof — chapter 009 ordering end to end
First attempt (before the prerequisite was wired) demonstrated the **block**:
```
[DecorumNarrative] SCN_009_02 blocked (prerequisite SCN_009_01 not done).   ×3
[DecorumGeeWalk] GEE SCENE FAIL
```
After wiring the prerequisite:
```
scene done: SCN_009_01 (1 total)   [DecorumGeeWalk] prerequisite roc talk=1
scene done: SCN_009_02 (2 total)
[DecorumGeeWalk] step 0/1/2 talk=1 sceneRecorded=1
[DecorumGeeWalk] GEE SCENE PASS
```

## 5. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (9 scenes, story=9)
GEE     GEE SCENE PASS
```

## 6. Chapter coverage
| Chapter | Scenes | Completable |
|---|---|---|
| 003 · 009 · 010 · 017 · 020 · 023 | 16 total | **all six ✅ and all ordered** |

## 7. Remaining
- Chapters 018, 019, 021, 024–038 still have no carriers.
- The HUD shows the **furthest** chapter (023 here) rather than the most recently played — the documented approximation.
- Dialogue still advances its line index when a scene is refused.

## Files
- `Source/DecorumNarrative/Public/DecorumNarrativeSubsystem.h`, `Private/…cpp` — `ScenesForNpc`, next-scene `TryAdvance`, 009/020 ordering
- `Source/Decorum/Private/DecorumGameMode.cpp` — nine-step cast walk, `RunGeePrerequisite`
- Shot: `HUD_ch020_complete.png`
