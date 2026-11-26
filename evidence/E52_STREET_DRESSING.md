# E52 — Street dressing + an honest lighting dead end — VERIFIED (dressing) / OPEN (grade)

**Status: street furniture VERIFIED in frames; the washed-out look is now a documented open problem with the dead ends named.**

## 1. Street dressing — 45 pieces along three frontages
Per premises (bank, café, filling station):
- **pavement strip** (350 cm deep, masonry) along the frontage
- **5 bollards** along the kerb
- **2 street lamps** (pole + glass head)
- **bench** (seat + back, wood)
- **bin** (cylinder)
- **planter** (navy box + planting box)

Proof: `requirements/shots/Bank_frontage_street.png` — lamps, bollards, benches, planters all visible in the frontage line, with MERIDIAN BANK / FILLING STATION SHOP / D30 Ice / STONE MOTOR WORKS signage.

## 2. The lighting grade — dead ends found and named
The scene still reads washed out. Three hypotheses were tested this round:
1. **Post-process exposure volume** — set to histogram 13–16 EV, then 9–12 EV; re-shot on the (now correct) viewport capture path. **No visible change.** The Python-created volume does not influence the render, even though it persists in the map. Dead end.
2. **Sun intensity** — 6,000 lux → **2,500 lux**, sky 0.35 → 0.18, rig rebuilt (old 15 packages deleted). Frames show only a **marginal** darkening (`Bank_frontage_dim.png` vs `Bank_frontage_street.png`). The retained **sky atmosphere** and near-white albedo still dominate.
3. **Capture path** — already ruled out in E49 (viewport Screenshot respects PP; HighResShot does not).

**Conclusion:** the fix is not exposure anymore. It needs (a) **darker albedo per surface** — the masonry/plaster materials are near-white — and (b) **sky-atmosphere/skylight balance**, and (c) a colour grade applied by a route that is verified to work (a map default post-process volume placed in-editor rather than Python, or a project ini setting).

## 3. Gates
```
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SUITE   12/12 · EXIT CODE 0
```

## 4. Remaining
- Colour grade (above)
- Parked cars on the frontage (the retained BP exists; needs a spawn pass)
- Kerbs, road markings beyond the single yellow line, traffic signage
- Objective checklist HUD

## Files
- `Tools/build_street_dressing.py` — 45 pieces
- `Tools/build_lighting_rig.py` — sun 2,500 lux / sky 0.18
- Shots: `Bank_frontage_street.png`, `Bank_frontage_dim.png`, `Bank_frontage_exposure_test.png`
