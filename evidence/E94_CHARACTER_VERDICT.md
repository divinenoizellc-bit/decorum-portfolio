# E94 — Character verdict: crowd assembly is asset-blocked; blockout detailed — VERIFIED (as a decision)

**Status: VERIFIED as a decision record.** The real-character path is blocked by missing content, and that is now proven rather than suspected. The blockout was improved in the meantime.

## 1. Why the crowd body cannot be finished from what is in the project
Probing `/Game/CitySampleCrowd` (1,434 assets) turned up:
- **135 skeletal meshes** — body, garments, three weight classes
- **3 skeletons**, **151 animations**, **4 animation blueprints**, 8 physics assets
- **no character blueprint** (`Blueprint` query: **0**)
- **no assembly/preset data** — the only "assembly-like" hits are **3 UserDefinedStructs**
- per-character folders (`f_001`, `m_001`) contain a **face mesh**, hair grooms and **material instances** — *not* a complete character

And the material situation:
```
m_tal_nrw_body slot 0 = M_DebugPink        (every crowd body ships pink)
/Game/CitySampleCrowd/Character/Male                      -> 0 materials
/Game/CitySampleCrowd/Character/Female/NormalWeight/Materials -> 0 materials
/Game/CitySampleCrowd/Character/Female/f_001/Materials/M_BodySynthesized -> exists (grey default)
```

**Conclusion:** City Sample crowds are assembled at runtime by the crowd system (Mass + its own data), which is not part of this project. A MetaHuman figure therefore needs either the City Sample crowd assembly content or a real humanoid asset — i.e. **an asset dependency, not a coding gap**.

## 2. What was improved instead
The blockout gained **2 eyes and a belt** (13 → **16 parts**), so the figure reads as facing forward rather than as a plain column. Every NPC keeps per-character shirt materials.

`requirements/shots/Blockout_v2.png` — Smoke in the D30 showroom.

## 3. What a finished character pass needs (one focused job)
1. A humanoid asset with a full material set — e.g. a free Fab character (user claims it) or the City Sample crowd assembly content.
2. Per-NPC variety (body, hair, clothing) from that asset's options.
3. In-scene validation, not a harness test.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)
```

## Files
- `Source/Decorum/Private/DecorumNpc.cpp` — blockout details, crowd assembly behind `bUseCrowdVisual=false`
- `Tools/probe_char_folder.py`, `probe_mass.py`
- Shots: `Blockout_v2.png`, `Crowd_body_test.png` (the failed attempt, kept as evidence)
