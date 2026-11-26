# E16 — D30 Ice venue assembly (M2)

**Status: assembly VERIFIED. Door interaction + nav remain OPEN — not claimed.**

## What was assembled
The D30 Ice venue was placed into `L_Ardent_Metropolitan` from the recovered construction index (`Tools/D30_Building_Index.json`, 147 KB) and the 13 retained built meshes (`Content/Decorum/World/D30_R001/Meshes/SM_D30_<id>`):

| Element | Spec | Placed |
|---|---|---|
| Mesh pieces | 13 ids (concrete, floor, plaster, charcoal, masonry, glass, brass, wood, cream, navy, leather, light, soil) | ✅ 13 actors |
| Ceiling lights | 6 rect lights, 36,000 lm, 170×42 cm, radius 1,450 cm, 3,700 K | ✅ 6 actors |
| Store sign | "D30 Ice", world size 110 cm, local (−550, −38, 645) | ✅ 1 actor |
| Origin / yaw | (−24,145.9, 1,010.4, −319.1) cm / −98.84° | applied |
| Tag / folder | `DECORUM_D30_ICE_R001` / `DECORUM/Buildings/D30_Ice` | applied |

Script: `Tools/place_d30_venue.py` (idempotent — removes prior tagged actors before placing).

## Verification (streaming-independent)
World Partition only exposes streamed actors (76 at boot), so verification used durable evidence:

1. **External-actor package count**: 998 → 1,018 files on disk; **20 new packages created at 12:53:46**, the exact assembly moment.
2. **Asset-registry class histogram delta** (exhaustive, no streaming):
   - StaticMeshActor 480 → **493** (+13)
   - RectLight 34 → **40** (+6)
   - TextRenderActor 3 → **4** (+1)
   - Total 860 → **880** (+20)
3. **Label strings read directly from the new packages**: `D30 Ice | floor`, `D30 Ice | concrete`, `D30 Ice | ceiling light`, `D30 Ice | store sign` (9 of 20 packages contain the 4 probe strings searched).

Raw evidence: `requirements\_d30_assembly.json`, `requirements\_d30_assembly_verification.json`.

## Honest gaps (OPEN)
- **No interaction door yet.** The room shell has openings, but there is no door actor, no threshold, and no access rule (public/staff) implemented.
- **No nav bounds/nav data yet.** Pedestrian/nav agent cannot path inside the room.
- **No play-through evidence.** No walk-through or spawn-at-door test.
- **Interior verification is structural, not visual** (headless run; NullRHI — no screenshots).

## Next items in order
1. **E17 — Door + access rule**: C++ interaction door actor (public/staff), placed at the D30 entrances, with an automation test proving state/open rules.
2. **E18 — Nav bounds over the venue** + nav data build + a pathing test.
3. **E19 — Slice walk-through test**: spawn at D30 door, enter receiving, leave; verified headlessly.
