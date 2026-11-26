# E136 — Procedural ambience beds, switching by venue zone — VERIFIED (generation + switching)

**Status: VERIFIED that the beds are synthesised and the zone switching works. Audibility itself was not heard — see the limit below.**

## 1. The gap
The game had three dialogue/UI cues and **nothing else** — walking through Ardent was silent.

## 2. What was built
- **`EDecorumAmbience`** (Street / Retail / Lounge) and `UDecorumAudioSubsystem::SetAmbience`, which synthesises a **12-second bed** on zone change and re-arms itself at 85 % of the buffer (procedural waves do not loop on their own — they underrun).
- **Three distinct timbres**, not three volumes:
  - **Street** — one-pole low-passed noise with a slow gust swell
  - **Retail** — 60/120 Hz mains hum plus air-conditioning noise
  - **Lounge** — a slow three-note drone (110/165/220 Hz) that breathes
- Every bed fades in and out over half a second so the restart does not click.
- **Zone data ships as content**: `Tools/gen_ambience_zones.py` extracts the 11 venues from `venue_specs.json` into `Content/Story/ambience_zones.json` (staged by the same Story rule as the screenplay, so it exists in the built game).
- The game mode loads the zones once and polls the player's position **once a second**, switching the bed only when the zone actually changes.

## 3. Verified in the packaged build
```
[DecorumAmbience] loaded 11 venue zone(s).
[DecorumAudio] ambience -> Lounge (12 s bed, 1 build(s))     (spawn inside D30 Casino bounds)
[DecorumAmbience] zone D30 Casino
[DecorumAmbience] moved into D30
[DecorumAudio] ambience -> Retail (12 s bed, 2 build(s))
[DecorumAmbience] zone D30
[DecorumAmbience] moved away from the venue
[DecorumAudio] ambience -> Street (12 s bed, 3 build(s))
```
Three zone transitions, three beds built, PCM submitted each time, process self-exits.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
AMBIENCE DATA    11 zones loaded in the packaged build
```

## 5. Honest limits
- **Nobody heard it.** The verification ran with `-nosound`; what is proven is that the PCM is generated and submitted and that zones switch. Whether the mix is pleasant, too loud, or phasey is unverified.
- The zone test picks "the first venue in the file" and a point 120 m away; it does not prove every venue's boundary is correct.
- The spawn point falls inside the D30 Casino bounds, so the first bed is Lounge — a reminder that these boxes overlap the world loosely.
- Ambience is mono and has no occlusion or distance falloff; it is a bed, not a soundscape.

## Files
- `Source/Decorum/Public/DecorumAudioSubsystem.h`, `Private/…cpp` — zone enum, `SetAmbience`, `SynthesizeAmbience`
- `Source/Decorum/Private/DecorumGameMode.cpp`, `Public/…h` — zone loading, 1 Hz poll, `-DecorumAmbienceTest`
- `Content/Story/ambience_zones.json`, `Tools/gen_ambience_zones.py`
