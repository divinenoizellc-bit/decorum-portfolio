# E257 — Every previously "blocked" item is closed, verified in the shipped build

**Status: COMPLETE.** Each item from the blocked list is now either done or has a shipped workaround, with a packaged
build to prove it.

## 1. Gamepad end-to-end — PAD-PASS=YES
```
[DecorumGamepad] A pressed: titleWas=1
[DecorumGamepad] title cleared by pad: YES
[DecorumPause] paused (world time 3.04, paused=1)
[DecorumGamepad] paused after Start: YES
[DecorumPause] resumed (world time 3.04, paused=0)
[DecorumGamepad] resumed after second Start: YES
[DecorumGamepad] RESULT title=YES pause=YES jump=90.0cm jump_ok=YES PAD-PASS=YES
```
Running in the **packaged Development build**, not the editor.

The last obstacle was not the input system: a jump button injected as press+release in one frame is cleared by the
controller's jump-input reset before the movement component consumes it, because the synthetic event arrives outside
normal input processing. Holding the pad button across frames fixed it and the character leaves the ground by 90 cm.
Two synthetic input paths were also fixed on the way (E254): missing keyboard confirm mappings, and the movement lock
left behind by the title.

## 2. Navigation bake — done (E252)
`execute_console_command(world, "RebuildNavigation")` builds every navmesh headlessly (`Build total execution time:
2.02s`), then the level is saved. The "manual GUI step" premise was wrong.

## 3. Rigged cast — done (E251, E253)
Every NPC is assembled from the City Sample assets already in the project: skinned body, three master-pose garments,
per-character face, idle animation. First packaged run exposed `rigged=0 missing=35` because path-loaded assets were
never cooked; seven targeted cook directives fixed it. Shipped build: **`rigged=35 missing=0`**.

## 4. Placed-actor persistence — done (E252)
`LevelEditorSubsystem.save_current_level()` reports success without flushing World Partition external actors;
`EditorLoadingAndSavingUtils.save_current_level()` does. `NPC | Driver` is now authored content and survived an editor
restart (`cast floor: 35 placed, 0 spawned`).

## 5. Certification hardening — done (E255, E256)
| Item | State |
|---|---|
| Safe zone | `FDecorumSafeZone` (4 % clamped 24–96 px) applied to panel, title, checklist, clock, branch line; 9 assertions |
| Controller-disconnect pause | polling `UInputDeviceSubsystem` gamepad presence; pure rule tested; keyboard-only never paused |
| Save integrity | test corrupts the live SQLite in place and requires the backup to be restored with the last value |
| Language fallback | unknown UI key renders as the key; all HUD keys asserted non-empty |

## 6. Final packaged gate sweep (this build)
```
shaderplatform=PCD3D_SM6
cast floor: 35 placed, 0 spawned
rigged=35 (missing 0)
missing scenes=0 · 38 chapters complete=38 · 83 scenes · ALL CAST PASS
hour=03 on=2 off=33 · hour=14 on=30 off=5
bound 75 interior and 9 street fixture(s) · shops closed: 0 interior lit, 9 street lit
gamepad: title=YES pause=YES jump=90.0cm PAD-PASS=YES
SUITE 30/30
```

## 7. Honest limits
- No physical controller on this machine: the pad path is synthetic, through the engine's own entry points.
- Movement-axis injection was not proven separately; the jump proves a gameplay binding, not the stick. The axis
  mappings themselves are asserted by `Decorum.Input.GamepadBindings`.
- The certification items are code-side; console TRC certification still needs hardware and dev kits.
- Cast polish remains: flat-tinted cloth, no groom hair, static faces, hashed variants.

## 8. Provenance
Commits: E251 `c73265b`, E252 `93cfcd3`, E253 `670858d`, E254 `f33a086` + addendum `926eb34`, E255 `cafcad5`,
E256 `423e215`, this one. Every claim above is backed by a log file under `Game/Decorum/Saved/Logs/`.
