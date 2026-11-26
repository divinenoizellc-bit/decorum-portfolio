# E260 — Each character's look is authored data

**Status: DONE and verified.** Gender, top, bottom, shoes, hair and face archetype now come from `casting.json`;
the id hash is only a fallback for entries without an appearance block.

## 1. What changed
- `FDecorumCastingTable` gained `FAppearance { Body, Top, Bottom, Shoes, Hair, Face }` and
  `AppearanceFor(NpcId, Out)`; the parser reads an optional `"appearance"` object per cast entry.
- `ADecorumNpc::BuildRiggedBody` prefers the authored values: body decides gender, `top/bottom/shoes` become the
  garment stems, `hair` the groom, and `face` the archetype used for **both** the face mesh and the groom binding
  path (`GB_<face>_nrw_FaceMesh_<hair>`). Empty fields fall back to the old hash behaviour.
- All 34 cast entries in `Content/Story/casting.json` now carry an appearance block.

## 2. Data that had to be honest
The first authorship pass produced **missing groom assets** (`Hair_S_Messy`, `Hair_S_BuzzCut`, `Hair_S_Updo` …):
those names exist as bindings but not under every face's `Hair/Hair` folder. The facing rule is per-archetype, not
global. The data was regenerated from the asset registry itself — for each NPC a face archetype is chosen from those
that actually have grooms, then a hair from that face's own list.

## 3. Evidence (editor run, `-DecorumNpcShot=npc_d30`)
```
missing assets: 0
npc_stash          hair Hair_S_Pixie       on f_002 (binding ok)
npc_k_e            hair Hair_S_Messy       on m_002 (binding ok)
npc_content_lead   hair Hair_S_LowPonytail on f_003 (binding ok)
npc_delivery_driver hair Hair_S_PulledBack on m_004 (binding ok)
npc_stone_text     hair Hair_S_BuzzCut     on m_004 (binding ok)
npc_shake          hair Hair_S_Updo        on f_004 (binding ok)
```
Screenshot `requirements/shots/Cast_Appearance_Data_E260.png`: three different characters in D30 — a man in a blue
button-down and grey slacks, a man in a shirt and dark jeans, a woman in a light top and dark jeans, each with a
different face and hair.

## 4. Honest limits
- Appearance is per entry, not per scene: a character wears one outfit for the whole story.
- Skin tone is still chosen by id hash; the appearance block has no skin field yet.
- Faces remain static: the archetype changes which head is drawn, not what it does.
- Garment validity is enforced by authoring, not by runtime validation (a typo in `top` falls back to the default stem).

## 5. Next
- Face presentation (close-range check, then a driver if feasible).
- Pad-stick proof.
- Shipping build and gate sweep.
