# E84 — Preme at Ember Court; the cast test covers four characters — VERIFIED

**Status: VERIFIED.** Ember Court has its first character, chapter 017 became recordable, and the cast walk now exercises the chapter-010 ordering it must respect.

## 1. What was added
- **`npc_preme`** placed in Ember Court, clear of the meeting table (`Tools/place_preme.py`), saved.
- Bound to **`SCN_017_02 / PREME`** (14 lines of the page): `npc_preme → SCN_017_02`, scene chain and durable restore wired.
- **Cast self-test reordered and extended to four**: Roc (009_01) → Sponsor (010_01) → Seay (010_02) → Preme (017_02). The order now respects the chapter-010 rule added in E82 — previously the test would have hit the block.

## 2. Proof — four characters, four scenes
```
[DecorumNarrative] scene done: SCN_009_01 (1 total)   npc_roc     talk=1 sceneDone=1
[DecorumNarrative] scene done: SCN_010_01 (2 total)   npc_sponsor talk=1 sceneDone=1
[DecorumNarrative] scene done: SCN_010_02 (3 total)   npc_seay    talk=1 sceneDone=1
[DecorumNarrative] scene done: SCN_017_02 (4 total)   npc_preme   talk=1 sceneDone=1
[DecorumNpc] Preme: Corey.
[DecorumCastWalk] roc=1 seay=1 sponsor=1 preme=1 story=4
[DecorumCastWalk] CAST PASS
```

## 3. The HUD followed again
`requirements/shots/Ember_Court_Preme.png`:
`CHAPTER 017 — WHAT DO YOU RUN?` · `[ ] CONSIDERATION` · `[x] WHAT HOLDS IT` · `SCENES 1 / 2` · `STORY 4`
— chapter title and scene list read from the screenplay, no hard-coded strings, now across chapters 003 → 009 → 010 → 017.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (4 characters)
```

## 5. Remaining
- Ember Court has one character; Corey, Los, Tone, Lifted and Straight Lace all have scenes there.
- `SCN_017_01` (CONSIDERATION) has no carrier yet.
- Chapter-017 scenes have no ordering rule.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — four-member cast test, view 20
- `Tools/place_preme.py`, shot `Ember_Court_Preme.png`
