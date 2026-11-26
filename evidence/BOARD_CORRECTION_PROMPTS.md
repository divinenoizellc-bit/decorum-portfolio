# DECORUM — Board Correction Prompts (v1.0)

**What this is:** the precise regeneration prompts and change specs for the three corrections found in the board audit (`REFERENCE_BOARDS_REGISTER.md` §5). The other 20 boards are **approved as-is** — no regeneration needed.

**Consistency rules for every regenerated board:** 16:9, photoreal, same warm Arizona light language as the approved set, no real brands, no watermarks, and **no text except where a fictional name is explicitly specified** (image models garble lettering — if the text renders poorly, generate without it and let the world team author the sign).

---

## Correction 1 — D30 Ice boutique: add the signature purple

**Current board:** `Upscale Phoenix Boutique Showroom-1.png` — matches the retail spec (glazed frontage, racks, counter, polished concrete, warm lighting) but the merchandise reads black/white/olive. D30's locked palette is **dark purple + black with supporting neutrals**.

**Change in detail:** merchandise, mannequins and folded goods must carry **deep purple** as the dominant accent — garments in eggplant/dark plum on the racks, folded purple/black knitwear and denim on the tables, one mannequin in a purple blazer over black.

**Prompt (copy-paste):**
```
Photorealistic interior reference, upscale boutique clothing store in a fictional Phoenix-inspired city, 16:9. Full-height glazed storefront onto a sunlit street with palm trees and low-rise desert city buildings visible outside. Polished concrete floor, black steel garment racks and reclaimed-wood display tables. The merchandise palette is built on deep purple and black with supporting neutrals (charcoal, cream, olive): tailored shirts and knits in eggplant and dark plum hanging on the racks; folded dark-purple and black knitwear and denim stacked on the tables; mannequins dressed in a dark purple blazer over black trousers and a black tee with subtle purple stitching. Bronze pendant lights, a warm concrete feature wall with cove lighting, green plants, fitting rooms with heavy curtains, a wooden cashier counter with a monitor. Cinematic warm lighting, realistic materials. No text, no logos, no watermarks.
```
**Acceptance check:** purple is unmistakably the signature accent across racks, tables and at least one mannequin; the room still reads as the same store as the original board.

---

## Correction 2 — D01 Central Ardent light rail: replace the real venue name

**Current board:** `Sunlit Desert City Light Rail.png` — matches D01 strongly (brick warehouse + sunburst ghost sign, parking garage, glass towers, tram + tracks, station canopy, mural, desert planters, ridge at the street end), but the theatre marquee reads **"ALAMEDA"** — a real Phoenix venue name.

**Change in detail:** fictionalize the marquee. Use **"THE SUNBURST"** (ties to the sunburst ad already on the brick wall) — or "THE ARDENT" / "THE EMPRESS" if you prefer. No other real venue names anywhere in frame.

**Prompt (copy-paste):**
```
Photorealistic street-level environment reference, the downtown main street of a fictional Phoenix-inspired city with a light-rail line, 16:9. Left: a sun-bleached brick warehouse building with a faded painted sunburst ghost sign, a concrete parking garage, and a restored vintage theatre marquee whose sign reads "THE SUNBURST" — a fictional venue name only. Center: glass mid-rise towers, a modern light-rail tram running on embedded tracks, canopied stations with street trees. Right: a large painted mural of a woman's face surrounded by agave and cactus, desert planters with gravel and agave, pedestrians walking the sidewalks. Bright Arizona noon light, long shadows, heat haze. No real brands, no logos, no watermarks, no text other than the fictional theatre name.
```
**Acceptance check:** marquee shows the chosen fictional name; **"ALAMEDA" is gone**; composition otherwise matches the approved board.
**Practical note:** if the model garbles the lettering, regenerate without text and keep the original board's composition — the sign lettering is authored in-engine later.

---

## Correction 3 — Clock-tower townscape: district assignment

**Current board:** `Desert Sunset Townscape with Clock Tower.png` — fuses D09's western fringe (weathered wood storefronts, saddles, hitching posts, saguaro, dirt lots) with D08's clock-tower landmark. It's a strong board; it just belongs to one district.

**Change in detail:** **assign it to D09 Sunreach** (recommended — the growth-edge identity keeps the western-fringe character and gains a gateway landmark). No regeneration required if you accept that assignment; I'll update the district plans and register. If you prefer the clock tower to stay in **D08 Northreach**, generate the D08 variant below and keep the original as the D09 fringe board.

**Option A — D09 Sunreach version (only if you want the clock tower explicitly reading as a growth-edge gateway):**
```
Photorealistic townscape reference, the western growth-edge district of a fictional Phoenix-inspired city at sunset, 16:9. Left: rustic weathered-wood storefronts with covered porches, saddles and tack hanging on rails, barrels and hitching posts. Center: a wide dirt shoulder and gravel parking area with pickups and motorcycles. Right: a faux-Tuscan gateway plaza with a stone clock tower and arcaded pavilion marking the entrance to a master-planned community. Saguaro-studded desert, rocky mountains behind, dramatic sunset sky with warm clouds. No text, no logos, no watermarks.
```

**Option B — D08 Northreach gateway (if you want the clock tower in the retirement suburb):**
```
Photorealistic streetscape reference, the commercial gateway of a retirement-leaning suburb in a fictional Phoenix-inspired city, 16:9. Clean low-rise beige stucco retail pods with low-pitched metal roofs, tidy gravel yards behind painted block walls, monument signs, golf carts in the parking lot. A faux-Tuscan clock tower stands at the plaza entrance with an arcaded pavilion. Palm trees and saguaro in landscaped islands, mountains in the distance, bright clear morning light. No text, no logos, no watermarks.
```
**Acceptance check:** the board now belongs to exactly one district; if Option B is generated, the D09 board keeps its western-fringe identity without the clock tower.

---

## Boards approved as-is (no prompts needed)
**Characters (all 3 leads):** Smoke identity board, D30 Ice turntable, Jabari turnaround — approved.
**Interiors (5):** boutique (with Correction 1), c-store, café, taquería salsa bar, diner, carnicería — approved.
**Structures (4):** D02 campus boulevard, D07 western boulevard, D10 industrial canal, D01 light rail (with Correction 2) — approved.
**Catalogued for later audit (9):** d30 second lineup, two taquería variants, Phoenix skyline, desert bridge, business-district streetscape, town center, village promenade, market boulevard.

## After you send the corrected boards
1. I re-audit the three corrected boards against these acceptance checks.
2. I log the replaces in `REFERENCE_BOARDS_REGISTER.md` (old board → superseded).
3. Creator sign-off → **reference phase closes** → `M1_BUILD_PLAN.md` executes.
