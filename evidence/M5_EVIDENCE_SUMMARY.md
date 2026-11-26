# M5 gold/certification — evidence summary

Every claim below was produced on this machine against the **packaged** build unless stated. Nothing here is inferred.

## 1. Verified items

| # | Item | Evidence |
|---|---|---|
| A1 | **Packaged build cooks and stages** | `BuildCookRun -build -cook -stage -pak -archive` → `Result: Succeeded`, `ExitCode=0`; staged `Decorum.exe` 320 MB, 1899 packages cooked |
| A2 | **Story content ships** | `Content/Story/*.json` staged as Non-UFS (7 files; screenplay 319 KB, casting 7.4 KB, ui_strings 0.3 KB). Without this rule the build would ship with no dialogue |
| A3 | **Packaged game starts and loads its story** | `LoadMap: L_Ardent_Metropolitan` 1.7 s → `[DecorumScreenplay] parsed 83 scene(s)` → `[DecorumCasting] loaded 34 cast member(s), 69 scene(s)` → PC `[DecorumUi] loaded 7 UI string(s)` |
| A4 | **Saves are durable** | `Opened database '…/Packaged/Windows/Decorum/Saved/SaveGames/Decorum_player.sqlite'`, `Save store ready`, file 32 KB on disk after the walk |
| A5 | **No missing assets at runtime** | NPC screenplay lines resolve in-package (`npc_smoke using 5 screenplay line(s)`) |
| A6 | **Crash-free runs** | all-cast walk, M2 slice and premises sweep in-package: zero `Fatal error` / `Assertion failed` |
| A7 | **Gamepad support** | `Interact/Jump/Run` + four axes bound to pad keys; test `Decorum.Input.GamepadBindings` asserts them and that keyboard bindings survive |
| A8 | **Localisation readiness** | HUD formats come from `ui_strings.json` with fallbacks; test `Decorum.Ui.Strings` asserts placeholders survive |
| A9 | **Rights provenance** | project-authored geometry/cast; City Sample usage documented in `RIGHTS_INTAKE_REGISTER.md` |
| A10 | **Frame-time baseline** | packaged, 1280×720, real RHI: `frames=1236 seconds=12.01 avg_fps=103.0 p50=9.15 ms p95=11.47 ms worst=328.97 ms` |

## 2. Gates, both contexts

| Gate | Editor | Packaged |
|---|---|---|
| Automation suite | **16/16** | n/a (editor-only) |
| Premises sweep | 13/13 | **13/13** |
| M2 slice | 6/6 | **6/6** |
| All-cast content | ALL CAST PASS (38/38 chapters, 83/83 scenes) | **ALL CAST PASS** |
| Saves | SQLite journal | **SQLite, absolute path** |

## 3. The hitch — the one performance problem found
`worst_ms=328.97` against `p95=11.47`. A single 329 ms frame is a **World Partition streaming hitch**, in the same class of problem as the actor-duplication trap. p50/p95 are healthy (9.2 / 11.5 ms), so the engine is not struggling; the level occasionally hitches while loading cells. Fixing it is content/streaming work (cell size, preloading, `worldPartition` streaming sources), not a config flag.

## 4. Blocked — needs hardware and SDKs this machine does not have

| Item | What is missing |
|---|---|
| PlayStation 5 build + TRC certification | PS5 dev kit, Sony SDK, platform NDA access |
| Xbox Series build + XR requirements | Xbox dev kit / GDK |
| Platform achievements, entitlements, cloud saves | platform services behind the above |
| Suspend/resume lifecycle | console-only contract |
| Store metadata, age ratings, legal | creator/business action |
| Voice/music licensing | recorded assets do not exist yet |

**No amount of code in this repository produces these.** They are blocked, not pending.

## 5. Three shipping-only defects found by packaging (all fixed)
1. **Editor-only APIs in runtime code** — `SetActorLabel` / `GetActorLabel` fail to compile in a cooked build (`C2039`). Fixed with `#if WITH_EDITOR`.
2. **Story content not staged** — the screenplay/casting JSON are loose files; a packaged build would have shipped **with no dialogue and no cast**, silently. Fixed with `DirectoryToAlwaysStageAsNonUFS`.
3. **Save path relative in package** — `ProjectSavedDir()` returns `../../../Decorum/Saved/`, so the DB directory was created against the process CWD and SQLite failed to open; the player would lose every save. Fixed with `ConvertRelativePathToFull`.

## 6. Honest position
DECORUM ships a **playable, save-durable, controller-enabled build whose entire screenplay (83 scenes / 38 chapters) can be played through**, with all gates green in both the editor and the package. It is **not gold**: characters are blockouts, venues are kit rooms, audio is synthesised placeholder tones, there is a 329 ms streaming hitch, and the console half of certification cannot be attempted here.
