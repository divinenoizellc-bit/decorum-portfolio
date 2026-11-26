# E93 — Crowd body attempt: assembled, still not shippable — PARTIAL

**Status: PARTIAL.** The crowd body now assembles correctly in code, but it renders as a headless grey torso, so it stays disabled and the blockout remains the visual.

## 1. What the probe found (good news)
`/Game/CitySampleCrowd` contains everything a character needs:
- **135 skeletal meshes** (body, per-garment clothing, male and female, three weight classes)
- **3 skeletons** (`SK_Base`, `metahuman_base_skel`, `Face_Archetype_Skeleton`)
- **151 animation sequences**, including `Loco/MTN_N_Idle`
- **4 animation blueprints**, 8 physics assets

## 2. What was built this round
`ADecorumNpc` now has a real crowd assembly behind `bUseCrowdVisual`:
1. `m_tal_nrw_body` on a skeletal component
2. **shirt** (`m_tal_nrw_buttonDown`) as a second component with `SetMasterPoseComponent` so it follows the body
3. idle animation `MTN_N_Idle`
4. per-character skin material swapped in for the default

Material problem found and documented:
```
m_tal_nrw_body slot 0 = M_DebugPink        ← every crowd body ships pink
/Game/CitySampleCrowd/Character/Male  → 0 materials
/Game/CitySampleCrowd/Character/Female/NormalWeight/Materials → 0
/Game/CitySampleCrowd/Character/Female/f_001/Materials/M_BodySynthesized → exists
```
So the skin has to be borrowed from a per-character folder. Doing that produced `body material -> M_BodySynthesized` on every NPC.

## 3. Why it was reverted
`requirements/shots/Crowd_body_test.png` shows the result: **headless grey torsos** in the venue. The MetaHuman is not one mesh — the head, eyes, lashes and each garment are separate meshes sharing a skeleton, and the borrowed material is a grey default, not a finished look. That is worse than the stylized blockout, so `bUseCrowdVisual` is back to **false** and the blockout is the visual again (`Blockout_restored.png`).

The assembly code **stays in place behind the flag** so finishing it is one focused job rather than a rewrite.

## 4. What a finished pass needs
1. Head mesh + `M_HeadSynthesized` from the same per-character folder.
2. Eye and lash meshes (they exist in `f_00X/Materials`).
3. Garment set (buttonDown / jeans / shoes) with their own materials.
4. A per-NPC character pick (f_001…f_0NN) so the cast is not all one person.
5. Validated in-scene, not in a test harness.

## 5. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)
```

## Files
- `Source/Decorum/Private/DecorumNpc.cpp`, `Public/DecorumNpc.h` (flag + assembly)
- `Tools/probe_skins.py`, `probe_bodies.py`, `probe_crowd_mats.py`, `probe_male_mats.py`, `probe_female_mats.py`
- Shots: `Crowd_body_test.png` (failed attempt), `Blockout_restored.png`
