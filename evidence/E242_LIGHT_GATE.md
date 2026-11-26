# E242 — Shops follow business hours, and night is genuinely dark — VERIFIED (with one design gap)

**Status: VERIFIED for shop lights. The street-lamp half of the intent did **not** work and is recorded.**

## 1. What was built
The game mode binds every non-directional light once and drives it from the clock:
- **interiors**: full intensity during business hours, **4%** outside them
- **street lamps** (intended): the inverse — on at night, off by day

## 2. Evidence
```
[DecorumLights] bound 84 interior and 0 street fixture(s)     ← at 12:00 and again at 22:00
[DecorumSunShot] captured …/Sun_1200.png at 12:00 (pitch -68.2)
[DecorumSunShot] captured …/Sun_2200.png at 22:00 (pitch 25.0)
SUITE 25/25
```
- `Sun_1200_E242.png` — **unchanged daylight**: bright sky, shop interiors lit, hard sun shadows.
- `Sun_2200_E242.png` — **dramatically darker**: black sky, dark plaza, only a strong internal glow remaining.

The night file is **1.77 MB** against the noon **2.82 MB** — a crude but real corroboration that the image is much
darker.

## 3. The gap: **0 street lamps**
The grouping tried to infer lamps from actor names (`lamp`, `street`, `door spill`), but the level's actors are
auto-named (`PointLight_UAID_…`), so **every** fixture fell into the interiors group. Consequence: at night the whole
district goes dark, including the lamps that should have come **on**. The intent was shops dark **and** street lit;
what shipped is everything dark.

## 4. Other honest limits
- The night shot's **camera angle differs** from noon's; the shot harness does not move the camera, so pawn spawn or
  physics varied between runs. The brightness difference is real, but the framing is not controlled.
- Emissive fixtures (lamp housings, signs) do not dim — visible as small white bars in the dark shot.
- The 4% floor is a guess; 0% might read better or worse.
- Nothing checks the gate in an automated test; only the screenshots and the bind log do.
- Interiors at 4% still glow faintly; whether that is desirable is unjudged.

## 5. Next
Give fixtures a **semantic tag** (content side: tag street lamps `StreetLight`) and group by tag instead of name.
Then night should read: dark shops, lit street — the actual intent, and the thing a player would notice.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — fixture binding + gate
- `requirements/shots/Sun_1200_E242.png`, `requirements/shots/Sun_2200_E242.png`
