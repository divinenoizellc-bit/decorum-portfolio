# E78 — Chapter 010 can be completed: the sponsor rep carries SCN_010_01 — VERIFIED

**Status: VERIFIED.** The gap recorded in E77 (`SCN_010_01` had no carrier) is closed, and chapter 010 is now fully recordable.

## 1. What was added
- **`npc_sponsor`** ("Sponsor Rep") placed inside Soundwell (`Tools/place_sponsor.py`), saved.
- Bound to **`SCN_010_01 / SPONSOR REP`** — six lines of the page, including `Finance scheduled it.`
- Scene chain: `npc_sponsor → SCN_010_01`; added to the durable restore list.
- **Cast self-test extended** to three members: Roc (009_01), Seay (010_02), Sponsor Rep (010_01).

## 2. Proof — the three-member cast test
```
[DecorumNpc] npc_sponsor using 6 screenplay line(s) from SCN_010_01
[DecorumCastWalk] npc_roc talk=1 sceneDone=1
[DecorumCastWalk] npc_seay talk=1 sceneDone=1
[DecorumNpc] Sponsor Rep: Finance scheduled it.
[DecorumCastWalk] npc_sponsor talk=1 sceneDone=1
[DecorumCastWalk] roc=1 seay=1 sponsor=1 story=3
[DecorumCastWalk] CAST PASS
```

## 3. Chapter 010 completes in the HUD
`requirements/shots/HUD_ch010_complete.png`:
`CHAPTER 010 — THE FALLOUT` · `[x] SHOW THE TRACE` · `[x] TAKE MY NAME OFF` · `SCENES 2 / 2` · `STORY 3`

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   Bank · Cafe · Station · Workshop · Soundwell → PASS 5/5
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Defects recorded
- **Framing again**: the cast shot still clips the side characters (camera too low/close) — the sponsor rep is visible centre, Roc and Seay are at the frame edges.
- Chapter 010 scenes have **no ordering requirement** — either can be recorded first.
- No dialogue branching; one line set per character.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp`
- `Source/Decorum/Private/DecorumGameMode.cpp` — three-member cast test
- `Tools/place_sponsor.py`, shot `HUD_ch010_complete.png`
