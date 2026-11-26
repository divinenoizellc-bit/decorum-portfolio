# DECORUM — World Bible (v0.1)

**The formal world bible required by spec §4.1** — districts, roads, landmarks, architecture, climate, environmental storytelling, and the relationship between the fictional geography and the supplied references. **Where this document and the original spec differ, the spec governs.**

**Companion documents (this bible indexes them, it does not replace them):**
| Document | Role |
|---|---|
| `open_world_game_project_specification.md` | the creator's original brief — the authority |
| `DISTRICT_WORLD_PLANS.md` | the 11 districts in build-ready detail |
| `VENUE_DESIGN_SHEETS.md` | the 16 story venues, interiors specified |
| `PHOENIX_VALLEY_VENUES.md` | the real-world patterns being fictionalized (472 lines, cited) |
| `UNREAL_BUILD_MASTER_DOC.md` | engine/kit/procurement execution |
| `SPEC_TRACEABILITY_MATRIX.md` | how every spec requirement is covered |

---

## 1. Geography and scale

Ardent is a **fictional** desert metropolis inspired by Phoenix, Arizona — not a recreation. Planning hypothesis: **≈110 km²** (12,603 × 8,728 m envelope) in **11 districts**. Source layout: `Game\Decorum\Content\Story\ardent_district_layout.json`; terrain reference: USGS 3DEP tiles (`ReferenceMaps\Phoenix\DEM_*`) — real elevation informs grade, ridges and sightlines; the game terrain is fictional.

- **Coordinate contract:** one source pixel ≈ 17.45592 m; Unreal X = east, Y = south, Z = up (cm).
- **Horizon:** a mountain ridge line closes the west/south sightlines (South Mountain analogue) — the ending's mountain boundary is retained.
- **Water:** river/canal system with two crossings; reservoir visible from the elevated roads. Fictional names only.
- **City edge:** builds out to desert, not a hard invisible wall — Sunreach and Falcon Vale fade into fringe/desert.

## 2. Roads, movement, transit

- **Arterial grid:** Phoenix-pattern 6-lane arterials with superblocks; the **Central Spine** diagonal is the exception (light-rail median).
- **Walkable cores:** D01 (Central Ardent storefront wall) and D02 (Millhaven pedestrian main street) — the only true pedestrian streets.
- **Parking:** lots front the street (parking lagoon pattern) except the walkable cores; block-wall rears, DG edges, tree islands.
- **Transit:** bus network on arterials (stops = shade structures with timetables); **light rail along D01's spine** with 11 station names (canon); transit is a real travel option in the First Keys journey.
- **Bridges:** D11's river crossing is a designed pedestrian sightline moment.
- **Traffic cast:** Dunley/Vale/Orsten/Kade/Lorne/Halden bodies (`VEHICLE_CAST_SPEC.md`); era mix per district; pooled traffic vs full Chaos possession never double-owns a vehicle.

## 3. Districts (summary — detail in `DISTRICT_WORLD_PLANS.md`)

| D | District | Character in one line |
|---|---|---|
| D01 | Central Ardent | The slice: brick warehouses, murals, light rail, D30/Blue Current/Stone, Jabari's home |
| D02 | Millhaven | University + entertainment: brick storefronts, campus shade fins, 24h nightlife |
| D03 | Palisade | Resorts/estates: western boardwalk → desert-modern, dark-sky signs, gated drives |
| D04 | Redcrest | Older commercial: pole signs, payday/pawn/tire, Old West kitsch, transit interchange |
| D05 | Coppergrove | Master-planned: faux-heritage strips, monument signs, family retail |
| D06 | Southmark | Tech/freight: corporate glass, tilt-ups, Soundwell, The Switchboard |
| D07 | Westmere | Working-class car corridor: llanteras, curb lots, carnicerías, diner |
| D08 | Northreach | Retirement suburbs: low roofs, beige stucco, medical/dining, golf-cart parking |
| D09 | Sunreach | Growth edge: saloons, hitching posts, faux-Tuscan pods, big sky |
| D10 | Falcon Vale | Employment/freight: warehouses, rail, swap meet, farm edge |
| D11 | Westbank | Connective retail: power centers, the river bridge, dusk headlights |

## 4. Landmarks (identifiable anchors — one per district minimum)

- **D01:** the Central rail station canopy (must not repeat the legacy "oversized label in open terrain" fault); mural-lined garage blocks; D30 Ice's glazed shopfront.
- **D02:** the campus shade-fin arcade; the evening bus terminal.
- **D03:** the western boardwalk block; the resort gatehouse; Palisade ridge sightline.
- **D04:** the transit interchange; the pole-sign corridor.
- **D05:** the heritage water-tower replica.
- **D06:** the tilt-up loading-dock stack; the cell tower.
- **D07:** the big diagonal corridor with tire-stack walls and pennant lines.
- **D08:** the clock-tower entrance; the central park pond.
- **D09:** the hitching-post street; the giant sundial kitsch.
- **D10:** the swap-meet gate and shade rows; crossing gantries.
- **D11:** the river bridge (pedestrian view) and the monument-sign forest.

## 5. Architecture rules

- **Era ladder (per instance):** 1960s–70s slump block, bronze glass, pole signs, VCT, swamp coolers → 1980s–90s stucco + gabled c-store roofs, cabinet signs → 2000s–10s monument signs, vinyl plank, LED cans → 2020s LED everything, polished concrete, video walls. The **mix ratio is the district's personality**.
- **Materials law:** 3-coat stucco over CMU (cream/sand/beige/terracotta/sage/dusty-rose); flat built-up roofs + parapets; block walls; DG; palo verde/mesquite/agave; saguaro sparing (protected icon); metal ramadas, shade sails, misters.
- **Signage law:** district-specific (pole signs west/south, monument signs in master-planned areas, dark-sky in north, hand-painted/Spanish-first in south/east corridors). Fictional names only.
- **Sun-fade rule:** anything red fades toward pink; vinyl banners bleach; UV-damaged window decals stay.
- **Interiors:** every represented building gets a modeled interior and a legitimate access path (creator requirement). Interiors use kits A–J (`UNREAL_BUILD_MASTER_DOC.md` §3).

## 6. Climate and time

Extreme desert heat dominates. **Sun and heat are gameplay**: shade is survival, misters are mandatory on patios, patios open Nov–Apr, and 24-hour culture (heat pushes life to dawn and night). Monsoon dust/storms arrive seasonally. Time-of-day character per district is specified in `DISTRICT_WORLD_PLANS.md` (e.g. D01 noon shadow → dusk storefront glow; D09 dramatic dusk; D10 dawn swap-meet light).

## 7. Environmental storytelling (from the research — patterns, not copies)

Sun-faded paint and ghost signs; pennant strings on curb lots; hand-painted prices on windshields; murals (charro/agave/lowrider genres shared across carnicerías/llanteras/barbers); piñatas and papel picado over market aisles; tire stacks and oil-stained asphalt; ice machines and drink walls as landmarks; drive-thru liquor lanes; beer caves; dawn-to-11am swap meets; closed shutters on the money corridor; AC condensers humming; swamp-cooler roof boxes.

## 8. Relationship to the supplied references (fictionalization law)

- Real Phoenix appears in research only. **No real branding survives into the game** — names, palettes, layouts are shifted per `PHOENIX_VALLEY_VENUES.md` fictionalization rules.
- Supplied creator materials (screenplay, character packs, photographs, maps) are the canon source; where a real-world pattern and the supplied material conflict, **the supplied material wins**.
- All supplied materials remain subject to the rights intake register (`RIGHTS_INTAKE_REGISTER.md`).

## 9. Canon names (fixed)
Jabari Luxe · D30 Ice (venue sign **D30 Ice**) · Stone (person) / **Stone Auto** (screenplay location) / **Stone Motor Works** (world venue) / legacy Wayne only as migration alias · Blue Current Electronics · Meridian House · Ember Court · Copper Veil · Daymark · Sunset Index · Velvet Current · The Switchboard · Soundwell · Dunley Merit (car) · Ardent (city) · D30 casino. Fictional marques: Dunley, Vale, Orsten, Kade, Lorne, Halden.

## 10. Creator decisions that shape the world (open)
City census and density (DEC-006/007), console generations (DEC-016), camera perspective (DEC-003), rating/audience (DEC-005), languages (DEC-012), mod surface (DEC-017). **None block reference completion; all block later gates.**
