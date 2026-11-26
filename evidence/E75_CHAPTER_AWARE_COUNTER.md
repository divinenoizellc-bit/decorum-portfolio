# E75 — HUD scene counter is chapter-aware — VERIFIED

**Status: VERIFIED.** The counter no longer mixes chapters.

## 1. The defect
The HUD drew `SCENES <all done scenes> / 6`. The denominator was hard-coded to chunk 003, so recording Gee's chapter-009 scene made the counter read `SCENES 1 / 6` — meaningless.

## 2. The fix
- `UDecorumNarrativeSubsystem::GetDoneCountForChapter(Chapter)` — counts completed scenes whose id carries that chapter prefix (`SCN_003_` / `SCN_009_`).
- `GetTotalSceneCountForChapter(Chapter)` — counts the chapter's scenes from the parsed screenplay (no hard-coded `6`).
- HUD draws two numbers: **chapter-scoped** `SCENES n / m` and a **story-wide** `STORY n`.

## 3. Proof — two states
| State | HUD |
|---|---|
| chapter 003 complete (six scenes) | `SCENES 6 / 6` · `STORY 6` |
| + Gee's chapter-009 scene | `SCENES 6 / 6` · `STORY 7` |

Screenshots: `requirements/shots/HUD_chapter003.png` and `HUD_chapter003_plus009.png`. The chapter counter ignores chapter 009 while the story tally counts it — which is the intended behaviour.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Remaining
- The visible chapter title is still the literal `CHAPTER 003`; it should follow the chapter actually being played.
- The checklist (six chapter-003 beats) is likewise fixed to chapter 003.

## Files
- `Source/DecorumNarrative/Public/DecorumNarrativeSubsystem.h`, `Private/…cpp`
- `Source/Decorum/Private/DecorumHud.cpp`
- Shots: `HUD_chapter003.png`, `HUD_chapter003_plus009.png`
