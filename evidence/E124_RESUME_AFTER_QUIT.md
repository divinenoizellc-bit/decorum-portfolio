# E124 — Quit mid-story, come back, keep playing — VERIFIED across three launches

**Status: VERIFIED.** The pattern E123 exposed is now covered end to end: partial progress, the right chapter, and continued play on top of a restored session.

## 1. The sequence
| Run | What it did | Result |
|---|---|---|
| 1 | Fresh save, cast walk (partial story) | `scene done` ×9 · **CAST PASS** |
| 2 | Plain relaunch, then spoke to `npc_roc` | `restored 9 scene(s)` · `active chapter 23` · new scene recorded → **story=10** · **TALK PASS** |
| 3 | Plain relaunch after that | `restored 10 scene(s)` · `active chapter 23` · `scenes=10 money=500` |

Zero error lines in any run.

## 2. What each run proves
- **Run 1→2:** a *partial* story restores — not just a completed one. This is the case E123's hard-coded list broke, and the case a player hits when they stop for the night mid-chapter.
- **Run 2:** restore places the player back at the saved position, picks chapter 23 as active, and **accepts new progress on top** — a scene recorded after a restore lands in the journal and increments the count.
- **Run 3:** that newly recorded scene survives another restart (`10`, not `9`). Persistence is not a one-shot.

## 3. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED CAST    CAST PASS (9 scenes)
RESUME           TALK PASS after restore (story 9 → 10)
RESTART x2       10 scenes, chapter 23, money 500, position intact
ERRORS           0
```

## 4. Still open in this area
- Reload while a **dialogue is mid-conversation** (line index state) is not covered.
- Two saves from different versions of the screenplay (a scene removed after being recorded) — the restore skips unknown ids and counts them, but no migration path exists.
- No player-facing "continue / new game" choice: the game always resumes. That is a design decision, not a defect, but a gold build usually offers it.

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — enumeration restore (E123)
- `Source/Decorum/Private/DecorumGameMode.cpp` — `[DecorumPersistence]` summary
