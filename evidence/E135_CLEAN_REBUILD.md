# E135 — Clean-room rebuild: the shipped build is reproducible from the commit — VERIFIED

**Status: VERIFIED. Deleted 2.8 GB of build output and rebuilt everything from source; every gate still passes.**

## 1. Why this mattered
Every gate so far ran against a build that had grown incrementally through ~40 rounds of packaging. If any of that had depended on stale output, nothing here would have caught it.

## 2. What was done
1. Source confirmed clean at commit **`d3b9bd0`** (`git status` empty; `Packaged/` is git-ignored).
2. **Deleted the entire `Packaged/` tree — 2.8 GB.**
3. Ran `BuildCookRun -build -cook -stage -pak -archive` from scratch.
4. Ran **every gate** against the fresh install.

## 3. Result
```
package wall time        2.3 min   (warm DDC; exit code 0)
executable staged        Packaged/Windows/Decorum.exe
story content staged     8 files, incl. screenplay_rev004.json 319 487 B
                         and ui_strings.json 458 B
```
| Gate | Fresh-install result |
|---|---|
| Automation suite (editor) | **16 / 16** |
| All-cast content | **38 / 38 chapters · 83 / 83 scenes · ALL CAST PASS** |
| Persistence after restart | **restored scenes=83**, money=500, position intact |
| M2 slice | **6 / 6 PASS** |
| Premises sweep | **13 / 13 PASS** |
| Pause round-trip | `paused (world time 6.00, paused=1)` + menu capture |
| Visual | `requirements/shots/CleanBuild_ChoicePanel_E135.png` |

## 4. What this proves
- No gate depends on incremental build state, cooked leftovers, or a previously staged file.
- The runtime JSON (screenplay, casting, UI strings) ships because `DefaultGame.ini` stages `Story` — verified in the fresh tree, not assumed.
- A second person could clone this repository, build it, and get the same behaviour.

## 5. What it does not prove
- **Determinism**: two cooks are not byte-identical (Unreal does not guarantee it); only behavioural equality is claimed.
- The build still requires the same engine version, installed at the same path.
- No installer, signing, notarisation, or store packaging — this is a portable folder.

## 6. Files
- `requirements/shots/CleanBuild_ChoicePanel_E135.png` — the choice panel from the clean build
- `requirements/E135_CLEAN_REBUILD.md`
