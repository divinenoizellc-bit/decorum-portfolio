# E238 — The clock drives the sun actor, but the district does not visibly change — PARTIAL

**Status: PARTIAL. The mapping is correct and proven; the visual result is not. Two screenshots that should look
different look the same, and that is the headline.**

## 1. What works
`UDecorumTimeSubsystem` gained pure mappings:
- `SunPitchForMinute` — 06:00 horizon, **−70° at noon**, below the horizon (+25°) at night
- `SunIntensityForMinute` — 6.0 at noon, 0.02 at night
- `SunYawOffsetForMinute` — −90° at sunrise, 0 at the 13:00 midpoint, +90° at sunset

The game mode binds the level's `ADirectionalLight` once and drives pitch, yaw and intensity every tick.

## 2. What is proven
**Suite 24 → 25** — `Decorum.World.DayNight`: night below the horizon, noon high, morning lower than noon, night
dimmer than noon, morning east and evening west, sweep midpoint at 13:00.

**Runtime, three hours:**
```
[DecorumSun] bound to DirectionalLight_…
[DecorumSun] 06:00 live=0.0    expected=-0.0   match=1
[DecorumSun] 12:00 live=-68.2  expected=-68.2 match=1
[DecorumSun] 22:00 live=25.0   expected=25.0  match=1
[DecorumSun] SUN PASS
```
The actor genuinely moves and changes intensity. Along the way two real mistakes were caught: the night pitch used the
wrong sign (making night and noon identical in intensity), and the daylight window's midpoint is **13:00**, not noon.

## 3. What failed — the district looks the same
`Sun_0700_E238.png` and `Sun_1900_E238.png` are near-identical: same shadow directions, same brightness, only the HUD
clock differs. With a **154° yaw difference** between those times, that cannot be a small effect — the light being
rotated is **not the light that renders the scene**, or the lighting is **static/baked** and ignores runtime changes.

## 4. What that means
- The clock's *effect on the world* is **not achieved**. Day/night remains a HUD-level fact.
- The mapping logic is still worth keeping: it is correct, tested, and will drive the right light once the lighting
  setup is fixed.
- This is the difference between "the system runs" and "the player can see it", which is exactly the distinction this
  project keeps tripping over.

## 5. Next
Diagnose the lighting setup: check the directional light's **mobility** (Static lights cannot be rotated at runtime),
whether a **SkyLight/SkyAtmosphere** dominates the image, and whether the level's lighting is baked. Then either make
the sun Movable or drive the sky atmosphere instead — and re-shoot the same two hours, where the *only* acceptable
result is two visibly different images.

## 6. Honest limits
- Both screenshots are from a windowed run at a fixed camera; the camera is identical in both.
- The log proves the actor's transform changed; it does not prove anything about rendering.
- Night was tested in the suite but never photographed.

## Files
- `Source/DecorumCore/*/DecorumTimeSubsystem.*` — sun mappings
- `Source/Decorum/Private/DecorumGameMode.cpp` — binding + `-DecorumSunTest`, `-DecorumSunShot`
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — `Decorum.World.DayNight`
- `requirements/shots/Sun_0700_E238.png`, `requirements/shots/Sun_1900_E238.png`
