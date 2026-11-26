# E146 — Obstruction-aware cast placement: 21 → 6 clipping, and a false alarm corrected — PARTIAL

**Status: PARTIAL. Placement improved and verified; six NPCs still clip. One alarming claim from this round was wrong and is corrected below.**

## 1. What changed in `place_casting.py`
The old placement put every table-driven NPC on a line (`ly = half_d * 0.45`) with no regard for furniture. It now:
1. **Loads the venue's actors** from descriptors (their descriptor bounds are accurate for our StaticMeshActors),
2. **filters out non-obstacles**: volumes and zones report absurd bounds — a river water zone measured **9.2 million units across**, and a nav-bounds box was blocking every candidate,
3. **tests a body band** from 30 cm to 150 cm above the floor, so the floor slab and ceiling do not count as obstacles,
4. **searches outward** (5 × 5 offsets, up to 280 cm) for the first clear slot.

Two bugs found while building it, both recorded because they are instructive:
- the first body test included the **floor**, so every slot read as blocked (18 warnings);
- after filtering, blockers turned out to be **volumes**, not furniture.

## 2. Result
```
before: 21 of 45 audited cast clipping
after:  6 of 22 audited cast clipping
warnings about unslotable NPCs: 18 -> 4
```
Post-fix offenders: `Clay`, `K.E`, `Content Lead` (landscape + Velvet Current), `Blaze`, `Lauren` (Ardent central spine), `Blick - Text` (apartment furniture). Four venues still could not place every NPC — D30 reports a large `D30 Ice | wood` piece covering its slots, Velvet Current runs out of clear space against its plinth.

## 3. The false alarm, corrected
Mid-round I concluded that re-running `place_casting.py` had **deleted 23 NPCs** (45 → 22 "Cast |" actors) and reported it as a regression. That was wrong twice over:
- the hand-placed characters use **their own labels** (`Soundwell | Gee`, `Ember Court | Corey`, `D30 | Smoke`), never `Cast |`, so they were never in that count;
- re-running their tools shows they place and save: `Corey`, `Brewer`, `Preme`, `Sponsor Rep`, `Smoke`, `D30` all logged `save=True`.

The 45 → 22 change is **deduplication** of table-driven cast: each display name now appears once. Pre-existing duplicates were found in the hand-placed set (`Los x2`, `Tone x2`), which this round did not touch.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
CAST CLIPPING    6 of 22 audited
```

## 5. Honest limits
- **The audit only sees `Cast |` labels.** The hand-placed NPCs (Gee, Roc, Seay, Los, Tone, Corey, Brewer, Preme, Sponsor, Smoke, D30) are **not audited at all** — roughly a third of the cast is uninspected.
- The body band assumes the NPC stands on the venue floor; NPCs on a step or slope would be measured wrongly.
- Four venues still cannot place everyone, so those NPCs fall back to the intended slot and may clip.
- Duplicates exist (`Los x2`, `Tone x2`) and were not cleaned this round.
- "Clipping" here means body-volume overlap with WorldStatic; whether it reads badly on screen is unjudged.

## Files
- `Tools/place_casting.py` — furniture loading, volume filtering, body band, slot search
- `Tools/export_cast_boxes.py`, `Tools/audit_cast_presence.py`, `Tools/probe_named_npcs.py`
