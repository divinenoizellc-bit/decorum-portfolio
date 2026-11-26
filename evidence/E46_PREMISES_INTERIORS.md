# E46 — Interior fit-out for the Block B premises — **VERIFIED** (+ a serious process finding)

**Status: VERIFIED.** The bank, café and filling station now have real interiors, all gates green.

## 1. What was built — 36 fit-out pieces
| Premises | Fit-out |
|---|---|
| **Meridian Bank** | teller counter (wood) with dark top · glass security screen · vault door (navy) · writing desk · 2 leather chairs · waiting bench · planter |
| **Corner Cafe** | service counter (wood) with top · espresso machine · pastry case (glass) · two back shelves · chalkboard · 2 tables · 4 leather stools |
| **Filling Station Shop** | 2 gondolas with 3 shelves each · till counter (clear of the entry) · glass-fronted chiller · 3 stock boxes |

All pieces use the authored palette (`M_D30_wood`, `M_D30_charcoal`, `M_D30_glass`, `M_D30_navy`, `M_D30_leather`, `M_D30_masonry`).

## 2. Proof — frames
- `requirements/shots/Bank_interior.png` — counter with glass screen, vault door behind it, writing desk and chairs, tiled floor, dark ceiling.
- `requirements/shots/Cafe_interior.png` — counter with espresso machine and pastry case, two back shelves, chalkboard, two tables with stools.

## 3. A real regression, caught and fixed
The first fit-out put the filling station's **till counter 35 cm inside the door** → the sweep failed at that premises. Fixing the placement was not enough: the editor's tag-based destroy only sees **streamed** actors, so the old counter persisted as a duplicate. Correct fix: export the old fit-out packages by descriptor, delete them with the editor closed, then rebuild.

## 4. Serious process finding — silent edit failures
While debugging this round I proved that **several earlier PowerShell string replacements never applied** (the file still contained the old code): the "use viewport Screenshot for everything" change from round 38 was never in the source, and two shot views never existed. The binary was correctly built from the *unchanged* source, which is why "exposure changes had no effect" — **the capture path change had never landed either.**

Consequences now in force:
- all source edits go through a literal-match edit tool, then the file is **re-grepped** to prove the text is present;
- builds are verified by binary timestamp **and** by a log line that can only come from the new code;
- evidence claims are re-derived from run output, not from the intent of an edit.

## 5. Gates
```
SUITE   Found 12 automation tests → all Success → EXIT CODE: 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
```

## 6. Remaining
- The workshop and apartment still have plain shells and no fit-out.
- Bank/café interiors have no door surrounds, signage inside, or staff.
- Premises are unlit by sun through the new glass bays (interior lamps only).
- Street furniture/sidewalks still absent.

## Files
- `Tools/fitout_premises.py` · `Tools/export_fitout.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — views 7/8, viewport capture for all views
- Shots: `Bank_interior.png`, `Cafe_interior.png`
