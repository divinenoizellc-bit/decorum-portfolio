# DECORUM — Reference Set Index (read this first)

**Everything the build needs, in one folder.** This index explains what each document is, who it's for, and the order to use it. All documents live in `C:\Users\psand\Desktop\DECORUM\requirements\`.

## The authority chain
1. **`open_world_game_project_specification.md`** — THE original creator brief (verified: 34,779 bytes, SHA-256 `f43bea88…`, exact match). Where anything conflicts with this file, **this file wins**.
2. **`SPEC_TRACEABILITY_MATRIX.md`** — the fine-tooth comb: every §1–19 requirement traced to its treatment and build artifact; 27 confirmed / 23 open / 12 deliverables verified; nine full-text nuances.
3. **`UNREAL_BUILD_MASTER_DOC.md`** — the Unreal-facing master: world, venues, kits, WorldBLD/Fab sourcing, engine/module/save/perf spec, ChatGPT prompt templates, phase gates.
4. **`WORLD_BIBLE.md`** — the formal world bible (spec §4.1): geography, roads, districts, landmarks, architecture, climate, environmental storytelling, canon names.

## For the world team
- `DISTRICT_WORLD_PLANS.md` — all 11 districts: street typology, building stock, business roster, landmarks, light.
- `VENUE_DESIGN_SHEETS.md` — all 16 story venues build-ready: exterior, interior zones, materials, lighting, props, kit, access.
- `PHOENIX_VALLEY_VENUES.md` — the real-world research (472 lines, ~45 cited sources): 7 valley sides, 14 business types with interiors, 10 kits, era ladder, fictionalization rules.

## For the character team
- `CHARACTER_VISUAL_SPECS.md` — locked likenesses for Jabari Luxe, D30 Ice, Smoke (photo-first locks + creator board), copy-paste ChatGPT prompts, Unreal translation, acceptance gates.
- `VOICE_ROSTER.md` — every speaking role from the screenplay payload: 1,950 lines, 83 scenes, principal roles ranked, Smoke's full canon dossier, casting math.

## For the vehicle team
- `VEHICLE_CAST_SPEC.md` — the Dunley Merit + six fictional marques, Chaos rig requirements, sourcing, First Keys acceptance test.

## For ChatGPT (visual reference generation)
- `CHARACTER_VISUAL_SPECS.md` §1–4 — character identity boards + lineup prompts.
- `CHATGPT_DISTRICT_PROMPTS.md` — 11 district environment prompts.
- `UNREAL_BUILD_MASTER_DOC.md` §6 — venue/interior prompt template.

## For legal / rights
- `RIGHTS_INTAKE_REGISTER.md` — per-file rights records (spec §11 fields), likeness/performer flags, vendor terms, AI-material logging rules.

## For engineering
- `M1_BUILD_PLAN.md` — the exact execution plan for reopening Unreal: module scaffold, configs, save design, builds, acceptance evidence.
- `M0_VERIFICATION_REPORT.md` — what was verified at reset (hashes, toolchain, editor boot).
- `ORIGINAL_VISION_SPEC.md` — a condensed index of the spec's normative content (subordinate to the original).

## Data & assets
- `ReferenceMaps\Phoenix\` — USGS DEM tiles ×5, OSM Arizona extract (577 MB), 32 Esri reference imagery tiles (**reference only, never ship**).
- `Extended Files\` — the 33 creator source packs + the LiveLinkFace capture.
- `Game\Decorum\Content\` — retained world maps + venue geometry, story JSONs, and the fresh project skeleton.

## The visual board set — complete
✅ **24 approved boards in `ReferenceBoards\`** (2026-11-22): all three character leads match their locked specs; venue interiors and district streetscapes are on-pattern; **all three audit corrections closed** (D30 purple boutique, "THE SUNBURST" marquee, D08/D09 clock-tower gateways). Audit + correction log in `REFERENCE_BOARDS_REGISTER.md`; superseded originals preserved in `ReferenceBoards\_superseded\`. **Awaiting the creator's final sign-off — that closes the reference phase and `M1_BUILD_PLAN.md` executes (Unreal reopens).**
