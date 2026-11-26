# E259 — Placement corrections as data (and the furniture "bug" that was not one)

**Status: DONE.** A World Partition actor's transform cannot be persisted through the Python save APIs on this build;
the correction now lives in a data file that the actor applies at BeginPlay. One floating character fixed.

## 1. What was tried, and what failed
| Attempt | Result |
|---|---|
| Move the actor, `save_current_level()` | returns `True`, move lost on restart |
| `a.modify(True)` then save | lost on restart |
| `save_dirty_packages(True, True)` | returns `False` (nothing marked dirty) |
| `EditorAssetLibrary.save_loaded_asset(actor)` | returns `False` (actors are not assets) |
| `save_packages([external_package], False)` | returns `False` |
| `save_current_level()` + `save_dirty_packages` | lost on restart |

Actor **creation** does persist through `EditorLoadingAndSavingUtils.save_current_level()` (E252), which is why the
driver placed earlier survived. A transform edit on an existing external actor does not.

## 2. What was built instead
`Content/Story/cast_placement.json` maps an npc id to an offset:
```json
{ "npc_clay": { "z": -141.78 } }
```
`ADecorumNpc::BeginPlay` reads it once and applies the offset with `SetActorLocation(..., TeleportPhysics)`, logging
`[DecorumNpc] npc_clay placement override V(Z=-141.78) -> V(X=-25447.23, Y=-7895.42, Z=-260.88)`. This is data, so it
survives restarts, cook and packaging without touching World Partition.

## 3. The furniture figure was not the cast
`npc_clay` was genuinely floating 155 cm above the shop floor (`z=-119` vs floor `-261`) and is now down. The two
figures standing on the display table and plinth are **the store's own display mannequins** — the level dressing uses
the same crowd meshes, so they look like cast members. Only one cast actor exists in that area, and the image is
unchanged after moving him. That is deliberate retail dressing, not a bug.

## 4. Honest limits
- The override is an offset applied at BeginPlay, so the level file still holds the original transform; anything that
  reads the transform before BeginPlay (or a WP editor tool) sees the old value.
- Only Z is corrected for clay; the file supports x/y/z but only one character currently needs it.
- This is a workaround for an editor-API limitation, not a fix of World Partition itself.

## 5. Next
- Per-character appearance data (`casting.json` appearance fields).
- Face presentation.
- Pad-stick proof, then Shipping build and gate sweep.
