# E154 — Every NPC placement path is now idempotent — VERIFIED by double-run

**Status: VERIFIED. All eight placement tools can be re-run without duplicating a character.**

## 1. What was still broken
E153 converted five single-NPC tools. Three table tools and the main casting tool still used the old pattern, and `place_casting.py` actively **fought** the new helper: it destroyed the actors first, then the find-or-move placer found descriptors it could not load and refused to spawn.
```
[DecorumCastPlace] removed=22 placed=0     ← actors destroyed, descriptors orphaned
```

## 2. What changed
- **`place_casting.py`**: destroy-based removal loop **deleted**; identity handled by find-or-move. Result: `removed=0 placed=22` on **both** of two consecutive runs, cast count unchanged at 35 entries.
- **`place_ember_cast2.py`**: spawn block replaced with `place_npc` (it had no removal at all).
- **`place_soundwell_cast.py`**: removal loop deleted, block rewritten around `place_npc`.
- **`place_d30_npcs.py`**: converted, and `wp_place.place_npc` gained an `extra_props` parameter so the tool's per-NPC `lines` (dialogue) property is still applied on both spawn and move.

## 3. Verification — every tool run twice
```
place_brewer.py         pass1 errors=0 · pass2 errors=0        (E153)
place_corey.py          pass1 errors=0 · pass2 errors=0        (E153)
place_preme.py          pass1 errors=0 · pass2 errors=0        (E153)
place_sponsor.py        pass1 errors=0 · pass2 errors=0        (E153)
place_gee.py            pass1 errors=0 · pass2 errors=0        (E153)
place_casting.py        placed=22 · placed=22                  ← count unchanged
place_d30_npcs.py       pass1 errors=0 · pass2 errors=0
place_soundwell_cast.py pass1 errors=0 · pass2 errors=0
place_ember_cast2.py    pass1 errors=0 · pass2 errors=0

final state: [CastDupes] 0 duplicate package(s) · [CastExport] 35 entries (cast=22, named=9, npc=4)
```
Eighteen tool executions in total, **zero new copies**.

## 4. Shipped build
```
CAST AUDIT     tested=35 buried=7    (unchanged — no placement regressions)
PREMISES SWEEP 13/13 PASS
ALL CAST       38/38 chapters · 83/83 scenes · PASS
SUITE          16/16
```

## 5. What this closes
The duplication trap that cost E143 (props), E147 (table cast), E148 (package doubling), E152 (hand cast) is now **closed at the source**: no placement path spawns a second copy of an existing character, and none destroys actors expecting the package to vanish.

## 6. Honest limits
- `place_d30_npcs.py`, `place_soundwell_cast.py`, `place_ember_cast2.py` still contain a **tag-based destroy** for legacy cleanup; it is now harmless (the placer cannot resurrect a destroyed actor), but it is dead code that should be deleted.
- The helper identifies characters **by label**. Renaming a character creates a new one and orphans the old — the label is the identity, deliberately.
- `cleanup_cast.py` and `dedupe_cast.py` are still useful as audits; they are no longer required before a placement run (except to repair the pre-existing duplicates they were written for).

## Files
- `Tools/wp_place.py` — `extra_props` support
- `Tools/place_casting.py`, `place_ember_cast2.py`, `place_soundwell_cast.py`, `place_d30_npcs.py`
