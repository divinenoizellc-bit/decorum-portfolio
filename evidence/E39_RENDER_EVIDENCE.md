# E39 — First rendered frames (visual evidence) + exposure fix — **VERIFIED**

**Status: VERIFIED.** The game renders. D30 Ice's authored retail fitout is visible in-engine, and the exposure blow-out that hid it has been clamped.

## 1. The gap this closes
Every previous claim ran under `-NullRHI` — **not one frame had ever been rendered.** The slice's visuals were entirely unverified. This round adds a screenshot self-test and captures real frames.

## 2. Screenshot self-test (`-DecorumShot=N`)
- Arms a timer, positions the pawn at a viewpoint, aims the controller, issues `HighResShot 1280x720`, then exits.
- Views: **1** D30 storefront · **2** D30 retail interior · **3** bank exterior.
- Runs with a real RHI (`-RenderOffscreen`, D3D12 SM5), not `-NullRHI`.
- First run cost ~2–5 min of shader compilation (documented: `TBasePassPSF… compile time exceeded threshold 72.4s`); later runs are ~60–90 s.

## 3. What the frames show (evidence files in `requirements/shots/`)
**`D30_interior_final.png`** — the retail floor, all of it authored content:
- clothing rails with **hanging garments** along both side walls
- **glass display cases** with accessories on lit decks (foreground left and right)
- **tiered display tables** with folded garments (centre)
- **club chairs** (upholstered armchairs, rear right)
- ceiling light fixtures · tiled floor · plaster/masonry walls · rear doorway

**`D30_storefront_final.png`** — the same floor through the glass frontage.

**`Bank_exterior.png`** — district context: **"STONE MOTOR WORKS"** and **"D30 Ice"** signage, awnings, roof planting, door openings.

## 4. Defect found and fixed — exposure
The first frames were **near-white**: auto-exposure adapted to the bright sky and blew out every interior.
- First attempt (manual exposure, min=max=1.0 EV) did **not** clamp — proven by a re-shot that was still blown out.
- Working fix: an **unbound PostProcessVolume** (`DECORUM | exposure control`, priority 10) with **histogram auto-exposure clamped to 6.0–10.0 EV**.
- After the fix the interior reads correctly (walls, floor, garments, cases) and the exterior is still bright — the next lighting pass should lower the sky/sun balance rather than crush exposure further.

## 5. Honest visual assessment (what is NOT good yet)
- The procedural premises (bank, café, station, workshop, apartment) are **untextured box shells** — clearly visible as white volumes in `Bank_exterior.png`.
- The exterior sky/ground is still over-bright in direct view; no fog/atmosphere pass.
- No character rendering verified yet (the player pawn is a plain capsule; NPCs are box+cylinder stand-ins).
- No HUD pixels verified yet — the subtitle plate is canvas-drawn and has never been photographed.
- D30's frontage reads as open glass; the authored storefront signage isn't visible from street level in these frames.

## 6. Next visual work (ordered)
1. Photograph the **HUD** (subtitle plate during a dialogue beat) — proves E31 visually.
2. Photograph **NPCs and the player capsule** in D30.
3. Materials pass on the procedural premises (assign authored materials, not default grey).
4. Sky/atmosphere + sun balance.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `CaptureShot` / `FinishShot`, `-DecorumShot=N`
- `Tools/add_postprocess_exposure.py` — exposure volume
- `requirements/shots/` — `D30_interior_final.png`, `D30_storefront_final.png`, `Bank_exterior.png`, plus pre-fix frames for comparison
