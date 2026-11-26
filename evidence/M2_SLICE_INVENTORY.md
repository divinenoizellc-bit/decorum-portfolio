# M2 Slice World Inventory (evidence-based)

**Method:** headless level load (streamed actor set) + full asset-registry enumeration of the map's external actor packages. Raw data: `requirements\_slice_inventory.json`, `requirements\_external_actors_inventory.json`.
**Date:** 2026-11-22.

## 1. What the retained map actually contains
Full external-actor set for `L_Ardent_Metropolitan`: **860 packages**.

| Class | Count |
|---|---:|
| StaticMeshActor | 480 |
| LandscapeStreamingProxy | 256 |
| LocationVolume | 64 |
| RectLight | 34 |
| **BP_ArdentSportsCar_C** | 7 |
| Actor | 3 |
| TextRenderActor | 3 |
| WaterZone | 2 |
| DirectionalLight / PostProcessVolume / SkyLight / SkyAtmosphere / WorldPartitionMiniMap / PlayerStart / WorldDataLayers / Landscape | 1 each |
| **BP_StoneServiceLift_C** | 1 |
| BP_Ardent_Reservoir_C / BP_Ardent_River_C | 1 each |

Streamed-at-boot set: 76 actors (64 volumes, landscape, water, sky/light, river, reservoir, player start). The rest stream by cell.

## 2. The critical finding
**None of the slice premises are placed in this map as identifiable actors.** Zero matches for D30, Stone (beyond the lift BP), Blue Current, Meridian, apartment, bank, café, station, or transit across all 860 packages. The map is a **city shell**: landscape + street/streetscape meshes + light rigs + parked cars + the Stone lift + water.

The venue content (D30_R001/R002, Stone_*, Blue_Current_*, Central_*, D30_Clothing/Counter/Seating, etc.) exists as **packages in `Content\Decorum\World\`**, not as placed world content. This matches the blueprint's finding that normal story play *built* its venues at runtime rather than shipping them placed.

## 3. Consequence for M2
Assembling the four-block slice is a real content-production task, not a tuning task. The required sequence:
1. **Pick the slice frame** — the four-block envelope (blueprint: x −100…+300 m, y −200…+100 m at the D30 local frame; ~400×300 m).
2. **Assemble premises from content packages** — place D30 retail + receiving, Blue Current, Stone reception + workshop, apartment, bank, café, filling-station shop; each needs shell, interior, doors, lighting, nav, collision, access rules, stable IDs.
3. **Wire access** — doors/thresholds with interaction, legitimate access rules, staff-only boundaries.
4. **Verify** — playable walk-through, door-by-door, save/reload.

## 4. What this inventory rules out
- Claiming "8 premises exist" — false; 0 are placed.
- Claiming "the world is playable as a slice" — only the shell + a spawn work today.
- Building chunk 003 scenes before the receiving room exists — the scenes need the room.

## 5. Next item (in order)
**E16 — Assemble D30 Ice receiving room in the map** as the first premises. Acceptance evidence: the room exists in `L_Ardent_Metropolitan` as placed actors with a door, interior lighting, and nav; verified by a headless inventory query returning the room's actor set at the slice coordinates.
