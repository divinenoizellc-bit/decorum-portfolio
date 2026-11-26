# E56 — Chunk 003: all six scenes recorded durably — VERIFIED

**Status: VERIFIED.** The objective calls for *six scenes*; previously only three (003_03/04/05) were recorded as scenes. All six now record and restore.

## 1. What was missing
SCN_003_01 (SATURDAY / arrival), SCN_003_02 (SIGN HERE) and SCN_003_06 (FIRST KEYS) were represented only by mechanics — opening a door, signing a desk, buying keys — with no narrative record. The chapter therefore had three scenes in the journal and six in the design.

## 2. What was added
- `UDecorumNarrativeSubsystem::RecordScene(SceneId, User)` — records a mechanic-driven scene durably, same journal format as conversation scenes.
- **SCN_003_01** recorded when the **D30 Ice service entrance** is opened.
- **SCN_003_02** recorded when the **manifest is signed**.
- **SCN_003_06** recorded when the **keys are bought**.
- Restore list extended to all six scene ids.
- HUD now shows **`SCENES  n / 6`**.

## 3. Proof — one run, six scenes, in order
```
[DecorumNarrative] scene done: SCN_003_01 (1 total)   ← opened the service entrance
[DecorumNarrative] scene done: SCN_003_02 (2 total)   ← signed the manifest
[DecorumNarrative] scene done: SCN_003_03 (3 total)   ← delivery driver
[DecorumNarrative] scene done: SCN_003_04 (4 total)   ← Stone
[DecorumNarrative] scene done: SCN_003_05 (5 total)   ← D30
[DecorumNarrative] scene done: SCN_003_06 (6 total)   ← keys bought
```
And in a **new process**: `[DecorumNarrative] restored 6 done scene(s).`

## 4. Proof — the player sees it
`requirements/shots/HUD_six_scenes.png`:
- CHAPTER 003 — YOUR NAME ON IT
- six `[x]` beats (count · sign · driver · Stone · D30 · keys)
- **SCENES 6 / 6**
- money 300 · prompt `E Talk to Smoke`

## 5. Gates
```
SUITE   12/12 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS (scenes 1–6 recorded)
```

## 6. Remaining narrative work
- Scene **ordering/prerequisites** are only enforced on the conversation chain (003_03→04→05); the mechanic scenes have no prerequisites.
- No branch/scenario variants yet (e.g. "if Jabari signs anyway").
- Scene ids are hard-coded in C++; they should come from `screenplay_rev004.json`.

## Files
- `Source/DecorumNarrative/Public/DecorumNarrativeSubsystem.h`, `Private/…cpp` — `RecordScene`, six-scene restore
- `Source/Decorum/Private/DecorumDoor.cpp` — arrival scene
- `Source/Decorum/Private/DecorumReceivingStation.cpp` — sign scene
- `Source/Decorum/Private/DecorumKeyVendor.cpp` — keys scene
- `Source/Decorum/Private/DecorumHud.cpp` — `SCENES n / 6`
- Shot: `HUD_six_scenes.png`
