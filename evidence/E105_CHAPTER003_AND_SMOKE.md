# E105 — Chapter 003 completes by conversation; the missing Smoke mapping — VERIFIED

**Status: VERIFIED.** Chapter 003 now reaches **6/6** through the all-cast walk, and M4 completion stands at **34 of 38 chapters, 79 of 83 scenes**.

## 1. The bug that had been hiding since M2
`FDecorumSceneChain::SceneForNpc` had mappings for the driver, Stone, D30, Gee, Roc, Seay, Sponsor, Preme, Corey, Los, Tone and Brewer — **but not for Smoke**, who carries `SCN_003_01`, the chapter's *opening* scene. Because that scene is "hand-authored", the casting table also had no entry for it. Net effect: **`SCN_003_01` had no carrier at all**, so `003_02` (the signed manifest) could never be recorded and chapter 003 could only ever be proven by the main walkthrough.
Fix: `if (NpcId == npc_smoke) return SceneArrival;`

A unit test had encoded the old truth — `Expected 'smoke is not chained' to be true` failed as soon as the mapping was added. The assertion was updated to the correct expectation (`smoke carries SCN_003_01`, `arrival has no prerequisite`) rather than reverting the fix.

## 2. The count station
The manifest starts **short** (`DeliveredCount = ManifestCount - 1`), so the receiving desk refuses to sign until a recount happens. The recount lives in a **separate `ADecorumCountStation`**; the walk now drives it, then signs. Order matters and is now explicit:
```
smoke first scene talk=1        (SCN_003_01)
count station interact=1        delivered=12 manifest=12
manifest step 1 interact=1 signed=1
ch 003 6/6
```

## 3. Completion
| Metric | E103 | E104 | now |
|---|---|---|---|
| Chapters complete | 17 | 33 | **34** |
| Scenes recorded | 50 | 73 | **79** |
| Missing scenes | 33 | 10 | **4** |

Remaining 4 — all in the screenplay without a usable speaker:
`SCN_002_02`, `SCN_021_02`, `SCN_022_01`, `SCN_038_02`.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0   (after updating the obsolete assertion)
SWEEP   13/13 PASS
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
ALLCAST 34/38 chapters · 79/83 scenes
```

## 5. Remaining
- 4 speakerless scenes need an authored carrier or an explicit cut decision.
- The walk reports `ALL CAST PARTIAL` by design while those exist.

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — Smoke → SCN_003_01
- `Source/Decorum/Private/DecorumGameMode.cpp` — count-station + smoke-first prerequisite
- `Source/DecorumEditorTools/Private/Tests/DecorumNarrativeTest.cpp` — assertion updated
