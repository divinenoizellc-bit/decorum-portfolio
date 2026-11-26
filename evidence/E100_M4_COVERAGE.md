# E100 — M4 coverage census: 81 of 83 scenes reachable — VERIFIED (with one gate regression)

**Status: VERIFIED for coverage. Sweep has a known failure and is NOT green.**

## 1. The census tool
`Tools/coverage_report.py` cross-references the screenplay, `casting.json`, `venue_specs.json` and the
live level, and writes `requirements/M4_COVERAGE.md` — a per-scene table of chapter, title, set,
carrier, source (code or casting) and reachability.

## 2. Coverage before → after
| Metric | Before this round | After |
|---|---|---|
| Scenes with a carrier | 47 | **81** |
| Scenes reachable in the level | 39 | **81** |
| Distinct NPC ids in the level | 33 | **36** |
| Cast members in casting.json | 23 | **34** (67 scenes) |

Two scenes have no usable speaker at all (dialogue-free scenes in the screenplay).

## 3. The bug behind the gap
The generator excluded hand-authored **speakers** instead of hand-authored **scenes**, so every
other scene those characters appear in lost its carrier. Fixed both sides:
- Scenes are skipped by **id** (14 hand-authored scenes), not by speaker.
- `ScenesForNpc` now **merges** the hand-authored scene with casting-table extras for the same
  NPC, so one character carries both without code changes.
- Venue selection became a **majority vote** over the character's scenes (three characters span
  several locations); **unassigned cast: 3 → 0**.
- Two more kit venues were built (The Switchboard, D30 Casino) → **13 doors**.

## 4. Gate status — one failure recorded, not hidden
```
SUITE   14/14 · EXIT CODE 0
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
SWEEP   8 PASS then FAIL at VelvetCurrent → sweep aborted
```
**Velvet Current diagnosis:** the sweep pawn spawns onto `SM_Wayne_concrete atZ=-209.1` while the
venue floor is at −319.1 — the venue is built **110 cm below the terrain**, so its door is buried.
Two doors were also present again (rebuild duplication).

**Designed fix (not applied):** sample the ground per venue pad in `build_venues.py` with a line
trace, build the floor at the sampled height, record `floor_z` in `venue_specs.json`, and have
`place_casting.py` read it so cast stands on the same level. A first attempt at editing the builder
failed to apply and was reverted rather than rushed.

## 5. Remaining
- Sweep 8/12 with Velvet Current failing (above).
- 2 screenplay scenes have no speaker.
- Kit interiors still sparse; venues stand on bare ground.

## Files
- `Tools/coverage_report.py`, `requirements/M4_COVERAGE.md`
- `Tools/generate_casting.py` (scene-id skip, speaker→npc map, majority-vote venue)
- `Content/Story/casting.json` (34 members / 67 scenes), `venue_specs.json` (+2 venues)
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` (merge hand-authored + casting)
- `Source/Decorum/Private/DecorumGameMode.cpp` (13-door sweep)
