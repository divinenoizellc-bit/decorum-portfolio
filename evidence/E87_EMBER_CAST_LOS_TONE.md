# E87 — Los and Tone: chapters 020 and 023 recordable — VERIFIED

**Status: VERIFIED.** The cast test now walks seven characters across five chapters.

## 1. What was added
- **`npc_los`** — bound to `SCN_020_01 / LOS` (THE FIRST USE, chapter 020), placed at Ember Court.
- **`npc_tone`** — bound to `SCN_023_02 / TONE` (THREE ROOMS, chapter 023), placed at Ember Court.
- Scene chain and durable restore extended for both scenes.
- **Cast test extended to seven**, in story order: Roc → Sponsor → Seay → Corey → Preme → Los → Tone.

## 2. Proof
```
npc_roc     talk=1 sceneDone=1
npc_sponsor talk=1 sceneDone=1
npc_seay    talk=1 sceneDone=1
npc_corey   talk=1 sceneDone=1
npc_preme   talk=1 sceneDone=1
Los:  You the one made Shake slow down?
npc_los     talk=1 sceneDone=1
Tone: Brewer said the problem didn't ruin the night.
npc_tone    talk=1 sceneDone=1
[DecorumCastWalk] roc=1 seay=1 sponsor=1 preme=1 corey=1 los=1 tone=1 story=7
[DecorumCastWalk] CAST PASS
```

## 3. The HUD followed to chapter 023
`requirements/shots/Ember_Court_cast.png`:
`CHAPTER 023 — THE RECEIPT` · `[ ] SAY WHAT IT IS` · `[x] THREE ROOMS` · `SCENES 1 / 2` · `STORY 7`
Four characters framed by the rig (`4 subject(s), radius 337 cm, distance 540 cm, yaw 112.5`).

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (7 characters, 7 scenes)
```

## 5. Recorded gaps
- **`SCN_023_01` (SAY WHAT IT IS) has no carrier** — chapter 023 cannot complete yet. Visible directly in the HUD: one row unchecked.
- Chapters 018, 019, 021, 024+ have no carriers.
- Dialogue still advances its line index even when a scene is refused.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — seven-member cast test
- `Tools/place_ember_cast2.py`, shot `Ember_Court_cast.png`
