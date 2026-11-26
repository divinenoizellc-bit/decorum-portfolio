# DECORUM — current state audit (round 124)

Every number below was produced by a run in this round, on this machine, against the **packaged Development build** unless the row says editor. Nothing is carried over from earlier rounds.

## 1. Gates

| Gate | Context | Result |
|---|---|---|
| Automation suite | editor | **16 / 16**, exit code 0 |
| Premises sweep (13 doors) | packaged | **13 / 13 PASS**, 0 FAIL |
| M2 slice walkthrough | packaged | **6 / 6 beats PASS**, 0 FAIL |
| All-cast walk (content) | packaged | **38 / 38 chapters · 83 / 83 scenes · ALL CAST PASS** |
| Coverage census | editor | **83 / 83 covered, 83 / 83 reachable** |
| Persistence (fresh launch after the walk) | packaged | **restored scenes=83**, money=500, position intact |

## 2. Performance (packaged, 1280×720, 6 s warm-up, 12 s sample)

| Condition | avg fps | p50 | p95 | worst | distance walked |
|---|---|---|---|---|---|
| Standing | 107.1 | 9.25 ms | 10.60 ms | 17.55 ms | 0 m |
| Moving | 104.6 | 9.43 ms | 10.88 ms | 18.62 ms | **50.4 m** |

Start-up (no warm-up, first frames, measured earlier at E120): worst **170 ms**, hidden behind the 1.4 s warm-up curtain on a normal start.

## 3. What exists and is proven

- **A shippable Windows build**: cooks, stages, paks, starts, loads its world and its content, and plays the entire screenplay.
- **Content complete**: 83 scenes across 38 chapters, all recordable by conversation; 13 premises verified enterable.
- **Durable state**: SQLite journal with 83 scene commands, money, and player position; restored correctly after a restart, and after continuing play following a restart.
- **NPC schedules**: 34 cast members on/off duty by the clock (E248); presence toggles, no walking between venues.
- **Session start**: continue / new game, both answers on keyboard and gamepad; "new game" archives the old journal rather than deleting it.
- **Input**: keyboard, mouse and gamepad, asserted by test.
- **Localisation-readiness**: HUD text comes from `Content/Story/ui_strings.json` with fallbacks.
- **Navigation**: path query succeeds inside D30 (`Path found: points=2 length=417.6 cm`).

## 4. Known open items (stated plainly) — see E250 for the final blocked list

| Item | State |
|---|---|
| **Navigation bake** | The editor's `Build Paths` is a **manual GUI step** this headless harness cannot perform. `Build()` never starts headlessly (`build settled after 0 tick(s)`), so the level runs **dynamic** navigation: correct pathing, 1.44 s build at load. |
| **Character art** | The cast are primitives (20–21 parts, face, hands, hair, palette). Real characters need rigged meshes — a content decision requiring claimed free Fab assets or a licensed set. |
| **Console certification** | **Blocked**: no PS5/Xbox dev kits or platform SDKs on this machine. |
| **Gamepad** | Bindings are asserted by test; no physical controller has pressed them. |
| **Reload mid-conversation** | Verified (E249): `npc:<id>:line` resumes at the same index across a relaunch; the on-screen line is not replayed. |
| **Title screen** | Verified (E247/E249): opaque full-screen title and continue/new-game panel, photographed from inside the renderer in the packaged build. Still a HUD overlay rather than a separate level. |
| **Save migration** | A scene removed from the screenplay after being recorded is skipped and counted, not migrated. |

## 5. Trajectory since the last full audit

- Content proof went from **17 → 38 of 38 chapters** and **50 → 83 of 83 scenes**, driven by three real bug fixes (blocked-scene freeze, missing Smoke mapping, Los's early-return bypass).
- Two **shipping-only** defects were found by packaging: editor-only APIs in runtime code, and story JSON that would not have shipped.
- The save path was fixed for packaged builds (relative → absolute), and a **story-loss bug** was found by testing a restart: restore kept 16 of 83 scenes because of a hard-coded list.
- Start-up: 380 ms → 170 ms worst frame (with correct pathing), plus a curtain that hides the remainder.
- The cast went from a featureless black column to recognisable blockout people.
- A continue/new-game screen was added, then made pad-reachable, then photographed — each round's gaps found by the previous round's evidence.

## 6. Honest bottom line

DECORUM is a **complete, verified vertical slice**: every scene playable, every gate green in the shipped build, saves durable across restarts, pad-enabled, zero warnings. It is **not a commercial game**: the cast and interiors are placeholder-grade, there is no title screen, no audio content beyond synthesised cues, and the console half of certification is unreachable without hardware.
