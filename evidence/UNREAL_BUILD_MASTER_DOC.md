# DECORUM — Unreal Build Master Document (v0.1)

**The single planning source of truth for building Ardent in Unreal Engine 5.8.** Everything is explained here for the engine team, the asset pipeline, and ChatGPT-assisted reference generation. Nothing gets built or generated until this document's references are complete and approved.

**Status:** v0.1 — assembled 2026-11-22.
| Input | Status |
|---|---|
| Original creator spec (full text) | ✅ **Received + verified** (34,779 bytes, SHA-256 f43bea88… EXACT MATCH). Full 873-line comb in `SPEC_TRACEABILITY_MATRIX.md` |
| World bible (spec §4.1 deliverable) | ✅ v0.1 — `WORLD_BIBLE.md` |
| Rights intake register (spec §11) | ✅ v0.1 — `RIGHTS_INTAKE_REGISTER.md` (per-file evidence pending creator) |
| Phoenix valley venue research | ✅ `requirements\PHOENIX_VALLEY_VENUES.md` (472 lines, cited) |
| Character visuals (Jabari, D30) | ✅ locked from Extended Files packs |
| Character visual (Smoke) | ✅ Direction locked by creator board (bald light-skinned athletic male) + one LiveLinkFace capture session preserved; prompt ready |
| The creator's "certain visual" for Jabari/D30/Smoke | ⛔ PENDING creator |
| Phoenix map data | ✅ DEM ×5 + OSM Arizona shp (577 MB) + 32 Esri reference tiles in `ReferenceMaps\Phoenix\`; imagery is reference-only |
| Venue design sheets | ✅ `requirements\VENUE_DESIGN_SHEETS.md` — all 16 story venues + slice inventory |
| Voice roster (for casting) | ✅ `requirements\VOICE_ROSTER.md` — 1,950 lines, principal roles + Smoke dossier |
| ChatGPT reference boards | ✅ **24 BOARD SET APPROVED** — audits pass, all corrections closed (D30 purple, THE SUNBURST marquee, D08/D09 gateways); superseded originals preserved. See `REFERENCE_BOARDS_REGISTER.md` |
| WorldBLD version | ✅ Newer build received: **1.4.15 (UE58)** at `Tooling\` — replaces the documented 1.4.8; bake-out policy unchanged |
| Unreal Engine | 🔒 CLOSED until all of the above is complete |

---

## 1. The world: Ardent

Ardent is the fictional Phoenix-inspired city. **Planning hypothesis: ~110 km², 11 districts** (12,603 × 8,728 m envelope). Coordinate contract: one source pixel ≈ 17.45592 m; Unreal X = east, Y = south, Z = up, in centimeters. Authoritative layout: `Game\Decorum\Content\Story\ardent_district_layout.json`; terrain: `ReferenceMaps\Phoenix\DEM_*.tif` (real Phoenix elevation, reference only — Ardent is fictional geometry informed by it).

### 1.1 District ↔ real-Valley mapping (what each fictional district borrows)

| Ardent district (D) | Story anchors | Real Valley inspiration | Era / signage / character to borrow |
|---|---|---|---|
| **D01 Central Ardent** | D30 Ice shop+casino, Blue Current, Meridian service, Stone, bank, Jabari's apartment, transit | Downtown/Midtown Phoenix + Tempe Mill Ave | 1900s–30s brick warehouses w/ ghost signs, Roosevelt-Row murals, light-rail corridor, parking garages; Mill-Ave blade signs; sun-bleached brick |
| **D02 Millhaven** | university, entertainment, late bus | Tempe (ASU) | Red-brick mid-century campus, 2–3 story Mill storefronts, student grid, alley garages, night bus |
| **D03 Palisade** | resort, estates, Sunset Index skyline, Velvet Current (edge) | Scottsdale + Paradise Valley | Old-Town western vernacular kitsch → $10M compounds; "Scottsdale beige"; strict monument signs, dark-sky lighting; resort gates |
| **D04 Redcrest** | older commercial, service providers, transit interchange | Mesa (Main St) + Apache Junction fringe | 1880s–1970s core, mid-century pole signs, Old-West kitsch, dirt lots, RV/payday/pawn density |
| **D05 Coppergrove** | residential, grocer, gas station, home interiors | Gilbert + Chandler | Faux-heritage "new-build nostalgia" (string lights, patios, misters), master-planned, monument signs only |
| **D06 Southmark** | Soundwell, The Switchboard, freight/service | Chandler Price Corridor + Deer Valley | Corporate glass + tilt-up industrial parks, 1970s–90s commercial strips, freight corridors |
| **D07 Westmere** | car retail/repair, worker housing, Stone (citywide pin) | West Valley (Glendale/Grand Ave) | THE mid-century AZ decay corridor: pole signs, curb car lots, tire shops, payday storefronts, swap-meet culture |
| **D08 Northreach** | subdivisions, schools, commuter retail | Peoria/Surprise/Sun City | 55+ retirement retail, golf-cart-era commercial, low-pitched roofs, medical/dining mix |
| **D09 Sunreach** | growth edge, trails, mountain boundary | North Valley fringe (Cave Creek/Carefree/Anthem) | Western kitsch wood storefronts, dirt lots, hitching posts, faux-Tuscan master-plans, saguaro setbacks |
| **D10 Falcon Vale** | employment yards, warehouses, parts suppliers | Avondale/Tolleson + Laveen farm edge | Rail/freight + Latino-market pattern, carnicerías, canals, farm-stand-to-suburb conversion |
| **D11 Westbank** | connective retail, river crossings | West Valley I-10/Loop 303 ring | Big-box power centers, block-walled pods, desert-contemporary stucco, bridges with pedestrian sightlines |

**Signature rule (from research):** every district mixes three eras — 1960s–70s slump block / 1980s–90s stucco+gabled c-store / 2020s LED — and the mix ratio IS the district's personality.

### 1.2 Terrain & climate
- Real Phoenix DEM (5 tiles) informs grades, mountain backdrops (South Mountain wall), river/canal lines, and sightlines. Bake fictional heightfields; no runtime data dependency.
- Climate: extreme sun, monsoon dust, heat. Visual language: sun-faded paint (red→pink), UV-damaged window decals, misters + shade sails mandatory on patios, swamp coolers on pre-2000 shells, 24-hour culture (heat shifts life to dawn and night).

---

## 2. Venue roster

### 2.1 Story venues (16 normalized locations — REV004 authoritative)
D30 Ice shop (retail + receiving) · D30 casino (observation-only public floors) · Blue Current Electronics · Stone Auto (sales lot) + Stone Motor Works (service/workshop, two-site) · Meridian House (service entrance only) · Ember Court (scheduled-use business rooms) · Copper Veil (pilot venue, controlled access) · Daymark (open-air heat/weather venue) · Sunset Index (rooftop, weather-authority) · Velvet Current (private backstage) · The Switchboard (departmental ops) · Soundwell (preproduction) · Jabari's apartment · Central transit (bus + light rail) · Bank branch · Used-car sales lot.
Every one gets: stable address ID, entrance graph, access rules (public/staff/time-gated), interior family, lighting states (day/night), nav, audio zone. **No represented building without a modeled interior and a legitimate access path.**

### 2.2 Street business families (fictional versions of the 14 researched types)
Condensed from `PHOENIX_VALLEY_VENUES.md`. Fictional names below are PROPOSALS — approve before they become canon.

| # | Type | Fictional names (proposed) | Kit | Signature props |
|---|---|---|---|---|
| 1 | '-berto's Mexican fast-casual | **Don Beto's**, Lalo's #24, El Fogón | A | salsa-bar island, backlit photo menu (1–30+), 24h drive-thru |
| 2 | 24h diner (no Waffle House in AZ) | **Howdy's** (yellow/black), Copper Skillet, Sunrise Diner | B | counter stools, cranberry booths, pie case, open pass |
| 3 | C-store / fuel mart (3 rival chains) | **Ring & Go** (red ring, beer cave) · **Falcon Stop** (no-alcohol kitchen, kiosks) · **Frontier Mart** (lodge, fringe) | C + G | cooler wall (3–20 doors), roller grills, fountain, ice machine |
| 4 | Carnicería / Mexican market | **Carnicería El Sol**, Mercado Los Arcos, Rancho Dorado | D | trompo, piñata ceiling, pan dulce case, mural exterior |
| 5 | BBQ / soul food / mesquite burger | **Smoke & Cactus**, Palo Verde Pit, The Mesquite Stand | A/B | smoker trailer, mesquite wood pile, paper-towel rolls |
| 6 | Pizza / Chinese / teriyaki / donuts | Nonna's Slice, Jade Dragon Express, Flame Bowl, **Dona's Donuts** (pink box) | A | the display case (slice/steam/roll/donut) swaps the genre |
| 7 | Coffee (kiosk vs café) | **Barista Barn** (double lane), Saguaro Sip, The Copper Cup | H / storefront | double drive-thru lanes, misters, garage-door patio |
| 8 | Barber / beauty / nails | Fade Factory, El Rey Cuts, Crown Beauty, Velvet Tips | F | mirror wall vs wig wall vs pedicure thrones |
| 9 | Smoke / payday / pawn / laundry | Desert Fog, Quick Advance, Gold & Goods, **Spin City Laundry** | F | plexi teller line, case walls, washer rows (night anchor) |
| 10 | Auto (llantera/tire/lube/curb lots/wash) | **Llantas El Sol**, RollRight, Valley Motors (pennant lot), Splash Loop + **Scrubby the Roadrunner** | E / I-mini | tire stacks, hand-painted prices, pennant strings, LED tunnel |
| 11 | Gas / truck stop | **Turbo Mart**, Falcon Stop, Frontier Post, **Road Runner Travel Center** | G | canopy + price sign, diesel lanes, showers |
| 12 | Liquor (incl. AZ drive-thru) | **Lane Liquor** (drive-up window), The Icebox, Cactus Spirits | F/H | the drive-up lane — the most gameable AZ quirk |
| 13 | Plaza restaurants / drive-thru-only | Saguaro Plaza, Palm Court, **Bun Run**, Frosty Fox | A/H | monument tenant board, misters, two-lane boxes |
| 14 | Churches / swap meets / title loans | **Valley Park 'n Swap** (dawn–11am summer), Iglesia Vida Nueva, Dollar Key Loans | I/J/F | shaded booth rows, folding chairs, giant "$" signs |

### 2.3 Fictionalization rules (mandatory)
1. **No real branding anywhere** — no Circle K/QT/Dutch Bros/Denny's marks, colors-combinations in their exact trade dress, or real signage. Research names exist only in the reference doc.
2. Fix one naming convention per chain (e.g., every "-berto's" = [First name]-berto's + store number).
3. Two competing chains per category where the story benefits (e.g., Ring & Go vs Falcon Stop) — one kit, two palettes.
4. The **era ladder** (1960s slump block → 2020s LED) is applied per-instance; the same kit at different eras = different businesses.

---

## 3. Kit families → WorldBLD / CityBLD implementation

**Ten layout-DNA kits (A–J)** from the research, each = one interior/exterior family with swappable layers:

| Kit | DNA | Variants | Swap layer |
|---|---|---|---|
| A | Counter-service storefront | 'berto, taqueria, slice, Chinese, bowl, donut | the case + menu board |
| B | Booth diner | 24h, senior, greasy spoon, end-cap | seating + lighting + decor genre |
| C | Cooler-wall mart | corner store, gas c-store, smoke hybrid | cooler count, roller grill, era |
| D | Market hall | carnicería, beauty supply, big-box liquor | back-wall function + ceiling decor |
| E | Service-bay auto | tire, llantera, lube, detail | paint/mural + equipment props |
| F | Small-box money/retail | payday, pawn, barber, nail, vape, storefront church | wall treatment + signage |
| G | Fuel-canopy | 3 brand rivals, truck stop | palette + roof + food line |
| H | Drive-thru kiosk/only | coffee kiosk, burger box, drive-thru liquor | skin + window function |
| I | Open-air venue | park-'n-swap, drive-in swap, covered market | booth props + merch + schedule |
| J | Assembly/worship | warehouse church, event hall | stage tech + seating |

**Four shared prop sub-kits (build once):** signage (channel letters, flex-face cabinets, monument, pole, vinyl banner, pennant string, tube man, neon-rare, digital price) · landscape (DG, block walls, palo verde, mesquite, ocotillo, agave, saguaro-sparing, ramada, shade sail, misters, ice machine, dumpster enclosure) · shell (3-coat stucco palette, slump block, tilt-up, brick, gabled vs flat roof, mansard, bronze vs low-E glass, swamp cooler vs condensers) · interior (drop tile + troffer, VCT/ceramic/vinyl/concrete, Formica, coolers, beer cave, heat-lamp pass, roller grill, fountain, coffee island, restroom).

**WorldBLD integration (authoring-side only):**
- **WorldBLD/CityBLD = Windows authoring accelerator.** Entitlement must be verified (the retained launcher is 1.4.8, free assets, zero entitled tools). Its runtime modules are Win64-only → **never ship them**. Bake all generated kits to native static geometry with own collision/LOD/material IDs, then cook without any WorldBLD module. (Blueprint gate M1/DEC-038.)
- Map the 10 kits to CityBLD module families: A/F/H = small-storefront modules; B/C/D/J = hall modules; E/G = bay/canopy modules; I = perimeter+shade modules. Era ladder = dressing layer swaps.
- PCG: seeded graphs dress curb furniture, signage, vegetation, utility details inside authored parcels; bake placements, keep artist overrides by stable GUID.
- Every door/parcel/venue gets a **stable ID**; interiors are Level Instances or partition cells with portal rules (preload, verify, evict) per the blueprint architecture.

**Fab asset procurement (shortlist — every purchase gated on license + trial):**
| Listing | Use | Rejection test |
|---|---|---|
| City Sample Vehicles | compare to retained 11 vehicle families | no steering/suspension/entry rig |
| City Sample Buildings | street walls/facade study | no interior portals |
| Modular Apartment Interior | Jabari's apartment kit | scale/adjacency/storage/collision fail |
| Gas Station Convenience Store Interior | Block B filling-station shop | cashier/shelving/staff-route/acoustics fail |

Retained native content (D30/Stone/Blue Current/Central + roads/bridges/water) stays the first-party core. CitySampleCrowd/Vehicles content re-acquirable from Epic under license as needed. **Bake everything; ship only cleared, cooked, ID-stable assets.**

---

## 4. Characters

Full spec: `requirements\CHARACTER_VISUAL_SPECS.md`. Summary of locks:
- **Jabari Luxe** — 182.88 cm, shaved head, close beard+mustache, broad athletic, dark-purple+black tailored wardrobe. Photo-first.
- **D30 Ice** — 44, bald, full salt-and-pepper beard, rectangular dark glasses, heavyset, tees→elevated owner style. Must read 44 — no de-aging.
- **Smoke** — D30 receiving clerk (REV004). ⛔ Visual pending creator direction.
Pipeline (locked): ChatGPT identity boards (prompts in CHARACTER_VISUAL_SPECS.md) → creator approval → photo/capture match → MetaHuman rig → side-by-side render vs locked photos → creator sign-off. Production follows `Extended Files\Character builds.txt` (Character Integration Packet, FBX 2020.2, skeleton families, LOD/groom/cloth tiers, acceptance tests §18).

---

## 5. Engine & technical specification

- **Engine:** UE 5.8.3, CL 58210709 (compat 55116800). Toolchain: VS 2026 18.x, MSVC 14.50.35717, SDK 10.0.26100.0. (All verified installed.)
- **Modules (blueprint doc 02):** DecorumCore (stable IDs, clock, single-writer transaction service) ← DecorumWorldSim (parcels, schedules, Mass/ZoneGraph/StateTree) ← DecorumEconomy (integer-cents ledger, credit, market) ← DecorumNarrative (authored scene graph) ← DecorumVehicles (Chaos possession, title/loan linkage) ← DecorumUI (read-only projections); DecorumEditorTools (editor-only). Cross-domain writes = one Core command transaction; modules publish typed events post-commit.
- **Persistence:** single writer, stable command IDs, ledger+ownership+branch committed together, two validated save generations, QA/test profiles isolated from player saves (legacy auto-run must never touch ordinary slots). SQLite-backed design journal.
- **Simulation tiers:** 0 = macro city clock/economy (due events, payroll, market); 1 = off-screen citizens/cars (10k records, priority queue, no actors); 2 = active vicinity (MassEntity outer, full actors near; hydrate once per identity; one owner per citizen/vehicle/seat).
- **Dialogue:** 100% authored offline core. Optional single foreground generated conversation with 2-second authored fallback; models never set money/missions/canon.
- **Performance targets:** 1080p/30 floor (RTX 3060 12GB), 1440p/60 recommended (RTX 4070 12GB); p95 game/render/GPU ≤ 33.3/16.7 ms, p99 ≤ 40/20 ms, zero traversal frames > 100 ms, VRAM ≤ 90% budget. Lumen GI+reflections+VSM on by default; TSR for upscale; DLSS/FSR/XeSS optional, one at a time.
- **M2 slice (the first buildable proof):** four blocks (400×300 m, 0.12 km²), 8 premises (D30 retail+receiving, Blue Current, Stone workshop + sales lot, café, filling-station shop, Jabari's apartment, bank), all six scenes of chunk 003 incl. both receiving outcomes + legitimate First Keys purchase, free-roam retail/investing, save/quit/reload offline, 24 pedestrians/8 vehicles/64 citizens.

---

## 6. ChatGPT generation protocol

**Global rules:** no real brands/logos/signage · photo-first identity (never invent faces for locked characters) · studio-neutral light, 85mm look, front/3Q/profile views · one consistent world (same light temp, same stucco palette, same era where specified) · every image is a proposal until approved · outputs: 1:1 identity boards, 16:9 environment sheets, high-res, no text/watermarks.

**Ready-to-run prompts:** character boards + lineup → `CHARACTER_VISUAL_SPECS.md` §1–4 (copy-paste).
**District streetscape prompt template** (fill the bracketed values from §1.1):
> Photorealistic Unreal Engine 5 environment reference, [DISTRICT] of a fictional Phoenix-inspired city. [ERA MIX + SIGNAGE STYLE + BUSINESS MIX from the mapping table]. Desert landscape: decomposed granite, CMU block walls, palo verde and mesquite trees, agave, metal ramadas, shade sails, misters, sun-faded stucco in [palette]. Parking lots with shoebox pole lights and oil stains. Bright Arizona noon light, long shadows, heat haze. 16:9, no text, no real logos, no watermarks.
**Venue/interior prompt template** (fill from §2.2 + PHOENIX_VALLEY_VENUES.md type sections):
> Photorealistic interior reference for a fictional [BUSINESS TYPE] in a Phoenix-inspired city: [INTERIOR ZONES from research — counter/salsa bar/cooler wall etc.], materials [floor/walls/ceiling from research], lighting [fluorescent troffer / warm pendants / LED strips], [SIGNATURE PROPS]. Era: [1980s / 2000s / 2020s ladder rung]. 16:9, photoreal, no text, no real logos, no watermarks.
The creator runs these in ChatGPT; boards come back here for approval before anything touches Unreal.

---

## 7. Phase gates (execution resumes only after references complete)

M0 ✅ (preserve/verify/reset) → **REFERENCE PHASE (current — spec comb, valley research, character visuals, ChatGPT boards, map data, this document)** → M1 (clean reproducible build, one world, safe saves, version control) → M2 (four-block slice above) → M3 (systems alpha + repeatable production) → M4 (content complete: 38 chunks/83 scenes, city interiors) → M5 (gold/certification) → M6 (commercial Windows+PS+Xbox release).

---

## 8. File map

| Path | Contents |
|---|---|
| `requirements\UNREAL_BUILD_MASTER_DOC.md` | this document |
| `requirements\CHARACTER_VISUAL_SPECS.md` | character locks + ChatGPT prompts |
| `requirements\PHOENIX_VALLEY_VENUES.md` | 472-line cited venue research |
| `requirements\ORIGINAL_VISION_SPEC.md` | spec reconstruction (replace with original when resent) |
| `requirements\M0_VERIFICATION_REPORT.md` | M0 evidence |
| `requirements\REFERENCE_BOARDS_REGISTER.md` | audit of the 23 received boards (characters/interiors/streetscapes) |
| `ReferenceBoards\` | the 23 creator-supplied reference boards (characters, interiors, structures) |
| `Tooling\WorldBLD_1.4.15_UE58.zip` | vendor tool (newer than documented 1.4.8; authoring-only, bake out) |
| `requirements\README_REFERENCE_SET.md` | index of the full reference set — read first |
| `requirements\M1_BUILD_PLAN.md` | the exact M1 execution plan (module scaffold, saves, builds, evidence) |
| `requirements\open_world_game_project_specification.md` | THE ORIGINAL SPEC — verified 34,779 bytes, SHA-256 match |
| `requirements\SPEC_TRACEABILITY_MATRIX.md` | full spec comb: §1–19 trace, 27/23/12 counts verified, 9 nuances |
| `requirements\WORLD_BIBLE.md` | formal world bible: districts, roads, landmarks, architecture, climate |
| `requirements\RIGHTS_INTAKE_REGISTER.md` | per-file rights records (spec §11 fields) |
| `requirements\DISTRICT_WORLD_PLANS.md` | 11 districts: streets, stock, businesses, landmarks, light |
| `requirements\VENUE_DESIGN_SHEETS.md` | build-ready specs for all 16 story venues |
| `requirements\VEHICLE_CAST_SPEC.md` | Dunley Merit + fictional marque roster |
| `requirements\VOICE_ROSTER.md` | cast roster + line counts + Smoke dossier |
| `requirements\CHATGPT_DISTRICT_PROMPTS.md` | 11 copy-paste district reference prompts |
| `ReferenceMaps\Phoenix\` | DEM ×5 + OSM Arizona shp + Esri reference tiles (32) |
| `Extended Files\` | character packs, handoffs, visual boards |
| `Game\Decorum\Content\Story\` | screenplay_rev004.json + world data JSONs |
| `Game\Decorum\Content\Decorum\World\` | retained maps + venue geometry (D30/Stone/Blue Current/Central) |
| `Game\Decorum\Content\Decorum\Infrastructure\` | roads/bridges/water |

*End v0.1 — grows as the pending inputs land.*
