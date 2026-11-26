# E178 — Themed fixtures built, but they are not where the rooms are — PARTIAL

**Status: PARTIAL. A differentiation tool exists and has run; nothing in the captures shows it, and the
reason is now identified.**

## 1. What E177's finding looks like from inside
E177 photographed five venues from 700 cm out and saw the same atrium. This round captured two of them
**from inside** (`-LookBack=-260`):
- `ThemedIn_CopperVeil_E178.png`
- `ThemedIn_D30Casino_E178.png`

Both show **the same clothing store**: racks of jackets left and right, glass vitrines with product, a
long table with goods, a service counter with a monitor, a rear door with daylight, an orange armchair.

So E177's conclusion holds — but its *evidence* was of the **arcade outside** the shops, not their
interiors. The interiors are identical too, and that is now shown directly.

## 2. The tool
`Tools/differentiate_venue.py` implements two themes from engine primitives + the D30 kit materials:
- **bar** — back shelf, bottle rows, long counter with top, four stools, two pendants (11 pieces)
- **casino** — two felt tables with rails, chip stacks, four stools, two tall pendants (14 pieces)

Idempotent by label; proven: `Copper Veil/bar placed=0 skipped=11` on a second run.
Also fixed: a quoted venue name with a space does not survive `-ExecutePythonScript` on Windows, so
underscores are mapped to spaces (`venue=Copper_Veil`).

## 3. Why nothing shows
The fixtures exist. Their measured positions sit within ±350 cm of each venue's **spec pad**:
```
VenueTheme | Copper Veil | counter   (-18304, 102, -264)
VenueTheme | Copper Veil | stool 0   (-18378, 358, -281)
```
Copper Veil's look-at pad is `(-18217, 88)`. The camera stands on that pad. The bar is therefore **at
the pad centre**, yet the interior capture shows a clothing store with no bar visible.

The conclusion is that the **spec pad does not coincide with the kit interior's real placement**: the
kit rooms are built at their own transforms, and the venue spec is a design-space marker, not the
room's world origin. Fixtures placed from the spec land beside/behind the room, out of shot.

## 4. What this means for the work
Differentiation cannot be done from `venue_specs.json` alone. It needs the **real interior** as the
reference: the door actor's world transform, or the bounds of the interior furniture the kit actually
placed. That is the next step, and it is a measurement task, not an art task.

## 5. Honest limits
- **No venue is differentiated yet.** 25 fixtures exist and none of them are visible in a capture.
- The "same clothing store" conclusion rests on two venues captured from one interior angle each.
- The bar/casino fixtures may be inside walls, which would be worse than useless if left.
- Gates were not re-run after the fixtures were added; the fixtures carry BlockAll collision and sit
  near the venues, so the doorway sweep must be re-verified before this is called safe.

## Files
- `Tools/differentiate_venue.py`, `Tools/probe_theme_bounds.py`
- `requirements/shots/ThemedIn_CopperVeil_E178.png`, `ThemedIn_D30Casino_E178.png`,
  `Themed_CopperVeil_E178.png`, `Themed_D30Casino_E178.png`
