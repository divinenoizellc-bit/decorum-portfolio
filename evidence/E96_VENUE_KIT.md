# E96 — Venue kit + spec-driven casting: 8 venues, 20 cast, chapter 038 reachable — VERIFIED

**Status: VERIFIED for the pipeline and placement. One visual defect recorded.**

## 1. The venue kit
`Content/World/venue_specs.json` + `Tools/build_venues.py` build any venue from a spec:
floor, ceiling, four walls with a front opening, two ceiling lights, counter and table, all
in the D30 frame. Five venues were built in one run:
```
Copper Veil      pad (0, 2800)      1100x800
Meridian House   pad (-4600, 1200)  1200x800
Velvet Current   pad (4600, 1200)   1100x800
Sunset Index     pad (0, -3800)     1000x760
Daymark          pad (7600, 0)      1200x820
```
Existing venues (D30, Soundwell, Ember Court, Street, Apartment) are declared in the same spec
with `"built": true`, so placement has one coordinate source for everything.

## 2. Spec-driven placement — the apartment bug fixed
The first placement pass used the D30 frame for every venue, which put the apartment cast at
`(-21969, 25445)` — nowhere near the flat. The spec now carries the apartment's own frame
(`-22202.6, 3744.2`, yaw −98.84), and the cast lands inside it:
```
npc_blick_text   Apartment   at (-22166, 3981)
npc_primro       Apartment   at (-22203, 3744)
npc_stone_text   Apartment   at (-22239, 3507)
```
Result: **20 of 23 cast members placed** across 8 venues; 3 skipped (venue "Unassigned").

## 3. Proof — a chapter-038 scene recorded
```
[DecorumNpc] npc_new_worker (casting table) using 3 line(s) from SCN_038_01 as NEW WORKER
[DecorumNarrative] scene done: SCN_038_01 (1 total)
[DecorumTalkTest] npc=npc_new_worker talk=1 scenes=1 recorded=1 story=1
[DecorumTalkTest] TALK PASS
```
Chapter 038 is one of the last chapters in the screenplay, and it is now recordable purely
through the data pipeline — no C++ change.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
CAST    CAST PASS (story=9)
```

## 5. Defects recorded
- **The group-shot rig fails inside small rooms**: `Meridian House shot failed (3 subject(s),
  radius 961 cm, every direction blocked)` — the rig's candidate ring is wider than the room,
  so every camera lands outside a wall. The shot fell back to a hand-set camera outside the
  building (`Meridian_House.png` shows the exterior). The rig needs a maximum distance tied to
  the room, not just the subject spread.
- Kit venues have **no doors** (front opening only) and no premises-sweep entry, so they are
  not yet part of the entrance gate.
- Kit rooms are visually identical apart from size — no per-venue identity yet.

## Files
- `Content/World/venue_specs.json`, `Tools/build_venues.py`, `Tools/place_casting.py`
- `Source/Decorum/Private/DecorumGameMode.cpp` — view 21
- Shot: `Meridian_House.png`
