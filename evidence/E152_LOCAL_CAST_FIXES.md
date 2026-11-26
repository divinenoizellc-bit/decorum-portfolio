# E152 — Two local cast placements fixed (9 → 7 clipping); the dedupe lesson corrected — VERIFIED

**Status: VERIFIED for the two fixes. Five of the remaining seven are Soundwell's siting problem.**

## 1. The approach: pick your target from measurement, not guesswork
The zone scan (`-DecorumZoneScan`) already reports which 5×5 grid points are CLEAR. For the two fixable NPCs I took the **nearest measured-clear point** instead of nudging blindly:

```
Ember Court clear points include (-25115, 5863)   → Corey moved there
D30         clear points include (-22846,  560)   → Delivery Driver moved there (local 245, 1354)
```

## 2. A mistake I made and caught
After moving them, the audit **still reported the old positions**:
```
[CastAudit] INSIDE Ember Court | Corey at (-25329, 6153)
[CastAudit] INSIDE NPC | Delivery Driver at (-22465, 364)
```
Cause: my `dedupe_cast.py` keeps the **last** descriptor of each label. Descriptor order is not creation order, so it deleted the **new** copies and kept the **stale** ones. Verification with a position-aware check (`prune_stale_cast.py`) showed `keep=0 stale=2` — the moved actors had not survived.

Fix: deleted the two stale packages, re-ran each placement tool **once**, and confirmed with the position check: `keep=2 stale=0` at `(-25115, 5863)` and `(-22846, 560)`.

**Lesson recorded:** "keep the last" is only safe when duplicates are identical. When positions differ, the survivor must be chosen by position, not by order.

## 3. Second instance of the doubling trap
Re-running `place_d30_npcs.py` created a second `NPC | Smoke`, `NPC | D30` and `NPC | Stone` — the same `destroy_actor`-does-not-delete-packages trap (E143, E148). Deduped by package: **3 removed**, 35 cast entries.

## 4. Verified in the packaged build
```
CAST AUDIT   tested=38 buried=7   (was 9)
             remaining: 5 Soundwell spine members, Blaze, and Blick - Text
SWEEP        13/13 PASS
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```
Corey and the Delivery Driver are gone from the offender list; their old coordinates no longer appear.

## 5. What remains, and why
```
Soundwell | Seay · Sponsor rep · Gee · Roc   (4)
Cast | Blaze · Cast | Lauren                  (2, also inside the spine)
Cast | Blick - Text                           (1, apartment furniture)
```
Six of the seven are the **Soundwell/spine siting decision** from E149/E150 — the venue has `clear=0/25`. The seventh is a text renderer in the apartment, not a person.

## 6. Honest limits
- The clear points are grid samples at one height; a spot that measures clear can still look wrong next to furniture.
- `prune_stale_cast.py` hard-codes the two expected positions — it is a diagnostic, not a general tool.
- The dedupe trap will recur for every hand-placement tool until each is converted to package-level cleanup.

## Files
- `Tools/place_corey.py`, `Tools/place_d30_npcs.py` — new coordinates
- `Tools/prune_stale_cast.py` — position-aware stale detection
- `requirements/_stale_cast.json`, `_cast_dupes.json`
