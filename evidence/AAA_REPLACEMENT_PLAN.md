# AAA Replacement Plan — the five procedural shells → authored Fab buildings

**Status: PLAN, not executed.** No asset has been claimed, downloaded, imported or placed. Nothing in this
document claims a result. It is an ordered build plan for the owner, who must claim/download the packs
(the agent cannot sign in, claim, or pay), plus the exact geometry and gate contract every replacement
must satisfy.

**Scope.** Replace five engines-primitive shells in `L_Ardent_Metropolitan` with marketplace buildings and
raise the district from "authored dressing around pale boxes" to a coherent streetscape. Five shells only:

| # | Premises | Shell tag (delete target) | Door tag (**never delete**) | Door id (**gate contract**) |
|---|---|---|---|---|
| 1 | Meridian Bank | `DECORUM_PREMISES_BANK_R001` | `DECORUM_PREMISES_BANK_DOOR_R001` | `Bank_Main_Door_R007` |
| 2 | Corner Cafe | `DECORUM_PREMISES_CAFE_R001` | `DECORUM_PREMISES_CAFE_DOOR_R001` | `Cafe_Main_Door_R004` |
| 3 | Filling Station Shop | `DECORUM_PREMISES_STATIONSHOP_R001` | `DECORUM_PREMISES_STATIONSHOP_DOOR_R001` | `StationShop_Main_Door_R007` |
| 4 | Jabari's apartment | `DECORUM_APARTMENT_R001` | `DECORUM_APARTMENT_DOOR_R001` | `Apartment_Main_Door` |
| 5 | Stone workshop shell | `DECORUM_STONE_WORKSHOP_R001` | `DECORUM_STONE_WORKSHOP_DOOR_R001` | `Stone_Workshop_Door_R007` |

**Explicit non-goals.** Do not touch C++, do not rebuild D30 Ice / Blue Current / Stone venue, do not
re-place the 29 authored district meshes (`Tools/place_district_assets.py`), do not re-run
`build_premises_blockb.py` / `build_apartment.py` / `build_stone_workshop.py` after a replacement lands
(they re-create the boxes you just deleted). No editor run is part of this document; every step below is
for the owner to execute.

---

## 1. Ground truth: what is actually in the level

Read from `Game/Decorum/Tools/build_premises_blockb.py`, `build_apartment.py`, `build_stone_workshop.py`,
`build_street_dressing.py`, `spawn_premises_signs.py`, `build_lighting_rig.py`, and the C++ route table.

Frame: `FRAME_YAW = -98.8418186220872°` (cos `-0.153707`, sin `-0.988116`), D30 origin
`(-24145.9066, 1010.3866, -319.1078)`. Premises X/Y are rotated from that origin; their **Z is an
absolute measured ground value, not an offset** (`world_of()` returns `ground_z + local_z`). Getting this
wrong is the classic way these buildings end up 319 m underground.

### 1.1 Exact pads, footprints and doors

| Premises | Footprint W×D (cm) | Interior height | Pad centre (world) | Ground Z | Door world position | Opening |
|---|---|---|---|---|---|---|
| Meridian Bank | 1000 × 800 | 280 | `-26506.4, -1152.5` | −284.4 | `-26901.6, -1091.0` | 110 cm |
| Corner Cafe | 800 × 700 | 280 | `-22356.3, 2756.1` | −319.1 | `-22702.1, 2809.9` | 110 cm |
| Filling Station Shop | 700 × 600 | 280 | `-26352.7, -164.4` | −297.6 | `-26649.1, -118.3` | 110 cm |
| Apartment | 800 × 700 | 280 | `-22202.6, 3744.2` | −332.1 | `-22548.4, 3798.0` | 110 cm |
| Stone Workshop | 1600 × 900 | 600 | `-26879.7, 2953.7` | −356.0 | `-27324.4, 3022.9` | 240 cm |

All five pads are flat, scanned clear by `-DecorumSitingScan` and assumed to have clear approach. The
frontage plane is the pad's local `−Y` edge: `front_y (local) = pad_y − depth/2` — the same convention
`build_street_dressing.py` uses (`front_y = pad_y - depth * 0.5`). Each premises also has a **600 cm
apron** in front of the door, a 20 cm platform at pad Z (cube centre local z `-10`, thickness 0.2 m) that
solved the sloped approach. The apron is load-bearing gameplay, not decoration.

**Neighbour gaps are tight.** In the D30 frame the pads sit side by side, so "a bit wider" is not
available:

| Pair | Centres (local) | Half-widths | Gap between walls |
|---|---|---|---|
| Bank ↔ Filling Station Shop | `2500,-2000` ↔ `1500,-2000` | 500 / 350 | **150 cm** |
| Corner Cafe ↔ Apartment | `-2000,1500` ↔ `-3000,1500` | 400 / 400 | **200 cm** |

A replacement may not be wider than its pad by more than ~150 cm total without interpenetrating the
neighbour (and it may not grow forward past `front_y` at all — see I7). Any overhang must go *backwards*
or *upwards*.

### 1.2 What is inside each shell (delete/keep inventory)

* **Bank / Cafe / Station**: 23 actors each — 18 StaticMesh cubes (`floor`, `apron`, `ceiling`,
  `wall_back`, `wall_left`, `wall_right`, 4 piers, `window_left|right` × `_sill`/`_lintel`/`_glass`,
  `parapet`, `sign_plate`), + `TextRenderActor` sign + `ADecorumDoor` + 2 `RectLight` + `NavMeshBoundsVolume`.
* **Apartment**: 11 actors — 7 cubes (`floor`, `ceiling`, `wall_back`, `wall_left`, `wall_right`,
  `wall_front_left`, `wall_front_right`), + door + 2 rect lights + nav volume.
* **Stone Workshop**: 18 actors — 8 cubes (+ `apron`, 2 front walls split around a 240 cm bay),
  + bay door + 2 rect lights + nav volume **+ six authored meshes that must survive**:
  `SM_StoneLift_Frame`, `SM_StoneLift_Platform`, `SM_StoneLift_Ramps` (local `-300, 0`) and
  `SM_Stone_Reception_Joinery`, `SM_Stone_Rear_Workstations`, `SM_Stone_Tire_Rack` (local `+380, 0`),
  from `/Game/Decorum/World/Stone_Lift_R001/Meshes/` and `Stone_Fitout_R001/Meshes/`.

Those six authored meshes carry the **same tag** as the cubes (`DECORUM_STONE_WORKSHOP_R001`). A naive
"delete everything with the shell tag" wipes the lift and the fitout out of the playable workshop. Any
deletion pass must classify by static-mesh path and by actor class — this is the single highest-risk
operation in the whole job.

Counting every actor that carries a shell tag or a door tag: **98 actors — 69 cube pieces, 29 to
preserve** (5 doors, 6 authored workshop meshes, 5 nav volumes, 10 rect lights, 3 facade `TextRender`
signs). Of the 69 cubes, **60 are deletable with the recommended `keep_labels`** (floor + apron on the
four ground-floor venues, floor on the apartment); the 9 kept pieces are the level platform the door
approach depends on, so they stay until the replacement's own floor is proven walkable.

### 1.3 Style anchors already in the project (do not invent a new look)

`requirements/DISTRICT_WORLD_PLANS.md` D01 · Central Ardent is the slice district: Phoenix
Downtown/Midtown + Tempe Mill Ave analog, stock **40 % 1900s–30s brick warehouse (adapted), 30 %
1960s–70s concrete midrise, 20 % 2000s glass storefront, 10 % modern infill**; superblock grid,
one-window-per-face strip retail; lighting law "noon — harsh clear with long shadows". Reference board
`Sunburst Theater Light-Rail Boulevard.png` (audited MATCH) is the district look: brick warehouse,
sunburst ghost sign, art-deco theatre, garage block, glass towers, tram, station canopy, mural, desert
planters. Interiors already have audited boards: cafe → `Warm Industrial Café Interior-4.png` (exposed
brick, garage glazing, warm pendants), filling-station shop → `Modern Southwestern Convenience Store.png`
(stucco + desert mural, cooler wall), D30 → `Luxury Purple Men's Boutique Interior.png`.

The replacement must read as **the same street as D30 Ice and Stone Motor Works**, not as five unrelated
marketplace packs standing side by side.

### 1.4 Two stale facts to not trust

1. `build_premises_blockb.py`'s docstring lists pads `(-3000, 0) / (-3000, -1000) / (-3000, -2000)`; the
   `PREMISES` table below it is the truth (`2500,-2000` / `-2000,1500` / `1500,-2000`). Trust the table
   (it matches `build_lighting_rig.py` and the view-3 camera constants).
2. The apartment ground Z is `-332.1` in `build_apartment.py` and `APARTMENT_FLOOR = -332.1` in
   `place_remaining_mechanics.py` (where the E61 bed/save point sits at that floor + 30 cm), but
   `build_lighting_rig.py` lists the pad at `-319.1`. Two sources say −332.1, so trust that one — but read
   the live `Apartment | floor` bounds before deleting the old floor. Whichever is real, the replacement
   floor must land on it (±10 cm).

---

## 2. The invariants a replacement cannot break

These are not style notes. Each one, violated, produces a named red gate.

**I1 — Door slot.** `ADecorumDoor`'s root is the *hinge*; the cube panel and the `BlockAll` box blocker are
offset `+PanelWidth/2` along the actor's local `+Y`, which in world is the frame's local `−X`. The door is
spawned at `yaw = FRAME_YAW + 90`, so the blocked slot covers frame `x ∈ [−110, 0]` from the hinge, while
the builder's wall gap is centred (`x ∈ [−55, +55]`). Result: closed blocks the approach line, open passes.
**A wider opening breaks this**: with a 200 cm opening and a 110 cm panel, the pawn slips past a *closed*
door, `-DecorumPremisesWalk` reports `blockedClosed` ≥ 0 and the sweep fails. Opening must be **110 cm
(bank/cafe/station/apartment) and 240 cm (workshop bay)** unless the door actor is re-spawned with
`panel_width_cm` matching the new opening — tag and `door_id` preserved. Maximum doorway width without
re-spawning a door: **110 / 240 cm**.

**I2 — Align to the door, not the pad.** A marketplace building almost never has its entrance at its
geometry centre. The replacement must be placed so the model's entrance lands on the *existing door actor's
world position* (±2 cm lateral, ±10 cm vertical). `fab_replace_shells.py` does this with
`align_to_door` + `door_local_cm`.

**I3 — Clear approach corridor.** The sweep spawns the pawn at `door − inside×250 cm + Z 400`, drops it,
then drives it along the frame `+Y` axis through `x = door_x`. Keep this corridor free of geometry:
**110 cm wide × 250 cm deep × 400 cm tall**, from the apron to above the lintel. No canopy, porch column,
awning, planter, bench, step or parked car inside it. No lintel/header below **230 cm** clear height
(capsule is r 34 / half-height 92; the builder's own sill/lintel split is 90–230 cm).

**I4 — Interaction line of sight.** `ADecorumPlayerCharacter::GetInteractPrompt()` needs the door within
**350 cm**, facing ≥ 0.30, and a clear `ECC_Visibility` trace to the door's bounds. A recessed porch
tighter than the door, a glazed shopfront mesh over the opening, or mullions across the threshold will
block the trace and the walk reports `interact=0`.

**I5 — One roof within 700 cm.** The camera grade (`E53`) traces **700 cm straight up** to decide indoor
vs outdoor exposure bias (−0.4 indoor / −2.0 outdoor). A double-height replacement with a roof above
700 cm, or an open-top shell, flips the venue to *outdoor* grading and the interior goes flat/dark.
Ceiling/roof collision must exist ≤ 700 cm above the pawn inside each premises.

**I6 — The apron and floor stay walkable.** Keep the existing `apron` cube (and the `floor` cube until the
replacement's own floor is proven) — it is the level platform that makes the 250 cm approach work on this
sloped ground. Doorway threshold must be ±10 cm of pad Z; engine default `MaxStepHeight` is 45 cm but the
sweep drives for 2.5 s, so a tall step reads as a fail.

**I7 — Level plane, no outward growth.** The frontage plane is fixed. Street dressing is already placed
within 350 cm: pavement strip 350 deep at `front_y−175`, 5 bollards at `front_y−330`, 2 lamps at
`front_y−260`, bench at `front_y−150`, planter/bin at `front_y−210`, lamps 4.8 m poles. A facade that
pushes out, or steps/plinths that reach past `front_y`, intersects authored street furniture. Recesses are
free; protrusions are not. The side walls have only 150–200 cm of clearance (§1.1), so the replacement
must be no wider than its pad plus that gap.

**I8 — Nav volume.** `NavMeshBoundsVolume` per premises is sized `W+200 × D+200 × 500` (workshop
`W+300 × D+300 × H+200`; apartment `1100 × 1000 × 500`). Keep it; a shell that grows beyond it loses NPC
coverage silently.

**I9 — World Partition deletion is package deletion.** Every level actor lives in its own package under
`/Game/__ExternalActors__/Decorum/World/L_Ardent_Metropolitan/…` (`E55`, `_cleanup_targets.json`).
`destroy_actor` alone does not persist for all of them headlessly — the proven route (`cleanup_v3.py`) is
`WorldPartitionBlueprintLibrary.get_actor_descs()` → `load_actors([guid])` → `destroy_actor` → remove the
`.uasset`, then save the level. Do not hand-delete files under `__ExternalActors__/_ExternalObjects_`.

---

## 3. Asset criteria per building

Written as acceptance criteria an acquired pack must meet, so the owner can reject a pack *before*
importing. "Kit source" names the Fab category to search; no specific product is prescribed (prices,
availability and the claim action are the owner's).

### 3.1 Meridian Bank — `DECORUM_PREMISES_BANK_R001`
* **Role / era:** a branch bank in a 1900s–30s brick warehouse streetscape; the district's formal,
  money-facing facade. D01 stock class: brick warehouse adapted, or 1960s concrete midrise.
* **Massing:** 1000 × 800 cm footprint, frontage 10 m, existing wall height **280 cm** + parapet band to
  ~320 cm. Replacement may be taller (2 storeys reads correctly for a bank) but the *ground-floor*
  frontage must resolve into 1000 cm of street wall at the same plane, with a centred 110 cm entrance.
* **Must have:** a real entrance you can walk through (not a painted door), a 10 m street wall with
  windows above a 90 cm sill, a parapet or cornice band at the top (this is what makes the current box look
  wrong), and a recessed reveal ≤ 40 cm deep at the door.
* **Material identity:** brick or dressed stone + bronze/brass metalwork + navy accent (`M_D30_navy` is the
  bank's established accent) + dark glazing. Interior already referenced by `M_D30_floor`-class terrazzo.
* **Interior requirement:** enterable lobby with the teller counter (`place_bank_teller.py` /
  `fitout_premises.py` furniture must still fit) — clear floor 1000 × 800 minus walls.
* **Reject if:** entrance is not a cuttable opening; the facade is a single flat billboard plane; the kit's
  modular wall is thinner than 20 cm (the current cubes are 20 cm) and windows are decals; or the pack
  only ships a 2-storey building whose ground floor is smaller than 10 × 8 m.

### 3.2 Corner Cafe — `DECORUM_PREMISES_CAFE_R001`
* **Role / era:** corner retail café, 800 × 700, height 280. Audited interior board:
  `Warm Industrial Café Interior-4.png` — exposed brick, garage glazing, warm pendants.
* **Must have:** full-height glazing bays (the current shell already has two 170 cm-wide glass bays —
  keep that rhythm), a corner or chamfered return if the kit offers one (it sits at the street corner in
  the frontage line), fascia band for the `CORNER CAFE` sign, and an awning/blade sign above the door
  that clears 230 cm and stays outside the I3 corridor.
* **Material identity:** brick + blackened steel frames + timber (`M_D30_wood` accent) + warm interior.
* **Reject if:** glazing is texture-painted only, or the shell needs a footprint > 800 × 700 — the
  apartment pad is only 200 cm away on local X (§1.1), so a wider cafe walks into its neighbour.

### 3.3 Filling Station Shop — `DECORUM_PREMISES_STATIONSHOP_R001`
* **Role / era:** the convenience shop of the filling station; smallest shell (700 × 600, height 280).
  Audited board: `Modern Southwestern Convenience Store.png` — stucco, cooler wall, desert mural.
* **Must have:** a shopfront with a glazed band and a solid bulkhead, a fascia for
  `FILLING STATION SHOP`, a plinth/base course, and a door aligned to the 110 cm slot. This is the
  **pilot venue** (smallest, least dependency) — it should be the cheapest pack to validate.
* **Material identity:** painted stucco (NOT the near-white plaster that caused the washed-out frames),
  charcoal accent (`M_D30_charcoal`), steel shutters/detail, desert-coloured trim.
* **Reject if:** the pack is a *gas station canopy* rather than a shop building (common in the category),
  or it is a tall retail box that cannot be cut down to 700 × 600.

### 3.4 Jabari's apartment — `DECORUM_APARTMENT_R001`
* **Role / era:** the residence above/behind retail (world bible: "Jabari's apartment above/behind
  retail"). 800 × 700, height 280, two interior lights (living 3500 K, bedroom 3200 K).
* **Must have:** a residential street door with a small canopy, upper-floor windows, a facade that reads
  *lived-in* next to retail (this is the one building that should not look commercial), and an interior
  280 cm clear so the existing 2.5 m light rig height keeps working.
* **Material identity:** painted masonry/stucco with timber or metal window frames; muted.
* **Reject if:** it is a multi-unit apartment block far larger than 8 × 7 m, or it has no ground-floor
  interior (a facade-only asset cannot satisfy the enterable-address rule).

### 3.5 Stone workshop shell — `DECORUM_STONE_WORKSHOP_R001`
* **Role / era:** Stone Auto's working bay — 1600 × 900, **600 cm clear height**, 240 cm bay door, holding
  the authored lift + fitout.
* **Must have:** a **240 cm wide, ≥ 300 cm tall vehicle bay opening**, industrial roofline, gable or
  sawtooth roof, corrugated or brick pier bays, and an interior clear span of **1600 × 900 × 600** because
  `SM_StoneLift_Frame/Platform/Ramps` (local `−300, 0`) and the three fitout meshes (local `+380, 0`) are
  placed by hard-coded local offsets and must not be re-placed or re-measured. The lift is now a **live
  mechanic** (`E61`: raises/lowers 180 cm, state in the save store) — the bay must keep ≥180 cm of travel
  clear above the platform, and the `ADecorumLift` actor must survive untouched (it is tagged
  `DECORUM_MECHANICS_R001`, not the shell tag, so a tag-only sweep never sees it; a script that deletes by
  tag *and* mesh would, because the lift is built from `Cube.Cube`).
* **Material identity:** brick or corrugated metal + steel + concrete apron; signage face for
  `STONE MOTOR WORKS` (already present as authored meshes elsewhere — do not duplicate the sign).
* **Reject if:** the bay is < 240 cm, the roof is < 600 cm, the kit is a showroom (no service bay), or it
  can only be assembled by re-placing the authored lift/fitout.

### 3.6 One kit, not five packs

Prefer a **single modular architecture kit** that ships brick + stucco + concrete wall modules, window and
door modules, cornice/parapet pieces, awnings, and shopfront frames, and build all five shells from it.
Five unrelated packs is the reliable way to get five competing scales, five brick sizes and five trim
profiles on one street. If a second pack is unavoidable, restrict it to **props** (signs, lamps, AC units,
planters), never to the wall language.

---

## 4. Import & adopt: Fab Vault → project

Owner-only steps (agent cannot sign in / claim / pay). Do them once per pack, in this order.

1. **Claim.** In the editor, `Window → Fab`, sign in with the Epic account, claim each selected pack.
   Claimed packs appear in Fab → *My Library*. (Claiming is free for free packs; paid packs need purchase.)
2. **Get it into the project.** Two working routes:
   * *Fab plugin direct:* Fab → My Library → the pack → **Add to Project** → choose `Decorum` (UE 5.8) →
     pick a target folder.
   * *Launcher Vault:* Epic Games Launcher → Library → **Vault** → pack → **Add to project** → `Decorum`.
     Use this route when the Fab panel's add fails or the pack is a UE5.0–5.4 vintage.
   Quixel/Megascans assets come through **Quixel Bridge 5.8** (installed): Bridge → asset → *Export* →
   target project `Decorum` → destination `/Game/Decorum/World/Fab_Staging/...`.
3. **Stage, then adopt.** Never build against the pack's own folder. Land everything under
   `/Game/Decorum/World/Fab_Staging/<PackName>/`, then adopt per venue:

   | Adopt to | Holds |
   |---|---|
   | `/Game/Decorum/World/<Venue>_R002/Meshes/` | the shell meshes actually placed (bank, cafe, stationshop, apartment, stone_workshop) |
   | `/Game/Decorum/World/<Venue>_R002/Materials/` | material instances owned by the venue |
   | `/Game/Decorum/World/Central_Kit_R002/Meshes/` | the shared modular kit (walls, windows, cornices, awnings) |
   | `/Game/Decorum/World/Central_Kit_R002/Materials/` | 2–3 shared master materials + MIs |

   `<Venue>_R002` follows the existing `D30_R001 → D30_R002` revision precedent: R001 stays as the
   procedural pass record, R002 is the authored replacement. Keep `Fab_Staging` referenced until the
   venue passes its gates, then delete it (and re-save, so the reference goes).
4. **Naming** follows the project's `SM_` / `M_` / `MI_` convention (`SM_D30_masonry`, `M_D30_navy`).
   Rename on adopt: `SM_Bank_R002_Facade`, `SM_Bank_R002_Cornice`, `MI_Bank_R002_Brick`,
   `SM_Kit_R002_WindowBay_200`. Never leave a pack's `MI_..._Inst_12` in a level.
5. **Import settings** per mesh:
   * Build Nanite: **on** for architecture/stone/kit (see §8), off for glass panels, foliage, fabric.
   * Generate Lightmap UVs: on (even with Lumen, for any static bake fallback and for VSM correctness).
   * Combine Meshes: **off** (per-piece control for the door slot).
   * Transform Vertex to Absolute: off (kit pieces must snap).
   * Material Import Method: "Create New Materials" on the *first* import only; afterwards
     "Use Existing" so `SM_` pieces share masters.
6. **Textures:** the pack's 4096²/8192² hero textures are wrong for a 10 m shopfront. Down-res on adopt:
   2048² albedo/normal/ORM for hero facades, 1024² for secondary, 512² for trim; BC7 (sRGB) albedo,
   BC5 normal, BC7 linear ORM (or pack R=Metal, G=Rough, B=AO per project convention). Enable
   *Virtual Texture Streaming* only if the venue exceeds budget (§7).
7. **Register the rights.** Add one row per pack to `requirements/RIGHTS_INTAKE_REGISTER.md` §4
   (software/vendor) or a new "Fab purchases" subsection, with the fields that file already requires:
   file/format · description and intended use · owner/rights holder · license or proof · restrictions /
   attribution / expiry · **reference-only vs may ship** · hash. Mark `PENDING evidence` until the
   receipt/licence export exists — the register's standing rule 5 says never assume clearance, and
   console/mod inclusion depends on the pack's tier.
8. **Then, and only then,** write the mapping into `Tools/fab_replace_shells.py` (`MAPPING`) and run it
   dry.

---

## 5. Replacement procedure (gate-preserving order)

`Game/Decorum/Tools/fab_replace_shells.py` is the mechanism. It is **dry-run by default**: it prints the
plan and writes `requirements/_fab_replace_shells.json`, changes nothing.

It has been exercised end-to-end against a stubbed `unreal` module (dry run, apply, positional delete and
a re-run for idempotency: 33 assertions, all passing) but **it has never run in the editor** — no scene
was touched while writing this plan. Treat its first real run as unproven until the dry-run report matches
the expected counts in §1.2 (98 actors: 60 deletions with the default keep list, 29 preserved).

```
# dry run (safe, default) — prints + writes the report only
UnrealEditor-Cmd.exe Decorum.uproject -unattended -NullRHI -nosound -NoSplash -log -stdout \
  -ExecCmds="py C:/Users/psand/Desktop/DECORUM/Game/Decorum/Tools/fab_replace_shells.py;Quit"

# apply (spawns replacements + deletes the tagged procedural cubes it is allowed to delete)
  ... -ExecCmds="py .../fab_replace_shells.py -DecorumFabApply;Quit"
```

It refuses to delete: any `ADecorumDoor`, any light, any `NavMeshBoundsVolume`, any `TextRenderActor`, any
mechanics actor (`ADecorumLift`, `ADecorumBed` — both built from an engine cube), any actor whose static
mesh lives under `/Game/Decorum/World/Stone_Lift_R001/` or `Stone_Fitout_R001/`, and any piece named in
`keep_labels` (default: `floor`, `apron`). Spawn happens **before** delete; a failed spawn leaves the old
shell intact, and a shell whose door actor cannot be found is never deleted.

Work one venue at a time. After each, run the full gate block (§12) before the next.

1. **Pilot — Filling Station Shop** (700 × 600, no authored content inside). Import → adopt → map →
   dry run → read the report → apply with `keep_labels = ["floor", "apron"]` → gates → shots.
   If the sweep fails here, fix the method before spending it on the other four.
2. **Meridian Bank** (largest wall, most visible at view 3). Same loop. Interior furniture
   (`fitout_premises.py` counters, `place_bank_teller.py`) must still sit inside; if the new walls change
   the interior, re-run the fitout with new offsets rather than accepting furniture in the wall.
3. **Corner Cafe**. Watch the corner/return and the awning: awning must clear 230 cm and stay out of I3.
4. **Apartment**. Verify the real ground Z first (§1.4), keep the 2.5 m light heights and the roof ≤ 700 cm
   (I5). Re-run `-DecorumApartmentWalk` on its own as well as the premises sweep.
5. **Stone Workshop — last.** Highest risk: the authored lift and fitout live inside it and share its tag.
   Dry run must report `protected: 6 authored meshes` before you apply. Then confirm the lift/fitout are
   still there (`SM_StoneLift_Frame` present in the level), that `ADecorumLift` still toggles 180 cm
   (`-DecorumRemainingWalk` logs `lift toggled=1`), and that the 240 cm bay still passes the sweep.
6. **Signage pass.** `DECORUM_SIGNAGE_R001` plates (`spawn_premises_signs.py`) sit at `floor_z + 250` on
   the old frontage plane and will end up buried inside or floating in front of a new facade. Re-run that
   script with the constant changed to `new_parapet_z − 30` per venue, keeping the same tag so it stays
   idempotent. Do not create a second signage system.
7. **Cleanup.** Delete `Fab_Staging` once all five venues pass; keep `<Venue>_R001` material assets
   (`M_D30_*`) — they are the blockout/fallback materials and the district dressing still uses them.

**Rollback.** Before phase 1, commit and tag (`git tag aaa-pre-replacement`). The three builders can
re-create all five procedural shells exactly (`build_premises_blockb.py`, `build_apartment.py`,
`build_stone_workshop.py`) — that is the rollback route. Note the workshop builder removes and re-places
its own authored lift/fitout, which is why it is safe as a rollback but destructive as a routine re-run.

---

## 6. Modular kit usage

* **One wall language.** All five venues from the same wall/window/cornice modules. Kit pieces snap to a
  grid that divides the 100 cm cube grid the district already uses: the door gap is 110 cm everywhere, and
  the current window bays are 17 % of the facade width (170 cm on the bank, 136 cm on the cafe, 119 cm on
  the shop), so keep a 55/110/220 cm module family and stay on it — that is what keeps the entry slot
  exact across all five.
* **Pivot discipline.** Every kit piece pivot at its base centre, +X along the wall run, so the script's
  `offset` + `yaw_offset` in the mapping is the only assembly knowledge needed. Re-pivot on adopt if the
  pack ships centres (`unreal.EditorStaticMeshLibrary.set_pivot` / mesh editor).
* **Assemble to the door, then fill the width.** Place the entrance module on the preserved door actor's
  world position, then wrap wall modules out to the footprint edges, trimming the last module into the
  pad's exact width (1000 / 800 / 700 / 800 / 1600). Do not scale a wall module in X to fit: a scaled
  module breaks brick courses and trim profiles.
* **Storefront kit is separate from the shell.** Glazing bays, mullions, bulkheads, awnings, blade signs
  and fascia panels are a second sub-kit so they can be re-used on D30 Ice / Blue Current later without
  dragging the Fab building in.
* **Roof/parapet continuity.** The district currently reads wrong because each box stops at a flat top.
  A continuous cornice/parapet band at ~300–340 cm along the whole frontage is the single highest-value
  move for "coherent AAA look"; the band should step by venue (bank highest, shop lowest) but share the
  profile family.
* **Budget per venue:** ≤ 40 kit pieces per shell, ≤ 8 unique materials, ≤ 60 draw calls. Merge repeated
  trim into instanced components (`InstancedStaticMesh`) where the script's per-actor model gets costly.

---

## 7. Materials & texture budgets

| Item | Cap | Notes |
|---|---|---|
| Master materials (project-wide, new) | 3 | `M_Fab_Architecture`, `M_Fab_Metal_Glass`, `M_Fab_Decor` |
| Material instances per venue | ≤ 12 | brick, stone, metal, glass, timber, sign face, roof, ground-contact |
| Unique textures per venue | ≤ 24 | hero set 2048², secondary 1024², trim 512² |
| Texture memory per venue (streamed) | ≤ 96 MB | BC7 albedo / BC5 normal / BC7 ORM |
| Triangle count, hero shell | ≤ 300 k (Nanite) / ≤ 60 k (LOD path) | per building |
| Triangle count, all five venues | ≤ 900 k | |
| Added runtime memory, five venues | ≤ 400 MB | with streaming |
| Material instructions / shader switch | ≤ 200 / no switches on architectural masters | keep `TwoSided` off except foliage and signage |

The washed-out frames (`E52`, `E45`) were **not** an exposure bug: they were near-white albedo. Every
replacement material must be authored with a **mid-grey base and a real value range** — target albedo
0.18–0.45 linear for masonry/stucco, ≤ 0.10 for asphalt, ≤ 0.05 metal except polished brass. Do not
carry the `M_D30_masonry` / `M_D30_plaster` values onto a hero surface; if a kit's albedo is pale, create
an MI and drop the base colour, do not add another exposure fix (see §10).

---

## 8. Nanite, LOD and the renderer we actually have

Project renderer (`Config/DefaultEngine.ini`): `r.DynamicGlobalIlluminationMethod=1` (Lumen),
`r.ReflectionMethod=1` (Lumen reflections), `r.Shadow.Virtual.Enable=1` (VSM),
`r.GenerateMeshDistanceFields=True`, hardware class Desktop / Maximum. Nanite is not disabled, so it is
available and is the default path.

* **Nanite on:** shells, brick/stone/kit modules, cornices, trim, structural metal. This is what lets the
  kit keep real bevels and brick relief without an LOD chain.
* **Nanite off:** glass (translucency is not a Nanite path — model glazing as thin opaque-ish planes with
  a translucent inset, or masked), foliage/trees if any swap happens, fabric/awnings, text/sign decals,
  anything using world-position offset or two-sided foliage.
* **LODs:** with Nanite on, keep LOD0 + one authored fallback LOD (≤ 20 % tris) so a non-Nanite path
  (console/streaming fallback, and any cook that strips Nanite) does not collapse. Never ship LOD0-only
  double-digit-thousand-tri angle meshes.
* **Distance fields / VSM:** any mesh casting VSM shadows must have distance fields; that is why
  `GenerateMeshDistanceFields` is on. Do not exclude shells from DF generation — the interiors need the
  occlusion it gives.
* **Do not** flip `r.Nanite=0` or switch to LOD-only to "fix" a visual: the district's authored D30
  content is already mixed and the whole street is graded against Lumen.

---

## 9. Collision policy

The project has already been bitten by exactly one collision bug: **a mesh's box simple collider spans its
bounds and seals the doorway** (`set_complex_collision.py` fixed this for D30 with
`CTF_USE_COMPLEX_AS_SIMPLE`). A marketplace building will arrive with the same defect. Policy:

1. **Walkable shells** (all five): author explicit simple collision with the door opening cut out — a ring
   of convex boxes around the doorway (jambs + lintel + threshold), plus a floor. This is the correct fix.
2. **If authoring collision is not done in this pass**, set the shell mesh's
   `body_setup.collision_trace_flag = CTF_USE_COMPLEX_AS_SIMPLE` (proven in this project) and accept the
   trace cost — but only for shells under ~100 k tris. `fab_replace_shells.py` supports this per piece
   (`collision: "complex_as_simple"`); use it as the pilot setting and replace it with authored simple
   collision before the district grows.
3. **Component profile:** shells and kit `BlockAll`; decorative (glass, signage, awnings above 230 cm,
   trim) `NoCollision` or `BlockAll` only where it is part of the wall.
4. **Never** collide the door corridor (I3) or the interior furniture zone; the pawn, the NPCs and the
   receiving/counter beats all path through the same 110 cm slot.
5. Re-run the door width check after every import: `Decorum.Interaction.DoorWidth` asserts the default
   110 cm panel and that the blocker half-extent follows it. If a replacement needed a wider opening and a
   re-spawned door, that test still passes — it spawns its own door — so the *sweep* is the real proof.

---

## 10. Lighting & atmosphere pass (after the shells, never before)

Ordered, because `E52` burned three rounds on the wrong hypothesis.

1. **Do not retry:** Python-placed `PostProcessVolume` (proven no effect), sun-only dimming (marginal),
   uniform exposure bias (interior too dark). All three are recorded dead ends in `E52`/`E53`.
2. **Grade lives on the camera:** `ADecorumPlayerCharacter::FollowCamera` — `AutoExposureBias −2.0`
   outdoors / `−0.4` indoors, 2.0/s interpolation, saturation 1.04, contrast 1.06, bloom 0.25, engine
   default histogram range. Per-venue variation means a **venue-tag-driven bias**, not a new volume:
   read the owning venue from the nearest tagged shell and offset the indoor bias (bank slightly brighter,
   workshop slightly warmer/darker).
3. **Sky/atmosphere:** keep the retained sky atmosphere; rebalance skylight intensity against the new
   darker albedo (the previous 0.18 was chosen to fight near-white walls and will read too dark once the
   walls are correct — expect to raise it back toward 0.30–0.35 and lower the sun from 2,500 lux if the
   shadows go flat).
4. **Per-venue interior light rig:** the 10 existing rect lights are 900–2200 lm, 3200–4200 K, radius
   900–1500 cm. After replacement, re-aim/re-power them to the new ceiling height and reflect them off the
   new interior materials; do not add a second rig (`build_lighting_rig.py` is idempotent by tag
   `DECORUM_LIGHTING_R001` and will replace its own).
5. **Night/dusk look** is a later pass (D01 lighting law: noon harsh clear → dusk storefront glow → night
   neon/warm spill). Do not let it block the replacement.
6. **Verify on frames, not on settings:** views 3 (bank exterior), 11 (district exterior), 7 (bank
   interior), 8 (cafe interior), 9 (apartment interior) are the only accepted proof.

---

## 11. World Partition & streaming implications

* The level is World Partition with **external actors**: every actor is its own package
  (`/Game/__ExternalActors__/Decorum/World/L_Ardent_Metropolitan/XX/YY/HASH`). 60 cubes deleted
  (69 if you also drop the floor/apron keeps) + N shell actors spawned = that many packages removed,
  N added, each a save unit. Expect a slow save after a
  venue; that is normal, not a hang.
* **Actor explosion is the streaming risk.** A marketplace building dragged in as 80 loose meshes becomes
  80 packages streaming in cells independently — the venue pops piecemeal at the cell boundary. Budget
  **≤ 60 new actors for all five venues** and prefer: (a) one `StaticMeshActor` per logical facade/roof,
  (b) `InstancedStaticMeshComponent` for repeated trim, (c) a merged mesh per venue for static geometry
  that never needs to move. A bank as 1 actor beats a bank as 40.
* **Cell boundaries:** the five pads sit inside a few hundred metres of D30 and are all loaded in every
  gate run (the sweeps teleport the pawn across all four doors in one pass), so the venues must be in
  cells that are loaded together — do not move a venue across a cell boundary, and do not place the
  replacement with "Is Spatially Loaded = false" (it would then never appear in a headless gate run).
* **HLOD:** a Fab building is a Nanite hero, not an HLOD candidate. Keep HLOD off for shells; let
  distance/streaming handle it. Rebuilding HLOD after a venue swap is required only if the venue actor
  count crosses the HLOD merge threshold (default actor-per-cluster), and a stale HLOD will render the
  *old* box silhouette from far away — a real, easy-to-miss defect.
* **Headless parity:** the gate runs use `-NullRHI` / `-RenderOffscreen`. WP streaming in a headless run
  may not load every cell, which is why `cleanup_v3.py` loads actors by GUID before destroying. Keep the
  replacement actors in the persistent set of loaded cells (same cells as the old cubes: they were
  spawned by Python into the level at runtime and saved, so replacing them in the same pass keeps parity).

---

## 12. Verification gates (the contract)

Baseline gate block, exactly as recorded in `E55`/`E53`/`E30`:

```
SUITE    UnrealEditor-Cmd.exe Decorum.uproject -unattended -NullRHI -nosound -NoSplash -log -stdout \
           -ExecCmds="Automation RunTests Decorum;Quit" -TestExit="Automation Test Queue Empty"
         → "Found N automation tests" · every Result={Success} · "EXIT CODE: 0"
SLICE    -game -DecorumWalkthrough (NullRHI fine)
         → closed-door passed=-42.0 · Interact result=1 · RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP    -game -DecorumPremisesWalk
         → Bank_Main_Door_R007 · Cafe_Main_Door_R004 · StationShop_Main_Door_R007 ·
           Stone_Workshop_Door_R007 → "PREMISES ENTRANCE PASS" ×4 (a failure aborts the sweep)
APT      -game -DecorumApartmentWalk
         → APARTMENT ENTRANCE PASS (Apartment_Main_Door)
SHOTS    -game -DecorumShot=3|7|8|9|10|11 -RenderOffscreen (real RHI, D3D12 SM5)
         → Saved/Screenshots/... PNGs; viewport Screenshot path only (HighResShot is proven wrong)
```

Note on the name: there is **no `-DecorumShots` switch**. The shot self-test is `-DecorumShot=N` (one
view per process, `FinishShot` exits after 7 s) and `-DecorumShot` alone arms view 1. Calling it
`-DecorumShots` in a script will silently do nothing.

The 13 registered `Decorum.*` tests (E55 recorded 12/12 before `Decorum.Dialogue.Presenter` was added):
`Decorum.Core.SaveStore` · `Decorum.Economy.PurchaseItems` · `Decorum.Interaction.DoorAccess` ·
`Decorum.Interaction.DoorWidth` · `Decorum.Interaction.InteractVerb` · `Decorum.Narrative.SceneChain` ·
`Decorum.Npc.DialogueLines` · `Decorum.Player.SpawnAndRig` · `Decorum.Receiving.CountCorrection` ·
`Decorum.Receiving.ManifestSign` · `Decorum.Save.PlayerStateRoundTrip` · `Decorum.Story.Screenplay` ·
`Decorum.Dialogue.Presenter`.

**Which gate catches which failure** — use this table to diagnose, not to guess:

| Symptom | Gate that goes red | Cause |
|---|---|---|
| `passed=-42` becomes ≥ 0 while closed | SWEEP | opening wider than the door panel (I1) |
| `interact=0`, `sightClear=0` | SWEEP / SLICE / APT | geometry or a mesh sealing the slot or blocking LOS (I3, I4) |
| `door=<none>` / `FAIL: door=0` | SWEEP / APT | door actor deleted or re-tagged (I1) |
| pawn lands high, never enters | SWEEP | canopy/porch in the approach corridor, or floor Z mismatch (I3, I6) |
| interior suddenly flat/dark | SHOTS + eye | roof > 700 cm or missing roof → outdoor bias (I5) |
| NPCs stop moving in a venue | SUITE / walk logs | nav volume dropped or sized to the old footprint (I8) |
| stale box visible far away | SHOTS view 11 | HLOD not rebuilt after the swap |
| duplicate boxes | SHOTS | a builder re-run after replacement |

**Definition of done for this plan.** All five tags' procedural actors gone; the five door ids still
resolve to live `ADecorumDoor` actors; suite green; SLICE + SWEEP ×4 + APT green; view 3/7/8/9/11 frames
compared side by side with the pre-replacement baseline and visibly authored; `_fab_replace_shells.json`
records what was deleted and spawned; `RIGHTS_INTAKE_REGISTER.md` updated per pack.

---

## 13. Ordered work plan

| Phase | Work | Exit gate |
|---|---|---|
| **P0** | Freeze: commit + `git tag aaa-pre-replacement`; capture baseline shots 3/7/8/9/10/11; run SUITE/SLICE/SWEEP/APT green and write the numbers down | baseline recorded |
| **P1** | Owner claims + downloads; register rights rows in `RIGHTS_INTAKE_REGISTER.md` | packs in Vault, rows PENDING evidence |
| **P2** | Import to `Fab_Staging`, adopt to `<Venue>_R002` + `Central_Kit_R002`, down-res textures, build 3 masters, create MIs | `fab_replace_shells.py` dry run finds each venue's mesh folder |
| **P3** | Pilot: Filling Station Shop (dry → apply, `keep_labels=[floor, apron]`) | SWEEP ×1 sub-pass + SUITE + shot 3 |
| **P4** | Bank → Cafe → Apartment, one at a time | SWEEP ×4 + APT + SUITE + shots 3/7/8/9 |
| **P5** | Stone Workshop (dry run must report 6 protected authored meshes first) | SWEEP ×4 (240 cm bay) + SUITE + shot 11 |
| **P6** | Kit continuity + parapet/cornice band + awnings/blade signs across the whole frontage | shot 11 reads as one street |
| **P7** | Material/palette pass (kill near-white; per-venue MIs) + signage re-seat | shots 3/11 show value separation |
| **P8** | Lighting/atmosphere + per-venue grade; then the optional district dressing upgrade (kerbs, parked cars, authored street furniture replacing the last primitives) | SUITE + all walks + full shot set |
| **P9** | Cleanup: delete `Fab_Staging`, rebuild HLOD if the actor count moved, write `requirements/E62_AAA_REPLACEMENT.md` with the honest status line | evidence ledger row |

**Honest gaps this plan cannot close from inside the repo:** pack selection, prices, download rights, the
actual meshes, and final art direction judgement. Everything above is the mechanical contract; the look
still has to be chosen.

---

## Appendix A — mapping template for `Tools/fab_replace_shells.py`

Paste this into `MAPPING` after adoption. `door_local_cm` is the model's own door position in its local
space (the script shifts the piece so that point lands on the preserved door actor).

```python
MAPPING = {
    "DECORUM_PREMISES_STATIONSHOP_R001": {
        "venue": "StationShop",
        "meshes_root": "/Game/Decorum/World/StationShop_R002/Meshes",
        "materials_root": "/Game/Decorum/World/StationShop_R002/Materials",
        "align_to_door": True,
        "keep_labels": ["floor", "apron"],
        "pieces": [
            {"mesh": "SM_StationShop_R002_Shell", "offset": [0, 0, 0], "yaw_offset": 0.0,
             "door_local_cm": [0.0, -300.0, 0.0], "collision": "complex_as_simple",
             "materials": ["MI_StationShop_R002_Stucco"]},
        ],
    },
    # ... Bank, Cafe, Apartment, StoneWorkshop
}
```

## Appendix B — coordinate quick reference

`world = pad + R(−98.8418186220872°) · local`, `R` = cos/sin above; `door_local = (0, −depth/2, 0)`;
frontage normal = pad local `−Y`; `front_y_local = pad_y_local − depth/2`.

All five pads resolve to clean D30-frame local coordinates when the two self-framed builders are
inverted (`local = R(−θ)·(pad_world − D30_XY)`); this is the check that the world numbers in §1.1 are
consistent with the source files, not guessed:

| Premises | pad local (D30 frame) | depth/2 | apron (cm) | wall thickness (old) | sill / lintel (old) |
|---|---|---|---|---|---|
| Bank | `2500, -2000` | 400 | 600 | 20 | 90 / 230 |
| Cafe | `-2000, 1500` | 350 | 600 | 20 | 90 / 230 |
| StationShop | `1500, -2000` | 300 | 600 | 20 | 90 / 230 |
| Apartment | `-3000, 1500` | 350 | — | 20 | n/a (front wall split ±227.5, gap 110) |
| Stone Workshop | `-1500, -3000` | 450 | 600 | 20 | n/a (240 cm bay) |

The apartment (`local −3000, 1500`) and workshop (`local −1500, −3000`) docstrings are correct; the
Block B docstring pads are not (see §1.4).
