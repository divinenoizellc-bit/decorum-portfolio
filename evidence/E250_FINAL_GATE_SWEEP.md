# E250 — Final gate sweep on the packaged build, and the blocked list

**Status: every runnable gate is green on the final tree.** The package was rebuilt after the last code change
(E249's harnesses), so this is the shipped binary, not the editor.

## 1. The sweep (all against `Packaged/Windows/Decorum/Binaries/Win64/Decorum.exe`)

| # | Gate | Result |
|---|---|---|
| 1 | All-cast content walk | **ALL CAST PASS** — `missing scenes=0`, `38 chapters complete=38`, `totalScenes=83` |
| 2 | NPC schedules, 03:00 | `hour=03 on=2 off=32` |
| 3 | NPC schedules, 14:00 | `hour=14 on=29 off=5` |
| 4 | Premises sweep | **13 PASS / 0 FAIL** |
| 5 | Title + choice screens | captured from inside the renderer (`Title_Final.png`, `Choice_Final.png`) |
| 6 | Save/restore after restart | `restored scenes=83 money=500 at (-23003.7, -8275.5, -113.7)` |
| 7 | Day/night lamps | `bound 75 interior and 9 street`, `shops closed: 0 interior lit, 9 street lit`, night shot `Sun_2200_Final.png` |
| 8 | Cast floor | `cast floor: 34 placed, 0 spawned, 34 table entries` |
| 9 | Automation suite | **26 / 26, 0 failures** |

Package: Development, **2,883 MB / 707 files**.

## 2. The blocked list, stated with reasons
These are **not** finished, and cannot be finished from this machine without something outside the codebase:

| Item | Why it is blocked |
|---|---|
| **Console certification** | No PS5/Xbox dev kits or platform SDKs on this machine; there is nothing to certify against. |
| **Rigged character art** | The cast are primitive blockout people (20–21 parts, face, hands, hair, palette). Real characters need rigged meshes — either claimed free Fab assets or a licensed set. That is a **content decision and a licence**, not code. |
| **Navigation bake** | The editor's `Build Paths` is a manual GUI step this headless harness cannot perform. The level therefore runs dynamic navigation (1.44 s build at load), which works — a baked navmesh would only improve start-up, and cannot be produced non-interactively here. |
| **Physical gamepad press** | Bindings are asserted by test only; no physical controller has pressed them on this machine. |
| **World Partition actor authoring** | Adding a *placed* actor to the level could not be persisted headlessly (E244); the shipped workaround is the runtime cast floor. Authoring new placed actors needs the editor's GUI save path. |

## 3. What "completion-ready" means here
The game boots, its title and continue/new-game flow render, it restores a durable 83-scene journal, every scene is
reachable and recordable, every premise door opens for a paying customer and blocks a closed one, the district follows a
clock (lamps, shops, sun, NPC presence), and every runnable gate is green on the shipped binary.

It is **not** a commercial title: the art is placeholder-grade, there is no console build, and the navmesh is dynamic.
Those three limits are the honest boundary of what this machine can produce.

## 4. Evidence files
- Logs: `Game/Decorum/Saved/Logs/Final_{CastWalk,Premises,Persistence,Sun2200}.log`, `Final_Schedule_{3,14}.log`, `Suite_final.log`
- Images: `requirements/shots/Title_Final.png`, `Choice_Final.png`, `Sun_2200_Final.png`, `Schedule_{0300,1400}_E248.png`

## 5. Next, if the project continues
- Walk-in/walk-out NPC transitions on the existing schedule windows.
- Day-of-week schedule variation for chapter 037's public event.
- A content pipeline for rigged cast meshes once assets are licensed.
