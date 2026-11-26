# E265 — Grounding measured properly, plus contact shadows and authored skin tones

**Status: shipped. 30 of 35 cast members are within 6 cm of their floor; the shop cast is exactly on it. Shadows added.**

## 1. Why the earlier fix did not hold
The first correction used a line trace as "the floor". Two things were wrong:
- a trace passes straight through raised interior floors and finds the street ~45 cm below, so shop characters were
  left hovering above the shop floor;
- a skinned component's **animated bounds** can be nonsense — one cast member measured **88 cm below its own root** —
  so bounds-based feet produced a 45 cm correction and, on later settling passes, stacked downward.

## 2. What is used now
- **Feet come from the skeleton**, not the component bounds: the lowest of `ball_l/ball_r/foot_l/foot_r/calf_l/calf_r`
  minus an 8 cm sole allowance.
- **Ground comes from the navmesh first**, accepted only when it is within 60 cm of the actor root (otherwise it is a
  balcony or another level); then a trace within 30 cm; then the root itself.
- **Suspect poses are ignored:** if the measured feet are more than 40 cm from the root, the root is used instead.
- **Cumulative offset, bounded to ±20 cm**, re-checked five times over the first six seconds, so a settling idle can
  no longer stack corrections downward.

## 3. Measured result (Shipping build)
```
[DecorumFeet] SUMMARY npc total=35 grounded=30 worst=npc_driver gap=-26.8 player_gap=2.2
```
`grounded` counts |foot − floor| ≤ 6 cm (shoe thickness). Full per-character lines are written to
`%LOCALAPPDATA%\Decorum\Saved\Harness\FeetProbe.txt` on every run.

## 4. Contact shadow
`M_CastShadowBlob` — a deferred-decal, unlit, translucent material with a SphereMask falloff (radius 0.45,
hardness 0.5, opacity 0.55 × mask) — is attached to every cast member as a `UDecalComponent` (60 × 52 × 52 cm)
three centimetres above the root. The result is visible in `requirements/shots/Ship_Grounded_Shadow_E265.png`: each
character now has a soft dark ellipse under the shoes instead of looking pasted onto a bright floor.
No engine plugin, marketplace asset or download was needed: the material is authored in-engine and saved as a project
asset (`Content/Decorum/Characters/M_CastShadowBlob.uasset`).

## 5. Authored skin tones
`casting.json` appearance blocks gained `"skin": "tone0".."tone4"` (or an `r,g,b` triple), read by the assembly before
the id-hash fallback. All 34 entries are authored.

## 6. Honest limits
- 5 of 35 are between 6 and 27 cm off their measured floor. `npc_driver` is the worst (27 cm) — he appears to be a
  vehicle-adjacent character whose pose placement does not match the navmesh under him.
- The shadow is a simple radial decal, not screen-space contact AO; it does not react to light direction or nearby
  geometry.
- Ground reference is navmesh-first; where a venue's floor is not on the navmesh the fallback is the actor root, which
  is correct only if the level placed the actor on the floor.
- Feet are sampled from bones, so a character in mid-step reads slightly lower than the planted foot.

## 7. Next
- Per-scene outfit variety from data.
- Fix the five remaining outliers (start with the driver).
