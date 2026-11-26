# E243 — Street lamps and shop lights split by enclosure; the night intent finally holds

**Status: VERIFIED for both halves. **75 interior fixtures and 9 street fixtures** are now separated without relying on
actor names, and the gate drives them in opposite directions.

## 1. The problem E242 left open
E242 bound `84 interior and 0 street fixture(s)`: grouping inferred lamps from actor names, but the level's lights are
auto-named (`PointLight_UAID_…`) and **names/labels do not cook**, so every fixture fell into the interiors group. Night
therefore dimmed the entire district, lamps included.

## 2. What was tried first, and why it failed
The obvious fix — tag lamps `StreetLight` in the editor and group by tag — **did not work**:
- With World Partition, the editor had only **83 actors and 1 light** loaded (the sun); `load_all_level_actors()` did not
  pull in the district's cells, so the tagging pass found `street=0 shop=0 untagged=0`.
- Even if it had, tags would have to be re-applied after any streaming/content change.

That route was abandoned and the tool removed.

## 3. What shipped instead: classify by enclosure, at runtime
For each non-directional fixture the game mode casts a **30 m line trace straight up** from the light:
- **no hit** → open sky above → **street lamp**
- **hit** → geometry overhead → **shop interior**

A level tag (`StreetLight` / `ShopLight`) is still honoured as an explicit override when present. The on/off rule moved
into a pure function, `UDecorumTimeSubsystem::FixtureOnAt(bStreet, bOpen)`, so the suite can pin it.

## 4. Evidence
```
[DecorumLights] bound 75 interior and 9 street fixture(s)
[DecorumLights] shops open:   75 interior lit, 0 street lit
[DecorumLights] shops closed:  0 interior lit, 9 street lit
SUITE 25/25 (0 failures)
```
- `Sun_1200_E243.png` — daylight: bright sky, interiors on, no street lamps.
- `Sun_2200_E243.png` — night: black sky, dark shops, **local lamp pools visible on the plaza wall and ground**.
- File sizes 1.35 MB (noon) vs 0.91 MB (night) corroborate the darker frame.

## 5. Honest limits
- **Only 9 street fixtures** exist in the loaded cell; the rest of the district's lamps are in cells that were not
  streamed for this shot. The mechanism is correct; the count is a property of the frame.
- Enclosure is a heuristic: a lamp under a deep awning or canopy would classify as interior and dim at night.
- Emissive housings/signs still do not dim, so bright bars remain in the night frame.
- The 4 % "off" floor is unchanged and still a guess.
- The night shot's camera framing still differs from noon's; the difference in framing is not controlled.
- The suite gates the **rule** (`FixtureOnAt`), not the trace classification; the bind counts are proven by the log only.

## 6. Next
- Stream the full district and re-measure how many street fixtures exist once every cell is loaded.
- Tie lamp intensity to a smooth dusk curve rather than a binary business-hours flip.
- Consider a cook-time commandlet that writes the enclosure classification into a data asset so runtime has no trace cost.
- Dim emissive housings with the gate so night reads cleanly.

## Files
- `Source/DecorumCore/{Public,Private}/DecorumTimeSubsystem.*` — `FixtureOnAt`
- `Source/Decorum/Private/DecorumGameMode.cpp` — enclosure probe, tag override, transition log
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — four suite assertions
- `requirements/shots/Sun_{1200,2200}_E243.png`
- `Config/DefaultEngine.ini` — Python remote execution enabled for editor automation (dev convenience, editor-only)
