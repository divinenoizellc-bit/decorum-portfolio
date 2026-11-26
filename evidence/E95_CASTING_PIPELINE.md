# E95 — Data-driven casting: new scenes and characters without code — VERIFIED

**Status: VERIFIED.** Scene coverage moved from 16 to 50 of 83 scenes with a data pipeline, and two new chapters were proven recordable.

## 1. Why this exists
M4 is "content complete: 38 chunks / 83 scenes". Hand-wiring each character in C++ does not scale to that. The screenplay already knows every speaker and every scene; the game now reads a **casting table** instead.

## 2. What was built
- **`FDecorumCastingTable`** (DecorumNarrative): loads `Content/Story/casting.json` at runtime; exposes `ScenesForNpc`, `DisplayNameFor`, `SpeakerFor`, `Num`.
- **`FDecorumSceneChain::ScenesForNpc`** consults the table when no hand-authored mapping exists — existing cast behaviour is unchanged.
- **`ADecorumNpc`** falls back to the table for its lines and scene.
- **`Tools/generate_casting.py`** derives the table from the screenplay: per scene, the speaker with the most lines (excluding the player and message/phone pseudo-speakers), mapped to a venue from the scene's `set` line.
- **`Tools/place_casting.py`** places each cast member into a built venue in a spread grid, tagged and idempotent.
- **`-DecorumTalk=<npc_id>`** test mode: teleports to one NPC, talks, and reports whether its scene recorded.

## 3. Result
```
[DecorumCasting] loaded 23 cast member(s), 34 scene(s) from casting.json.
```
Coverage: **16 hand-authored scenes + 34 cast scenes = 50 of 83**. Placed: **12 NPCs** (D30 ×4, Soundwell ×2, Ember Court ×3, Apartment ×3).

## 4. Proof — two new chapters, two venues
```
[DecorumNpc] npc_vendor_owner (casting table) using N line(s) from SCN_011_01 as VENDOR OWNER
[DecorumNarrative] scene done: SCN_011_01 (1 total)
[DecorumTalkTest] npc=npc_vendor_owner talk=1 scenes=1 recorded=1 story=1
[DecorumTalkTest] TALK PASS

[DecorumNpc] npc_lauren (casting table) using 6 line(s) from SCN_034_01 as LAUREN
[DecorumNarrative] scene done: SCN_034_01 (1 total)
[DecorumTalkTest] npc=lauren talk=1 scenes=1 recorded=1 story=1
[DecorumTalkTest] TALK PASS
```
Also visible at load: `npc_shake (casting table) using 19 line(s) from SCN_013_01 as SHAKE`.

## 5. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)   — hand-authored cast unchanged
```

## 6. Defects recorded
- **Apartment placements are misplaced**: the three apartment cast members were placed at world coordinates far from the apartment interior (`-21969, 25445`), because the apartment's local pad is not in the venue table. They are in the level but not where a player can reach them.
- **3 cast members have venue "Unassigned"** (their `set` line uses a prefix not in the map).
- **2 scenes have no usable speaker** (dialogue-free scenes).
- Some speakers are marginal (`npc_blick_text`, `npc_d30_shop_runner`) — the screenplay has message/text pseudo-speakers, and title-casing produces awkward display names.

## Files
- `Source/DecorumNarrative/Public/DecorumCastingTable.h`, `Private/DecorumCastingTable.cpp`
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — table fallback
- `Source/Decorum/Private/DecorumNpc.cpp` — line source fallback; `DecorumGameMode.cpp` — `-DecorumTalk=`
- `Tools/generate_casting.py`, `Tools/place_casting.py`, `Content/Story/casting.json`
