# E104 — A blocked scene froze a character's whole list; M4 completion jumped to 33/38 — VERIFIED

**Status: VERIFIED.** A real story-logic bug was found and fixed, and chapter completion nearly doubled again.

## 1. The bug
`UDecorumNarrativeSubsystem::TryAdvance` picked the **first not-done scene** its character carries and gave up if that scene's prerequisite was unmet. Because several characters carry many scenes (`npc_d30` carries **nine**), a single unmet prerequisite froze every later scene for that character — and the walk could never record them.

Fix: iterate the candidate list, **skip scenes that cannot advance yet**, and record the first one that can. A blocked scene is logged (with its prerequisite) only when *nothing* in the list can advance.

## 2. Measured effect (same level, same walk)
| Metric | Before | After |
|---|---|---|
| Missing scenes | 21 | **10** |
| Chapters complete | 26 | **33** |
| Scenes recorded | 62 | **73** |

Earlier in the same round the multi-pass walk had already taken completion from **17 → 26** chapters (50 → 62 scenes); the skip-blocked fix took it to **33 / 73**.

## 3. What remains (10 scenes, 5 chapters)
```
ch002 SCN_002_02   no carrier
ch003 SCN_003_01   hand-authored (Smoke) — needs the manifest flow
ch003 SCN_003_02   requires 003_01
ch003 SCN_003_03   hand-authored (driver)
ch003 SCN_003_04/05/06   the manifest-gated chain
ch021 SCN_021_02   no carrier
ch022 SCN_022_01   no carrier
ch038 SCN_038_02   no carrier
```
- **Chapter 003 is deliberately gated on the manifest/receiving flow**, which the main walkthrough exercises — **slice 6/6** proves that path.
- The other four are screenplay scenes with **no speaker** to carry them.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   13/13 PASS
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
ALLCAST 33/38 chapters complete · 73 of 83 scenes · 10 missing
```

## 5. Remaining
- 4 speakerless scenes (ch002/021/022/038) need an authored carrier or an explicit "cut" decision.
- Chapter 003 stays slice-proven rather than conversation-proven.
- The walk repeats the cast three times; a longer run could still surface ordering effects.

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — skip-blocked candidate selection
- `Source/Decorum/Public/DecorumGameMode.h`, `Private/DecorumGameMode.cpp` — three-pass walk, missing-scene report
- `Source/Decorum/Private/DecorumNpc.cpp` — scene step even when a character has no lines
