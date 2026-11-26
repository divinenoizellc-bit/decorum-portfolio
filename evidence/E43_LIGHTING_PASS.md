# E43 — Lighting pass: the retained city rig replaced — **VERIFIED**

**Status: VERIFIED with frames.** The interior now reads as a lit room; all gates stay green.

## 1. What was wrong
The map inherited the city's lighting: **1 DirectionalLight at 50,000 lux**, **1 SkyLight at 1.0**, and **60 RectLights at 14,000–24,000 lumens**. That combination drowned every surface — earlier controls (dimming lights to 25%, exposure 2–6 EV → 13–16 EV, `HighResShot` → viewport) each changed nothing because the retained rig dominated.

## 2. What was done
1. Exported all **62 light packages** by world-partition descriptor and deleted them (editor closed, so the removal persisted).
2. Built a designed rig — **16 lights**, tagged `DECORUM_LIGHTING_R001`:
   - **Sun** 6,000 lux, warm white, movable, shadows
   - **Sky** intensity 0.35, movable, real-time capture
   - **Interiors**: 4 lamps in D30 (1,800 lm each), 2 per other premises (1,600–2,200 lm), 4,300 K, 160×40 cm rect, 1,400 cm falloff

## 3. Proof — the same two views, transformed
**`requirements/shots/D30_interior_lit.png`** — a real retail floor: dark ceiling with lit fixtures, blue-grey walls with chair rail, wood-and-brass display cases with glass tops and product, clothing racks with navy garments, garment tables, two upholstered chairs, tiled floor, daylight through the rear door.

**`requirements/shots/D30_npc_lit.png`** — the NPC as a clothed figure: navy shirt and arms, cream skin, dark hair, charcoal trousers and shoes, **casting a shadow on the wall** behind.

## 4. Gates (after the lighting change)
```
SUITE      Found 12 automation tests → all Success → EXIT CODE: 0
D30 LOOP   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP      Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 5. Remaining visual debt
- Five procedural premises are still **untextured white boxes** (visible from outside; interiors unfurnished).
- No atmospheric depth (fog/height fog), no exterior ground material polish.
- Characters are blockouts (no faces, no animation).
- The exposure volume is now redundant; it should be retired or re-tuned during the next lighting iteration.
- HUD is a single subtitle plate (no prompt/money/objective).

## Files
- `Tools/export_light_targets.py`, `Tools/build_lighting_rig.py`, `requirements/_lighting_rig.json`
- Shots: `D30_interior_lit.png`, `D30_npc_lit.png`
