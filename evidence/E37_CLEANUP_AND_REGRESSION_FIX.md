# E37 — Actor cleanup capability + regression fully resolved — **VERIFIED**

**Status: VERIFIED.** The D30 slice loop and all four premises entrances are green in the same round, and a real cleanup capability now exists.

## 1. The cleanup capability (this is the important part)
World Partition actors could not be removed before: package deletion left dangling descriptors, `get_actor_reference` returned None, and `destroy_actor` did not persist.

Working method, proven end to end:
1. **Enumerate** — `WorldPartitionBlueprintLibrary.get_actor_descs()` returns **every** actor in the map with `label`, `actor_package`, `name`, `guid` (1,182 at peak).
2. **Stream in** — `WorldPartitionBlueprintLibrary.load_actors([guid])` loads an unstreamed actor headlessly.
3. **Destroy** — `EditorActorSubsystem.destroy_actor` by **unique actor name** (label matching destroyed the wrong instance when duplicate labels existed — that bug cost two cycles).
4. **Persist** — export the target packages to JSON, then delete those `.uasset` files **while the editor is closed**. A fresh editor then reports the actors gone (descriptors 1,199 → **1,105**, target matches **0**).

Proven deletions this round: 47 bank actors · 47 station actors · 87 workshop attempts · 4 NPCs · 24 rebank · 105 reworkshop — all persisting across processes.

## 2. The regression and its real causes
| Cause | Evidence | Fix |
|---|---|---|
| Bank built across D30's rear-door corridor | blocker `Cube` at D30-local (−500, 1900), `passed=-94` | moved to pad (2500, −2000) |
| Station Shop apron across the same corridor | same corridor, apron y 1600–2200 | moved to pad (1500, −2000) |
| Old Stone Workshop attempts also on the corridor | 87 actors at pad (−1000, 2000) | deleted, rebuilt on flat pad (−1500, −3000) |
| **Smoke stood 38 cm from the desk** and won the interaction | `chosen=DecorumNpc … at 38 cm` | NPCs re-placed clear of the lines; harness now **aims** at crate/desk/vendor before interacting |
| Crate facing 0.29 (just under the furniture threshold) | `candidate=CountStation … facing=0.29` | aiming fix above |

## 3. Final verification (one round, both green)
```
Bank_Main_Door_R007      PREMISES ENTRANCE PASS
Cafe_Main_Door_R004      PREMISES ENTRANCE PASS
StationShop_Main_Door_R007 PREMISES ENTRANCE PASS
Stone_Workshop_Door_R007 PREMISES ENTRANCE PASS

RECEIVING BEAT PASS (interact=1 signed=1 countsMatch=1 doorPhasePassed=1)
NPC BEAT PASS ×4
PURCHASE BEAT PASS (ownsKeys=1 money=300)
```

## 4. Standing debt, now manageable
- 22 D30 fixtures remain and no longer obstruct — they can now be **removed or rearranged** at will with the cleanup method.
- Duplicate/buried actors from the early rounds are removable on demand.
- Still open: interiors unfurnished (except D30's 22 fixtures) · screenplay branches · dialogue line-progress persistence · duplicate door panels where a bay/door mismatch exists.

## Files
- Probes/cleanup: `Tools/probe_worldpartition.py`, `probe_wp_actors.py`, `probe_wp_load.py`, `probe_pkg_delete.py`, `test_wp_cleanup.py`, `cleanup_v2.py`, `cleanup_v3.py`, `export_cleanup_targets.py`, `export_npc_targets.py`, `export_workshop_targets.py`
- Placement: `Tools/build_premises_blockb.py` (pads 2500/−2000 and 1500/−2000), `Tools/build_stone_workshop.py` (pad −1500/−3000), `Tools/place_d30_npcs.py` (clear of interaction lines)
- `Source/Decorum/Private/DecorumGameMode.cpp` — `AimAt`, approach-aware siting scan, sweep retry
