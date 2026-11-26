# E76 — HUD chapter title and checklist are data-driven — VERIFIED

**Status: VERIFIED.** Nothing in the chapter panel is hard-coded any more.

## 1. What was hard-coded (and is not now)
| Element | Before | Now |
|---|---|---|
| Chapter title | literal `CHAPTER 003 — YOUR NAME ON IT` | chapter number + title from the screenplay |
| Checklist rows | six literal chapter-003 beats | one row per scene of the active chapter, from the screenplay |
| Row state | bespoke flags (`bSigned`, `bMetStone`, …) | `IsSceneDone(sceneId)` for that chapter's scenes |
| Counts | `SCENES n / 6` | chapter-scoped `n / m` (m from the screenplay) + `STORY n` |

## 2. New data plumbing
- `FDecorumScreenplay`: parses chapter `n`/`t` and scene `t`; exposes `GetSceneChapter`, `GetChapterTitle`, `GetChapterScenes`.
- `UDecorumNarrativeSubsystem`: `GetActiveChapter` / `GetActiveChapterTitle`; `ActiveChapter` is set when a scene is recorded **and derived at startup** from the furthest chapter already done, so it survives a reload.

## 3. Proof — two chapters, two processes
| State | HUD |
|---|---|
| chapter 003 complete | `CHAPTER 003 — YOUR NAME ON IT`; `[x] SATURDAY · SIGN HERE · HE'S RIGHT THERE · STONE · THE INVITE · FIRST KEYS`; `SCENES 6 / 6` · `STORY 6` |
| + Gee's chapter-009 scene, reloaded | `CHAPTER 009 — THE FIRST DEAL`; `[ ] SMALL ENOUGH` · `[x] WHAT CHANGED`; `SCENES 1 / 2` · `STORY 7` |

Log: `[DecorumNarrative] restored 7 done scene(s); active chapter 9.`
Shots: `HUD_ch003_decision.png`, `HUD_ch009b.png`.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Remaining
- **Chapter ordering is approximated**: the active chapter is the *furthest* chapter with a done scene, not the most recently played one (play order between chapters is not stored).
- Scenes with no dialogue still show a title only; there is no per-scene objective detail.
- Chapter transitions have no presentation (no card/title moment).

## Files
- `Source/DecorumNarrative/Public/DecorumScreenplay.h`, `Private/DecorumScreenplay.cpp`
- `Source/DecorumNarrative/Public/DecorumNarrativeSubsystem.h`, `Private/…cpp`
- `Source/Decorum/Private/DecorumHud.cpp`
- Shots: `HUD_ch003_decision.png`, `HUD_ch009b.png`
