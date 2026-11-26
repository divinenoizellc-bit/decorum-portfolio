# E253 — The rigged cast actually ships: cook directives, SM6 cook, packaged proof

**Status: VERIFIED in the packaged Development build.** E251 assembled the cast in the editor; this round closed the gap
between "works in the editor" and "works in the shipped binary".

## 1. The gap the packaged build exposed
The first packaged run after E251 logged, for **every** NPC:
```
[DecorumNpc] npc_stash rigged body missing; keeping blockout
…
rigged=0 missing=35
```
Cause: `BuildRiggedBody()` loads crowd meshes by **path at runtime**, so no packaged asset referenced them and the cooker
never included them. The cast fell back to blockout in the shipped build only.

## 2. Fix — cook the assets the assembly needs
`Config/DefaultGame.ini` now always cooks exactly what the assembly touches (not the whole 6 GB crowd folder):
```
+DirectoriesToAlwaysCook=(Path="/Game/Decorum/Characters")
+DirectoriesToAlwaysCook=(Path="/Game/CitySampleCrowd/Character/Female/NormalWeight/Meshes")
+DirectoriesToAlwaysCook=(Path="/Game/CitySampleCrowd/Character/Male/NormalWeight/Meshes")
+DirectoriesToAlwaysCook=(Path="/Game/CitySampleCrowd/Character/Female/f_001/Face")
+DirectoriesToAlwaysCook=(Path="/Game/CitySampleCrowd/Character/Male/m_001/Face")
+DirectoriesToAlwaysCook=(Path="/Game/CitySampleCrowd/Character/Anims/Loco/FTN_Set")
+DirectoriesToAlwaysCook=(Path="/Game/CitySampleCrowd/Character/Anims/Loco/MTN_Set")
```

## 3. Verification in the shipped build
```
shaderplatform="PCD3D_SM6"                      ← SM6 (E252) actually active
[DecorumCast] cast floor: 35 placed, 0 spawned  ← driver is authored content, no runtime fallback
rigged=35 missing=0                             ← every NPC assembled from the crowd assets
[DecorumAllCast] missing scenes=0 · 38 chapters complete=38 · ALL CAST PASS
[DecorumScheduleProbe] hour=14 on=30 off=5      ← schedules still work with the new cast
[DecorumNpcShot] npc_blick rigged=1
```
- `requirements/shots/Cast_Rigged_Packaged_E253.png` — packaged build, 14:00, `npc_blick` as a complete figure: head, face, hair, torso, arms, legs standing on the street, with the "E — Talk to Blick" prompt.
- `requirements/shots/SM6_Enabled_E252.png` — the SM6 checkbox ticked in Project Settings.

## 4. Honest limits
- The assembly still uses **flat-tinted** cloth and skin; authored garment material colours are not sampled yet, so shirts read pale under warm light.
- **No groom hair**: hair comes from the crowd face mesh only; the groom path is available but unwired.
- **Faces are static** — no Control Rig driver; expressions do not change.
- Gender/variant selection is **hashed from the npc id**, not authored per character.
- The packaged portrait is one NPC; the walk proves scene reachability, not appearance for all 35.

## 5. Next
- Sample the authored garment materials instead of flat tints; wire groom hair and a face driver.
- Gamepad end-to-end injection and the certification hardening pass remain from the same goal.
