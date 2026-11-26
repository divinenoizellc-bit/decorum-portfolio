# E41 — Humanoid blockout bodies for NPCs — **SILHOUETTE VERIFIED, colour binding open**

**Status: the humanoid is built and renders as a person. Shirt colour still renders white — cause identified, fix pending.**

## 1. What changed
NPCs were a checkered column. They are now a **13-part humanoid blockout** built from engine primitives at runtime:
- feet (10×26×7) · legs (13 cm dia × 82) · hips · torso (34×21×52) · arms + forearms · neck · head (22×20×24) · hair cap
- assembled so a standing figure is ~180 cm with feet 4 cm above the floor
- collision keeps `ECC_Visibility` ignored (people must not block interaction sight lines)
- the old column is hidden but retained for collision/bounds

## 2. Two real bugs found and fixed on the way
1. **Inherited non-uniform scale.** Parts attached to the stand-in cube inherited its `(0.5, 0.5, 1.8)` scale, squashing the figure into a plank (world 0.17/0.10/0.94 for an intended 0.34/0.21/0.52). Fixed with an **unscaled scene root** — but the fix only took effect after the **saved NPC instances were re-placed**, because persisted actors keep their old component layout. Re-placing produced exact transforms (diagnostics confirm feet at z −315.1 on a −319.1 floor, torso 34×21×52).
2. **Editor property writes on world-partition actors do not persist** (`save=False`). Shirt colour therefore derives from `NpcId` at runtime instead of from editor data.

## 3. Proof
`requirements/shots/D30_npc_blockout.png` — a standing humanoid beside the counter: head, dark hair cap, torso, arms at the sides, legs and feet. Readable as a person at conversational distance.

Diagnostics from the run:
```
[DecorumNpcDiag] base material = M_DecorumBlockout
[DecorumNpcDiag] torso material = MID_M_DecorumBlockout_5
[DecorumNpcDiag] torso Color param = 0.10/0.14/0.24   (navy, correct)
```

## 4. Open defect — colour renders white
The MID holds the correct colour and is applied to the component, yet the body renders white. Two contributing causes, both identified:
- **Material connection unverified**: `create_blockout_material.py` reports "connected base color via pin 'RGB'", but the compiled result defaults to white — the Python `connect_material_property` call returns without error even when the connection does not take. The material must be rebuilt with the connection verified (or per-colour material assets created directly, no parameters).
- **Exposure clipping**: the whole interior still clips; near-white surfaces hide any light albedo.

## 5. Next
1. Rebuild the blockout material with a verified BaseColor connection (or eight flat per-colour material assets: skin, trousers, shoes, hair, four shirts).
2. Lower the exposure clamp — the scene is clipping and it is masking material work.
3. Re-shoot views 4/5/6: humanoids in conversation, HUD, and the retail floor.

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Public/DecorumNpc.h` — blockout build, scene root, per-NpcId colours, diagnostics
- `Tools/create_blockout_material.py`, `Tools/set_npc_colors.py`
- `requirements/shots/D30_npc_blockout.png`
