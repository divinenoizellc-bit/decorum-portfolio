# E258 — Real garments and hair on the cast

**Status: VERIFIED in the packaged build.** The flat-tinted figures from E251/E253 are gone; the cast now wears the
authored City Sample clothing and real groom hair.

## 1. What was wrong
The assembly overrode every garment's material with a flat tint (`M_CastCloth`), which is why shirts read pale and
everyone looked like the same grey mannequin. Hair was never attached — the visible "hair" was part of the face mesh.
And during the garment rewrite the **idle call was accidentally deleted**, leaving the whole cast in the bind A-pose.

## 2. What was built
- **Authored garment materials**: the flat tint override is removed. Garment meshes keep their own
  `MI_f/m_nrw_*` material instances.
- **Garment variety from the asset set** (chosen by the npc-id hash):
  - female tops: `buttonDown`, `scoopneck`, `turtleneck`, `buttonOpen`;
  - male tops: `buttonDown`, `buttonDown_tie`, `buttonOpen`, `crewneck`, `turtleneck`;
  - bottoms: slacks / jeans / skirt (f), slacks / jeans / slacks_belt (m);
  - shoes: loafers (f) / oxfords (m).
- **Groom hair**: `UGroomComponent` attached to the per-character face mesh, with the City Sample
  `GroomBindingAsset` for that face (`GB_<f/m>_001_nrw_FaceMesh_Hair_*`). `HairStrandsCore` added as a module
  dependency.
- **Idle restored**: `FTN_N_Idle_Base` / `MTN_N_Idle` plays again, so the cast stands naturally.
- **Cook**: four new `DirectoriesToAlwaysCook` entries for the groom bindings and the f_001/m_001 hair folders —
  path-loaded assets do not cook by themselves (the E253 lesson).

## 3. Evidence (packaged Development build)
```
hair-bound=35   hair-missing=0
idle+rig lines=70   (every NPC logs "idle FTN_N_Idle_Base" or "idle MTN_N_Idle")
requirements/shots/Cast_Garments_Hair_E258.png   — D30 at 14:00: blue scoopneck top + grey skirt, hair, arms down
requirements/shots/Cast_Street_Garments_E258.png  — street portrait, dark tailored clothing
```

## 4. Honest limits
- Hair colour is the groom's default; no per-NPC tint yet.
- Garment choice is hashed, not authored per character (casting.json has no appearance fields yet).
- Faces are still static — the face mesh has no driver, so expressions do not change.
- Two characters in D30 appear to stand **on furniture** (bench/table). That is authored placement, not the assembly; it is the next fix.

## 5. Next
- Fix the furniture-placed NPCs (move the actors and save through the working World Partition path).
- Per-NPC appearance data (casting.json gains gender/garment/face/hair fields).
- Face presentation (driver or at least eyes/lashes/materials verified at close range).
- Prove pad stick movement, then build and verify Shipping.
