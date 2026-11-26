# E244 — Census sweep found two content holes: a scene without a set and a missing cast carrier

**Status: BOTH FIXED AND VERIFIED.** The census had been reporting `83 / 83 reachable`; regenerating it exposed one
scene with no set at all and one scene whose NPC no longer existed in the level.

## 1. What the sweep found
| Finding | Detail |
|---|---|
| **Empty set** | `SCN_023_02 / THREE ROOMS` (chapter 023) had **no `set` card** — the only scene in 83 missing one. It played with an inherited location instead of its written location. |
| **Missing carrier** | `SCN_003_03 / HE'S RIGHT THERE` needs `npc_driver`. The level held **34 NPC actors but zero** with `npc_id=npc_driver`, so the scene had no one to talk to. The old census said 83/83, so this had regressed since it was written. |

## 2. What was done
### Empty set
Added the missing card to `screenplay_rev004.json`:
`{"k":"set","t":"INT. EMBER COURT - SCHEDULED BUSINESS ROOM - AFTERNOON"}` — the same location as `SCN_023_01`, where
Tone is placed (`Ember Court | Tone`). Verified: **0 scenes missing a set**; the regenerated census shows the set on the
row and the scene still reachable.

### Missing driver
Authored placement was tried first and **did not survive** — the duplicated `DecorumNpc` existed in memory, filled the
census, and was gone after an editor restart; World Partition wrote no external-actor package (`save_current_level()` and
`save_dirty_packages()` both ran, no content file changed on disk). The tagging/placement route for World Partition
content is therefore not reliable in this headless setup.

The shipped fix is a **runtime guard** in `ADecorumGameMode::StartPlay()`: if no actor carries `npc_driver`, the game
spawns one inside D30 at the venue's floor height and tags it `DECORUM_NPC_npc_driver`. It runs before the walk/shot
harnesses, so their results describe the same cast a player meets.

The census learned about it honestly: `coverage_report.py` now carries a `RUNTIME_FALLBACKS` map and labels the row
`reachable (runtime fallback)` rather than pretending a placed actor exists.

## 3. Evidence
```
[DecorumCoverage] scenes=83 covered=83 reachable=83
| 003 | SCN_003_03 | HE'S RIGHT THERE | INT. D30 ICE'S SHOP - RETAIL FLOOR | npc_driver | code | reachable (runtime fallback) |
| 023 | SCN_023_02 | THREE ROOMS | INT. EMBER COURT - SCHEDULED BUSIN | npc_tone | code | reachable |

[DecorumCast] npc_driver absent from level; spawned fallback in D30
[DecorumAllCast] npc_driver  talk=1 scenes=1 recorded=1
[DecorumAllCast] missing scenes=0
[DecorumAllCast] chapters with scenes=38 complete=38 totalScenes=83
[DecorumAllCast] ALL CAST PASS
SUITE 25/25 (0 failures)
```

## 4. Honest limits
- The fallback spawns at a **hard-coded D30 point** `(-23700, 1200, -274)`; it is inside the venue but not a designed
  acting position.
- Only `npc_driver` is guarded. If any other carrier goes missing, the same silent hole can recur — this is a patch, not
  a cast-floor system.
- The authored level still has **no driver actor**; the runtime actor exists only while the game runs, so it does not
  appear in editor scene dressing.
- **Why the World Partition save failed is unexplained.** The editor reported success and wrote nothing, which is worth
  its own investigation (possible read-only external-actor container or a WP editor subsystem not initialised
  headlessly).
- The census's "reachable" now includes one annotated runtime fallback; it is not the same claim as a placed actor.

## 5. Next
- Make the cast floor general: spawn **every** casting-table NPC that is absent, at its venue anchor, driven by data.
- Fix the World Partition save path or author the driver in the editor with the level open in a streaming cell.
- Add a suite test asserting every casting entry resolves a scene and speaker (the census is editor-only).

## Files
- `Content/Story/screenplay_rev004.json` — set card for `SCN_023_02`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `StartPlay` cast guard + `DecorumNpc.h` include
- `Tools/coverage_report.py` — `RUNTIME_FALLBACKS` annotation
- `requirements/M4_COVERAGE.md` — regenerated census
