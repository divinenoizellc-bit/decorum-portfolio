# E239 — Lighting diagnosis: the sun is live and drives the sky, but 34 static interior lights dominate — PARTIAL

**Status: PARTIAL. The E238 mystery is explained. Day/night changes the **sky**, not the plaza, because the district's
visible light mostly comes from static shop lights. The night shot also crashed the GPU.**

## 1. The audit — every light, with mobility
```
DirectionalLight_…  class=DirectionalLight  mobility=EComponentMobility::Movable  intensity=3.82  rot=(-44,-16,0)
PointLight × 3      class=PointLight        mobility=EComponentMobility::Static   intensity=5200.00
PointLight × 1      class=PointLight        mobility=EComponentMobility::Static   intensity=3200.00
PointLight × 2      class=PointLight        mobility=EComponentMobility::Static   intensity=1800.00
PointLight × 1      class=PointLight        mobility=EComponentMobility::Static   intensity=1400.00
… 34 lights in the frame's cull list
```
So **the sun is Movable and is being rotated** (its logged pitch matched the clock exactly in E238) — the earlier
guess that it might be static or unbound was wrong.

## 2. The decisive probe — turn the sun off
`Noon_kill_E239.png` vs `Noon_live_E239.png`: with the sun forced to zero intensity the **sky goes dark blue** while
the plaza stays lit by the interior point lights. **The atmosphere is genuinely driven by the sun**; the *ground* is
not, because 5200-intensity static point lights carry it.

## 3. Why 07:00 and 19:00 looked the same
Two compounding reasons:
1. **Elevation symmetry**: 07:00 and 19:00 sit at the same altitude by construction (−15.6°), so the sky is equally
   bright at both.
2. **Static interior lights dominate the plaza**, so the sun's 3.82 intensity and its shadow direction barely register
   against 5200-intensity point lights.

## 4. The night attempt crashed
`-DecorumSunShot=22` produced a **GPUCrash**: `D3D device removed reason -2005270522`, Aftermath dump, no screenshot.
Night is therefore **not photographed**, and whether the game is stable at night is an open question — a serious one,
because a shipping game must survive its own night.

## 5. What is proven and what is not
**Proven:** the sun is Movable; the clock moves it exactly; the sky follows it (kill-probe); day/night lighting changes
the sky.
**Not proven:** that a player sees meaningful day/night in the street; that night is stable; that shadows shift
visibly.

## 6. Next
1. **Compare hours that differ in elevation** (e.g. 08:00 vs 16:00) — the fair visual test for sky brightness.
2. **Investigate the night GPUCrash** before anything else; a crash is worse than a flat picture.
3. Decide the design: either accept that interiors are lit 24/7 (and say so), or gate/mute interior lights by clock so
   the street reads as night.

## 7. Honest limits
- The kill-probe is a single noon frame; no measurement of pixel brightness, only visual judgement.
- Light counts are from a frame's cull list, not a scene inventory.
- The crash may be driver-level (RTX 2060 Max-Q, driver 610.88) rather than caused by the night setting.

## Files
- `requirements/shots/Noon_live_E239.png`, `requirements/shots/Noon_kill_E239.png`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumLightAudit`, `-DecorumLightKill`, `-DecorumSunKill`
