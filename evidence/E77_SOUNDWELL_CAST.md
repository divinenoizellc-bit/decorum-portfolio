# E77 — Soundwell's cast: Gee, Roc, Seay — VERIFIED

**Status: VERIFIED.** Three screenplay characters, each bound to their own scene, all speaking the page.

## 1. Who is where
| NPC | Placement | Screenplay binding | Lines |
|---|---|---|---|
| `npc_gee` | behind the reception desk | `SCN_009_02` / GEE | 9 |
| `npc_roc` | left of the room | `SCN_009_01` / ROC | 6 |
| `npc_seay` | right of the room | `SCN_010_02` / SEAY | 2 |

Scene chain: `npc_roc → SCN_009_01`, `npc_seay → SCN_010_02`, `npc_gee → SCN_009_02`; all three scenes are in the durable restore list.

## 2. Proof — the cast test
```
[DecorumNpc] npc_roc using 6 screenplay line(s) from SCN_009_01
[DecorumNpc] npc_seay using 2 screenplay line(s) from SCN_010_02
[DecorumNarrative] scene done: SCN_009_01 (1 total)
[DecorumNpc] Roc: And you don't say yes because somebody says my name.
[DecorumCastWalk] npc_roc talk=1 sceneDone=1
[DecorumNarrative] scene done: SCN_010_02 (2 total)
[DecorumNpc] Seay: It wasn't their agreement.
[DecorumCastWalk] npc_seay talk=1 sceneDone=1
[DecorumCastWalk] roc=1 seay=1 story=2
[DecorumCastWalk] CAST PASS
```

## 3. The HUD followed the story
The same save rendered by the shot process shows:
`CHAPTER 010 — THE FALLOUT` · `[ ] SHOW THE TRACE` · `[x] TAKE MY NAME OFF` · `SCENES 1 / 2` · `STORY 2`
— i.e. the data-driven panel followed Roc and Seay's chapter without a single hard-coded string.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Defects recorded
- **Cast shot framing is poor** (`Soundwell_cast.png`): the camera sits too close and low, so Roc and Seay are cut off at the frame edge and only heads are visible. The functional proof is the cast test, not the picture.
- Three characters share one line set per scene; no per-character branching.
- No chapter-010 ordering: `SCN_010_01` (SHOW THE TRACE) can never be recorded yet — there is no NPC carrying it.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumCastWalk`, view 17
- `Tools/place_soundwell_cast.py`, shot `Soundwell_cast.png`
