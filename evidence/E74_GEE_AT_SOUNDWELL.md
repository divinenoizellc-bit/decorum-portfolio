# E74 — Soundwell has a person in it: Gee — VERIFIED

**Status: VERIFIED.** Gee stands behind Soundwell's reception desk, speaks the screenplay's own lines, and his scene is journalled.

## 1. What was built
- **`npc_gee`** placed behind the Soundwell reception desk (`Tools/place_gee.py`, tag `DECORUM_SOUNDWELL_NPC_R001`), saved.
- **Screenplay binding:** `npc_gee → SCN_009_02 / GEE`, so the NPC loads the page's lines: `[DecorumNpc] npc_gee using 9 screenplay line(s) from SCN_009_02`.
- **Scene chain:** `FDecorumSceneChain::SceneForNpc(npc_gee)` returns `SCN_009_02`, so talking to him records the Soundwell scene — the first chapter-009 scene in the game.
- **Durable restore:** `SCN_009_02` added to the narrative restore list.

## 2. Proof — two processes
```
run 1:  [DecorumNpc] npc_gee using 9 screenplay line(s) from SCN_009_02
        [DecorumNpc] Gee: Good.
        [DecorumGeeWalk] step 0 talk=1 sceneRecorded=1
        [DecorumGeeWalk] GEE SCENE PASS
run 2:  [DecorumNarrative] restored 1 done scene(s).
        [DecorumNarrative] SCN_009_02 already done; nothing recorded.
        [DecorumNpc] Gee: Wanted ain't approved.     ← line index persisted too
        [DecorumGeeWalk] GEE SCENE PASS
```
Gee advances through the page's lines in order, across processes.

## 3. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 4. Two defects recorded
- **Interior shot does not show Gee well** (`Soundwell_Gee.png`): the reception desk occludes him and the camera sits too low. A proper close-up view is needed.
- **HUD scene counter is chapter-003-specific**: it renders `SCENES 1 / 6` once a chapter-009 scene exists, because the denominator is hard-coded to chunk 003. The counter needs to be chapter-aware.

## 5. Remaining for Soundwell
- Only one NPC (Gee); ROC and SEAY have scenes there in the script.
- No chapter-009 scene ordering or objectives.
- The venue's interior still lacks venue-specific lighting and props.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp` — Gee's screenplay binding
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — scene mapping + restore
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumGeeWalk`, view 16
- `Tools/place_gee.py`, shot `Soundwell_Gee.png`
