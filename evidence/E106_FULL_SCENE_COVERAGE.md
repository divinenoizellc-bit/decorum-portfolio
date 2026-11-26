# E106 — All 83 scenes recordable; 38/38 chapters complete — VERIFIED

**Status: VERIFIED. `ALL CAST PASS`.**

```
[DecorumAllCast] missing scenes=0
[DecorumAllCast] chapters with scenes=38 complete=38 totalScenes=83
[DecorumAllCast] ALL CAST PASS
[DecorumCoverage] scenes=83 covered=83 reachable=83
```

## 1. The three fixes that closed the last 4 scenes
**(a) Los's early return cut off his data-driven scenes.** `ScenesForNpc` returned a hard-coded pair for `npc_los` and returned *before* the casting merge, so `SCN_021_02` and `SCN_022_01` (assigned to him in `casting.json`) were invisible — the walk reported `npc_los scenes=2`. Fixed by seeding the result with the hand-authored pair and then merging the table.

**(b) Phone speakers were dropped by the generator.** `BLICK - PHONE` (12 lines in `SCN_002_02`) was discarded because of the `- PHONE` suffix, leaving the scene with no carrier. Phone speakers now resolve to the character: `BLICK - PHONE → BLICK → npc_blick`.

**(c) A dialogue-free scene had no speaker at all.** `SCN_038_02` contains no dialogue. It now inherits the chapter's previous carrier instead of being dropped — the character who just spoke carries the closing beat.

Generator result: `scenes with no usable speaker: 0 · scenes covered: 69 (inherited 1)`.

## 2. Completion across the four rounds of this work
| Metric | E103 | E104 | E105 | now |
|---|---|---|---|---|
| Chapters complete | 17 | 33 | 34 | **38 / 38** |
| Scenes recorded | 50 | 73 | 79 | **83 / 83** |
| Missing scenes | 33 | 10 | 4 | **0** |
| Coverage census | 81 / 83 | 81 / 83 | 81 / 83 | **83 / 83** |

## 3. Gates
```
SUITE    14/14 · EXIT CODE 0
SWEEP    13/13 PASS
SLICE    6 beats PASS, 0 FAIL
CAST     CAST PASS (story=9)
ALLCAST  ALL CAST PASS — 38/38 chapters, 83/83 scenes, 0 missing
COVERAGE 83/83 covered and reachable
```

## 4. What this does and does not prove
**Proven:** every scene in the screenplay can be recorded through the game's own interaction path, in one run, from a fresh save — and the per-chapter counters confirm all 38 chapters complete.

**Not proven:** that this is a *good* game. The characters are blockouts, the venues are kit rooms, dialogue is text on a plate, and the four scenes added by inheritance/phone-resolution are mechanically reachable rather than dramatised. Coverage is a completeness measure, not a quality one.

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — Los merge
- `Tools/generate_casting.py` — phone speakers, inherited carriers
- `Content/Story/casting.json` — 34 cast, 69 scenes (+1 inherited)
- `requirements/M4_COVERAGE.md` — regenerated, 83/83
