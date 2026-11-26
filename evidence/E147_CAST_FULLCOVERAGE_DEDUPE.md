# E147 — Every cast member audited; 17 duplicates deleted; 12 of 35 clip — VERIFIED (coverage), 12 UNFIXED

## 1. The blind spot closed
E146 admitted the audit only saw `Cast | ` labels, leaving the hand-placed characters uninspected. `export_cast_boxes.py` now matches three families:
- `Cast | …` (table-driven),
- `NPC | …` (hand-placed in D30/Stone Auto),
- **any label whose last segment equals a display name from `casting.json`** (`Soundwell | Gee`, `Ember Court | Corey`, `Soundwell | Sponsor rep`, …).

Furniture sharing a venue prefix (`Soundwell | wall_right`) is not matched. Class inspection was tried first and abandoned: `descriptor.class_` comes back as an **empty `SoftObjectPath`**, not a usable name.

## 2. What full coverage immediately exposed: duplicates
```
[CastExport] wrote 52 entr(ies): cast=22, named=18, npc=12
[CastDupes]  Ember Court | Brewer x3 · Corey x3 · Los x2 · Preme x3 · Tone x2
            NPC | D30 x3 · Delivery Driver x3 · Smoke x3 · Stone x3 · Soundwell | Sponsor rep x2
[CastDupes] 17 duplicate package(s) to remove
```
Repeated tool runs had been **stacking copies of the same character on the same spot** — the same destructive-removal trap as the props (E143), just never caught for cast.

Removed at package level with the editor closed: **17 deleted, 0 missing**. Re-export: **35 entries (cast=22, named=9, npc=4)**, and `CastDupes` now reports **0 duplicates**.

## 3. The real clipping number
```
[CastAudit] RESULT: tested=35 buried=12 of 35
```
Grouped by cause — **none of it is placement tuning any more, it is venue geometry**:
```
5  Soundwell cast (Seay, Sponsor rep, Gee, Roc, Blaze) inside Ardent_Central_Spine_00_C007
3  Velvet Current cast (Clay, K.E, Content Lead) under/inside LandscapeStreamingProxy
1  Ember Court | Corey inside "Ember Court | table"
1  D30 Delivery Driver inside "D30 Ice | plaster"
1  Blick - Text inside "Apartment | furniture 13"
1  Lauren inside the same central spine
```
The pattern is clear: **Soundwell's interior overlaps the city's central spine building**, and **Velvet Current's floor sits below the landscape**. Those are venue-siting problems, not NPC-placement problems, and fixing them means moving either the venue or the character — a decision, not a nudge.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
CAST TOTAL       35 unique, 0 duplicates
CAST CLIPPING    12 of 35
```

## 5. Honest limits
- 12 clipping NPCs remain **unfixed**; they need venue-level decisions (move Soundwell out of the spine, raise Velvet Current above the landscape).
- The body probe still assumes a floor-standing NPC and tests only WorldStatic.
- Dedupe kept the **last** descriptor of each label; if that copy was the badly placed one, the survivor is arbitrary — though all duplicates shared a position.
- Actor text labels (`Blick - Text`, `Stone - Text`) are treated as cast; they are text renderers, so their "clipping" means the text box is inside furniture.

## Files
- `Tools/export_cast_boxes.py` — three label families, casting.json display names
- `Tools/dedupe_cast.py` — duplicate detection by label, package list output
- `requirements/_cast_dupes.json` — the 17 removed packages
