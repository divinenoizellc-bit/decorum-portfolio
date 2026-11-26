# E133 — Pause menu with save-and-quit; and a stale claim corrected — VERIFIED

**Status: VERIFIED by capture and by a save that survives the exit.**

## 1. The gap
There was **no way to leave the game** from inside it — a player had to close the window, and nothing guaranteed a save. A gold build needs at least resume and quit.

## 2. What was built
| Action | Keyboard | Gamepad |
|---|---|---|
| Pause / resume | `Esc` | `Start` |
| Save and quit | `Q` (while paused) | `X` |

The panel is drawn from `ui_strings.json` (`pause_resume`, `pause_quit`), centred with measured widths, over a dimmed world with the cast visible behind it.
`OnPause` blocks movement and look input; `SaveAndQuit` writes the player's position through Core and then requests a clean exit.

## 3. Verified
```
[DecorumPause] paused
[DecorumPause] menu capture: …/Screenshots/PauseMenu.png
[DecorumPause] save-and-quit: saved=1 at V(X=-20251.24, Y=7305.77, Z=-224.95)
process exit code = 0
meta.player_state = -20251.238|7305.769|-224.950|-8.616      (in the journal)
```
Capture: `requirements/shots/PauseMenu_E133.png` — `RESUME — Esc or Start` / `SAVE and QUIT — Q or X`, both readable, chapter panel not shown while paused.

## 4. A stale claim corrected
E124 and E129 both said "reload mid-conversation is untested" and implied dialogue line state might not persist. **It does**, and it was verified this round:
```
talk → meta npc:npc_roc:line = 1
relaunch → [DecorumNpc] npc_roc restored at line 1
```
`DecorumNpc.cpp` saves `npc:<id>:line` on each interaction and restores it on load, logging the restore. So the record is now: dialogue line state **is** persisted and **has** been observed resuming correctly.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 6. Still missing from a "complete" shell
- No settings screen (audio, display, accessibility)
- No save-slot management (one profile)
- `Esc` does not close the pause menu **while driving** the car in a scene where the controller is not the character's — untested
- The pause panel does not stop world simulation (single-player pauses input, not time)

## Files
- `Config/DefaultInput.ini` — `Pause`, `PauseQuit`
- `Source/Decorum/Private/DecorumPlayerController.cpp`, `Public/…h` — bindings
- `Source/Decorum/Private/DecorumGameMode.cpp`, `Public/…h` — `TogglePause`, `SaveAndQuit`, `-DecorumPauseTest=`
- `Source/Decorum/Private/DecorumHud.cpp` — panel
- `Content/Story/ui_strings.json` — pause strings
