# E85 — Corey completes chapter 017 — VERIFIED

**Status: VERIFIED.** Chapter 017 is fully recordable and ordered; the cast test now covers five characters.

## 1. What was added
- **`npc_corey`** placed in Ember Court beside the meeting table (`Tools/place_corey.py`), saved.
- Bound to **`SCN_017_01 / COREY`** (12 lines of the page, e.g. `You finished Copper Veil.`), chain + durable restore wired.
- **Chapter-017 ordering:** `SCN_017_02` now requires `SCN_017_01`, so WHAT HOLDS IT cannot be recorded before CONSIDERATION.
- **Cast test extended to five**, in story order: Roc → Sponsor → Seay → Corey → Preme.

## 2. Proof
```
[DecorumCastWalk] npc_roc     talk=1 sceneDone=1
[DecorumCastWalk] npc_sponsor talk=1 sceneDone=1
[DecorumCastWalk] npc_seay    talk=1 sceneDone=1
[DecorumNpc] Corey: You finished Copper Veil.
[DecorumCastWalk] npc_corey   talk=1 sceneDone=1
[DecorumCastWalk] npc_preme   talk=1 sceneDone=1
[DecorumCastWalk] roc=1 seay=1 sponsor=1 preme=1 corey=1 story=5
[DecorumCastWalk] CAST PASS
```

## 3. The HUD shows chapter 017 complete
`requirements/shots/HUD_ch017_complete.png`:
`CHAPTER 017 — WHAT DO YOU RUN?` · `[x] CONSIDERATION` · `[x] WHAT HOLDS IT` · `SCENES 2 / 2` · `STORY 5`
Both Ember Court characters are framed by the shot rig (`2 subject(s), radius 192 cm, distance 307 cm`).

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (5 characters, 5 scenes)
```

## 5. Remaining
- Ember Court still lacks Los, Tone, Lifted, Straight Lace and the rest of its chapter 020–038 cast.
- Chapters 009 and 017 have no *fail* messaging in the UI when a scene is refused (log only).
- Chapter 018+ scenes exist in the screenplay but have no carriers yet.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — five-member cast test, chapter-017 ordering
- `Tools/place_corey.py`, shot `HUD_ch017_complete.png`
