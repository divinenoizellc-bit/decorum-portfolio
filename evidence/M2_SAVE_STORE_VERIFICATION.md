# DECORUM — Save Store Verification (M2 step 1)

**Status:** ✅ **PASS** — automation test `Decorum.Core.SaveStore` completed `Result={Success}`, exit code 0 (2026-11-22 19:34 UTC).
**Artifact:** `Saved\SaveGames\Decorum_automation.sqlite` (20,480 B) + `.prev` backup (20,480 B) — both present after the run.

## What the test proves
1. Store opens against a real file (`LogSQLiteDatabase: Opened database '...Decorum_automation.sqlite'`).
2. Commit writes a command + advances revision/tick atomically.
3. The idempotency ledger knows the command after commit.
4. The store reopens (second open logged) and the command **survived the reopen** — durability across process state.
5. A second command commits and both remain known.
6. The `.prev` generation is created on open — two-generation safety exists in practice.

## Bugs the test caught (and fixed)
| # | Bug | Evidence | Fix |
|---|---|---|---|
| 1 | **Modules never loaded** — uproject only listed `Decorum`, so `DecorumCore` (and the rest) never loaded; its test registration static never ran. | `Automation List` printed every test name; no `Decorum*`; no `DecorumCore` load line. | Full module list in `Decorum.uproject` (Core at PreDefault, rest Default, editor tools Editor type). |
| 2 | **Schema half-created** — `Execute()` runs only the first statement of a `;`-separated batch, so the `commands` table never existed. | Test error: `no such table: commands`. | Each `CREATE TABLE` executed as a separate `Execute()` call. |
| 3 | **Invalid SQLite parameter syntax** — `?id` named bindings are not valid; SQLite supports `?` positional or `:name`/`@name`/`$name`. | `Failed to create prepared statement from 'INSERT INTO commands ... (?id, ?rev ...)'`. | Positional `?` placeholders with 1-based `SetBindingValueByIndex`. |

Also fixed during this step: `UCapsuleComponent` incomplete-type compile error (missing `Components/CapsuleComponent.h`).

## Known item surfaced by the run
The log warns that a retained content package references `WorldBLD Launcher` content while the plugin is disabled (`T_EmptyNormal` under `/WorldBLD/MiniTools/...`). The world content has WorldBLD asset references. Resolution belongs to the M2 content pass: either bake/replace those references or mount WorldBLD for authoring sessions. It does not block the save store or the clean C++ build.

## Reproduce
```
UnrealEditor-Cmd.exe <uproject> -unattended -NullRHI -nosound -NoSplash -log \
  -ExecCmds="Automation RunTests Decorum.Core.SaveStore;Quit" \
  -TestExit="Automation Test Queue Empty"
```
Delete `Saved\SaveGames\Decorum_automation.sqlite*` first for a cold run.
