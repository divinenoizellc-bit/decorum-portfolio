# E111 — HUD strings externalised; every gate now runs in the packaged build — VERIFIED

**Status: VERIFIED.** Localisation readiness (A8) is done, and the premises sweep — the last gate that only ran in the editor — passes inside the package.

## 1. HUD strings moved into content
New `FDecorumUiStrings` reads `Content/Story/ui_strings.json` and the HUD formats from it:
```json
{ "chapter": "CHAPTER {0}  —  {1}", "scene": "{0} {1}",
  "scenes": "SCENES  {0} / {1}", "story": "STORY  {0}",
  "money": "{0}", "done": "[x]", "todo": "[ ]" }
```
Every pattern has a **built-in fallback**, so a missing or broken content file can never blank the interface. `Decorum` module gained the `Json` dependency it needed.

Proof:
```
[DecorumUi] loaded 7 UI string(s) from ui_strings.json.
SUITE 16/16
```
The new test `Decorum.Ui.Strings` asserts the table loads, that each format keeps its placeholders (a translation losing `{0}` would silently drop a value), and that unknown keys return nothing rather than being invented.

## 2. Packaged premises sweep — 13/13
```
repackage: Result: Succeeded · ExitCode=0
packaged exe -DecorumPremisesWalk → PASS=13 FAIL=0
```
This was the last gate that had only ever been run in the editor. Every gate now has packaged evidence:
| Gate | Editor | Packaged |
|---|---|---|
| suite | 16/16 | n/a (editor-only tests) |
| premises sweep | 13/13 | **13/13** |
| M2 slice | 6/6 | **6/6** |
| all-cast content | ALL CAST PASS | **ALL CAST PASS** |
| saves | SQLite | **SQLite at absolute path** |

## 3. M5 scoreboard
| Item | Status |
|---|---|
| A1 packaging · A2 story staging · A3 startup · A4 saves · A5 assets · A6 crash-free | ✅ |
| A7 gamepad support | ✅ bindings + test |
| A8 HUD localisation readiness | ✅ |
| A10 frame-time baseline | ❌ still open |
| console certification | ⛔ blocked (no dev kits/SDKs) |

## 4. Why A10 is still open
Frame time cannot be measured under `-NullRHI`; it needs a rendered session. The honest options are a timed GPU run with `-benchmark`/FPS-chart output on this machine, or accepting the map-load figure (0.97 s) as the only timing we have. That is a next-round item, not a claim.

## Files
- `Source/Decorum/Public/DecorumUiStrings.h`, `Private/DecorumUiStrings.cpp`
- `Content/Story/ui_strings.json`
- `Source/Decorum/Private/DecorumHud.cpp` — formats from the table
- `Source/DecorumEditorTools/Private/Tests/DecorumUiStringsTest.cpp`
- `Source/Decorum/Decorum.Build.cs` — `Json`
