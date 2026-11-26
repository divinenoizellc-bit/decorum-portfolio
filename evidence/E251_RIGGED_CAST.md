# E251 — The cast is rigged now: real skinned bodies, clothes and heads from assets already in the project

**Status: IN AND VERIFIED.** The blockout columns are gone for every NPC that has crowd assets available.

## 1. What was actually blocking, and how it was removed
The audit said "rigged character art needs a licence or a Fab claim". That was wrong: the project already ships the
whole **City Sample crowd character set** — skinned body meshes, fourteen garment meshes, shoes, per-character face
meshes, and locomotion animations — all on one skeleton (`SK_Base`) for body/garments. What was missing was the
assembly, not the art.

`ADecorumNpc::BuildRiggedBody()` now assembles, per NPC:
- **body**: `f/m_tal_nrw_base`, skinned, with a per-character tinted skin material
  (`M_CastSkin`, authored in-project, vector parameter `Tint`, five tones picked from the id hash);
- **garments**: button-down shirt, slacks and shoes as three skeletal components on **master pose**, so they follow the
  body's animation for free, tinted through `M_CastCloth` (shirt hue from the id hash, dark trousers, near-black shoes);
- **head**: the per-character crowd **face mesh** (15 authored slots: head, teeth, eyes, lashes, occlusion) attached at
  the body root — the fix for the first attempt's floating head was that the mesh is authored in character space, so
  adding the head-bone offset lifted it clear of the shoulders;
- **idle**: `FTN_N_Idle_Base` / `MTN_N_Idle` played looping;
- the blockout parts are hidden once the rigged body exists, and remain the fallback when an asset is missing.

## 2. Evidence
```
[DecorumNpc] npc_d30 body slots=1 bounds=X=26.471 Y=50.658 Z=88.120       ← 176 cm tall, real proportions
[DecorumNpc] npc_d30 garment tal_nrw_buttonDown mesh=f_tal_nrw_buttonDown bounds=X=26.274 Y=50.909 Z=88.123
[DecorumNpc] npc_d30 garment tal_nrw_slacks   … / tal_nrw_loafers …
[DecorumNpc] npc_d30 head assembled (bounds X=13.183 Y=20.123 Z=21.698)
[DecorumNpc] npc_d30 head bone head
[DecorumNpc] npc_d30 rigged body (female) with 3 garment(s)
[DecorumNpcShot] npc_d30 rigged=1   ·  npc_blick rigged=1
SUITE 26/26
```
- `requirements/shots/Cast_Rigged_D30_E251.png` — NPC in the D30 shop: head, shoulders, arms, dark trousers and shoes, standing on the floor.
- `requirements/shots/Cast_Rigged_Street_E251.png` — street NPC under daylight.

## 3. What is still not right on the cast, stated plainly
- The **shirt tint reads pale** in the shop's warm lighting; trousers and shoes read correctly dark. Next pass: sample the authored `MI_f_nrw_*` garment material colours instead of a flat tint.
- **No hair**: the crowd hair is Groom assets bound to the face mesh; the component path exists (`GroomComponent`, `GroomBindingAsset` are available) but is not wired yet.
- **Faces are neutral**: the face mesh has no driver (no Control Rig/face anim), so expressions do not change.
- Body/garments use one gender per NPC by id hash; variant selection is hashed, not authored per character.

## 4. Files
- `Source/Decorum/{Public,Private}/DecorumNpc.*` — `BuildRiggedBody`, garments, head, idle
- `Content/Decorum/Characters/M_CastSkin.uasset`, `M_CastCloth.uasset`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumNpcShot=<npc_id>` portrait harness
