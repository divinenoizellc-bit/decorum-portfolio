# E122 — Hands, hair shapes and coats/bags give the cast distinct silhouettes — VERIFIED

**Status: VERIFIED visually (`requirements/shots/NPC_variety_E122.png`). Primitives are now near their limit.**

## 1. What was added
Hands were the most obvious absence — an arm that ends in nothing reads as a stick:
- **Skin spheres** at both arm ends, so limbs terminate properly.
- **Three hair shapes** by stable hash: short cap, taller swept-back, longer to the neck.
- **Coat or bag, never both**: one variant in three gets a coat skirt over the hips, one gets a side bag. At distance the **outline** distinguishes people more than colour does.

Part counts in the packaged log: `npc_smoke 21 parts`, `npc_d30 20 parts`, `npc_driver 21 parts` (was 16).

## 2. Gate check after the change
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
NAV              Path found: points=2 length=417.6 cm
```

## 3. Honest assessment — diminishing returns
Two rounds of primitive work moved the cast from "featureless black column" to "recognisable blockout person with a face, hands, and a varied outline". A third round of primitive tweaks would add little: the remaining gap is not colour or proportion, it is **the absence of character art** — rigged meshes, cloth, faces, animation.

That is a content-production decision and it needs assets this agent cannot obtain:
- free Fab humanoid/MetaHuman characters (project policy: free first), claimed by the creator, or
- a commissioned/licensed character set.

Until then this is the ceiling for the cast.

## 4. Files
- `Source/Decorum/Private/DecorumNpc.cpp` — hands, hair variants, coat/bag variants
- `requirements/shots/NPC_variety_E122.png`
