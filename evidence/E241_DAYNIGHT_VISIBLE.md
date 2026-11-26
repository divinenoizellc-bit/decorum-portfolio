# E241 — Day/night is visibly real: my own intensity override was crushing daylight — VERIFIED

**Status: VERIFIED. Supersedes E238 (PARTIAL) and explains E239/E240: the district now clearly reads as noon and as
night, in two screenshots taken on the same camera.**

## 1. The root cause — my bug, not the world's
The level's directional light is **2500 lux**. Our tick wrote **6.0** every frame — a ~400× reduction — so the "sun"
was effectively off at *every* hour. That is why noon and night looked the same, and why the noon sky was dark navy:

```
[DecorumSun] base intensity 2500.00
```

## 2. The fix
Capture the level's intensity once and **scale** it instead of replacing it:
```
Scale = Clamp(SunIntensityForMinute / 6.0, 0, 1)
LightComp->SetIntensity(SunBaseIntensity * Scale)
```
Noon → 2500 (full daylight); night → ~8 lux (dark).

The sky audit also settled what draws the backdrop:
```
[DecorumSky] atmospheres=1 skylights=1 fog=0 skyspheres=0
```
A **dynamic** SkyAtmosphere and SkyLight, **no static skybox** — so the backdrop *can* respond, and now does.

## 3. Evidence — two images, one camera
- `requirements/shots/Sun_1200_E241.png` — bright blue sky, strong sun shadows (the pergola's stripe pattern on the
  plaza), white concrete reading as daylight
- `requirements/shots/Sun_2200_E241.png` — black sky, dark plaza, warm pools from the interior lights, benches lit
  from inside

Both runs: `cleanExit=True`, `fatal=False`.

## 4. What this fixes in the record
- E238's "day/night not visible" was **true at the time** and is **no longer true**; the cause was this same override.
- E239's diagnosis survived (statics dominate the plaza; atmosphere follows the sun).
- E240's retraction of the crash claim stands.

## 5. Honest limits
- The interior shop lights stay lit at 22:00 — a **design decision still unmade**: either shops are open at night or
  their lights should switch off with the clock.
- **Dusk/dawn were not photographed**; only noon and 22:00.
- Noon shadows are noticeably **hard/dark**; the level's art direction may want softer light or a different intensity
  scale.
- No pixel-brightness measurement — visual judgement of two frames.
- Suite unchanged at 25; no new automated check covers "the image looks different", only the mappings.

## 6. Next
Dusk (18:30) and a night with **interior lights gated by the clock**, which is the remaining piece that makes the
district feel like it has hours rather than a dimmer switch.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — base-intensity scaling, sky audit
- `requirements/shots/Sun_1200_E241.png`, `requirements/shots/Sun_2200_E241.png`
