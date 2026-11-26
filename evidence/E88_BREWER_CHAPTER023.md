# E88 — Brewer closes chapter 023 — VERIFIED

**Status: VERIFIED.** Chapter 023 is completable; the cast test walks eight characters.

## 1. What was added
- **`npc_brewer`** ("Brewer") placed at Ember Court, bound to **`SCN_023_01 / BREWER`** (5 lines, e.g. `Court got better chairs.`), chain + durable restore wired.
- **Chapter-023 ordering:** `SCN_023_02` now requires `SCN_023_01` — name the thing before the three rooms.
- **Cast test extended to eight**, in story order with Brewer before Tone.

## 2. Proof
```
npc_roc … npc_los      talk=1 sceneDone=1   (6 characters)
Brewer: Court got better chairs.
npc_brewer             talk=1 sceneDone=1
npc_tone               talk=1 sceneDone=1
[DecorumCastWalk] roc=1 seay=1 sponsor=1 preme=1 corey=1 los=1 tone=1 brewer=1 story=8
[DecorumCastWalk] CAST PASS
```

## 3. The HUD shows chapter 023 complete
`requirements/shots/HUD_ch023_complete.png`:
`CHAPTER 023 — THE RECEIPT` · `[x] SAY WHAT IT IS` · `[x] THREE ROOMS` · `SCENES 2 / 2` · `STORY 8`
Five characters framed by the rig (`5 subject(s), radius 333 cm, distance 532 cm, yaw 67.5`).

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (8 characters, 8 scenes)
```

## 5. Chapter coverage now
| Chapter | Scenes in spec | Carriers | Completable |
|---|---|---|---|
| 003 | 6 | 6 | ✅ |
| 009 | 2 | 2 | ✅ |
| 010 | 2 | 2 | ✅ (ordered) |
| 017 | 2 | 2 | ✅ (ordered) |
| 020 | 2 | 1 | ❌ `SCN_020_02` uncovered |
| 023 | 2 | 2 | ✅ (ordered) |

## 6. Remaining
- `SCN_020_02` (WHAT THE ROOM IS FOR) has no carrier.
- Chapters 018, 019, 021, 024–038 have no carriers.
- Chapter 009 has no ordering rule.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — eight-member cast test
- `Tools/place_brewer.py`, shot `HUD_ch023_complete.png`
