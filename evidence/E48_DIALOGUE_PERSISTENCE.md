# E48 — Dialogue progress is durable — **VERIFIED across processes**

**Status: VERIFIED.** The last save/reload gap is closed: an NPC continues the conversation where it left off after a restart.

## 1. What was added
- **Generic meta storage** in the save store — `SaveMetaString(Key, Value)` / `LoadMetaString(Key, Value)` on the SQLite `meta` table (one row per key, replaced in place), exposed through `UDecorumCoreSubsystem`.
- **NPC conversation progress**: `ADecorumNpc` writes `npc:<id>:line` on every advance and restores it in `BeginPlay`.

## 2. Proof — three separate processes, one save
```
run 1   (cold start: the shot timer fired before the level finished — no interaction)
run 2   [DecorumInteract] chosen=DecorumNpc … at 190 cm
        [DecorumNpc] Smoke: Count it against this. If it match, sign it. If it don't, come get me.   ← line 1, persisted
run 3   [DecorumNpc] npc_smoke restored at line 1
        [DecorumInteract] chosen=DecorumNpc … at 190 cm
        [DecorumNpc] Smoke: He right. Fix the count.                                                ← line 2, continued
```
That is the acceptance test in full: **speak → process exits → new process → the NPC resumes at the next line.**

## 3. Unit proof — meta round-trip
`Decorum.Core.SaveStore` extended with: meta saves · reads back in-session · **survives a reopen** in a third handle · unknown key reports false. Result `{Success}`.

*(The first version of that test failed — I inserted the meta block into the middle of the test and closed the handle the later commit used. Failure read: `Expected 'second commit succeeds' to be true → line 52`. The block was moved to the end and the test went green.)*

## 4. Gates
```
SUITE   12/12 · EXIT CODE 0
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 5. Known limitation found
Cold-start runs can fire the shot timer **before the level finishes streaming**, so the harness interacts with nothing (run 1 above). Warm runs are reliable. The harness should gate on world readiness rather than a fixed delay — logged as debt.

## Files
- `Source/DecorumCore/Public/DecorumSaveStore.h`, `Private/DecorumSaveStore.cpp` — meta accessors
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h`, `Private/DecorumCoreSubsystem.cpp` — wrappers
- `Source/Decorum/Private/DecorumNpc.cpp` — restore in BeginPlay, persist on advance
- `Source/DecorumCore/Private/Tests/DecorumSaveStoreTest.cpp` — meta assertions
