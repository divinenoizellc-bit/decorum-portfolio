# E246 — Data-driven cast floor, and the three packaged gates re-run green

**Status: VERIFIED.** The hard-coded driver patch from E244 became a general, data-driven floor; the packaged build
was rebuilt with it and the cast walk, premises sweep and save/restore gates were all re-run against the binary.

## 1. Cast floor (generalises E244)
`ADecorumGameMode::StartPlay()` now:
1. reads every id in the casting table (`FDecorumCastingTable::Ids()`, new `VenueFor()` accessor),
2. collects the NPCs actually present and groups their positions by venue,
3. spawns any **missing** NPC at its venue's centroid, tagged `DECORUM_NPC_<id>`, with the display name from data.

**Only venues that already contain at least one placed NPC are considered.** A venue with none is almost always an
unstreamed World Partition cell — spawning there would litter the world with duplicates of characters that merely are
not loaded. Venues with no anchor are logged and skipped.

### Proving the spawn path
The floor normally spawns nothing (all 34 are present), so it carries a harness hook:
`-DecorumCastFloorProbe=<npc_id>` pretends that id is missing.

```
[DecorumCast] npc_lauren missing from level; spawned fallback in Soundwell
[DecorumCast] cast floor: 34 placed, 1 spawned, 34 table entries
[DecorumAllCast] npc_lauren  talk=1 scenes=1 recorded=1
[DecorumAllCast] missing scenes=0 · 38 chapters complete=38 · totalScenes=83 · ALL CAST PASS
```

## 2. Packaged gates (Development build, rebuilt with the floor: 2,883 MB / 707 files)
| Gate | Result |
|---|---|
| Cast floor, normal run | `cast floor: 34 placed, 0 spawned, 34 table entries` |
| All-cast walk | **ALL CAST PASS** — `missing scenes=0`, `38 chapters complete=38`, `totalScenes=83` |
| Premises sweep | **13 PASS / 0 FAIL** (Ember Court, Copper Veil, Meridian House, Velvet Current, Sunset Index, Daymark, The Switchboard, D30 Casino, …) |
| Save/restore | fresh launch after the walk: `restored scenes=83 money=500 at (-23003.7, -8275.5, -113.7)` |
| Automation suite (editor) | **25 / 25, 0 failures** |

## 3. The landscape PSO ensure — diagnosed, deliberately not "fixed"
Cause: `ULandscapeComponent::CreateSceneProxy()` registers while component PSO precaching is enabled but the component
never called `PrecachePSOs()`, tripping `PSOPrecache.cpp:296`.

Test: launching the packaged build with `-ExecCmds="r.PSOPrecache.Components 0"` produced **0 ensure hits** and still
rendered/captured the frame. So the ensure is the component-precache path, exactly as the stack said.

Decision: **leave `r.PSOPrecache.Components` enabled.** Turning it off silences a handled ensure but removes precache
work whose purpose is avoiding hitches while World Partition cells stream. The ensure is engine-side, handled, and did
not stop any run — it is recorded as a known engine false positive rather than traded for streaming stutter.

## 4. Honest limits
- The floor **cannot place an NPC whose venue has no placed actor at all** — that venue is skipped and logged, so such a
  scene would still be unreachable. No venue is in that state today.
- The probe hook ships in the build; it only activates when the command line requests it, but it is a test affordance in
  a shipping binary.
- The floor re-runs every StartPlay and does not verify that the spawned NPC stands in clear space or faces the player.
- Venue anchors are the **centroid of existing NPCs**, not the designed acting mark, so a spawned NPC can stand a couple
  of metres from where a designer would put them.
- The PSO ensure remains in every packaged log; it is documented, not eliminated.

## 5. Next
- Title screen (audit item: the choice panel draws over the live world; there is no separate title).
- NPC schedules driven by the clock.
- Venue-anchored placement data so the floor can use designed marks instead of centroids.

## Files
- `Source/DecorumNarrative/{Public,Private}/DecorumCastingTable.*` — `VenueFor`
- `Source/Decorum/Private/DecorumGameMode.cpp` — cast floor + probe hook
- Logs: `Game/Decorum/Saved/Logs/{CastFloorProbe,PackagedCastWalk2,PackagedPremises,PackagedPersistence}.log`
