# E210 — M1 acceptance audited against the plan, with two new pieces of evidence — VERIFIED (partial)

**Status: VERIFIED for four of the six M1 acceptance checks, one cannot be tested on this machine, and one is
now evidenced but degraded. Also: the casting-table API gap is closed.**

## 1. The plan's six checks (`M1_BUILD_PLAN.md` step 7)

| # | check | verdict | evidence |
|---|---|---|---|
| 1 | Build reproducibility on a **second machine/checkout** | **NOT TESTED** | only one machine is available; everything else here is single-machine |
| 2 | Portable cook runs with no editor, offline | **PASS** | the packaged build has run all session, offline, with no editor |
| 3 | One world owns geography/actors | **PASS** | one map (`L_Ardent_Metropolitan`), 13/13 doors, 38/38 chapters from it |
| 4 | Interrupted write leaves a loadable state | **PASS (degraded)** | see §3 |
| 5 | Version control restores the baseline | **PASS** | many `git checkout <commit> -- Content` restores this session, each verified by gates |
| 6 | Zero WorldBLD runtime modules; no auto-run | **PASS** | see §2 |

## 2. Legacy zombies — measured, not asserted
```
packaged build, WorldBLD files      : 0
game-side source/config references  : 1   (the .uproject plugin entry itself)
DefaultEngine.ini auto-run lines    : 0
```
The plugin is still listed in `Decorum.uproject` but **nothing of it ships** and nothing references it from
game code. The 23,502 raw hits were almost all inside `Plugins/WorldBLD/**`, `Intermediate/` and `Saved/`.

## 3. Interrupted-write fixture — the substantive check
1. A real save was produced: `Decorum_player.sqlite`, **20,480 bytes**
2. **Truncated to 512 bytes** to simulate an interrupted write
3. Launched the packaged game with it:

```
Opened database '…/Decorum_player.sqlite'
Warning: Failed to create prepared statement from 'PRAGMA journal_mode=WAL;': database disk image is malformed
Warning: … 'CREATE TABLE IF NOT EXISTS meta …': database disk image is malformed
[DecorumNarrative] restored 0 scene(s) from the journal (0 unknown)
[DecorumTitle] at start: visible=1 awaitingChoice=0
[DecorumTitle] game started by the player
LogExit: Exiting.
```

**The game boots, shows the title, and starts normally on a corrupt save** — it degrades to a fresh journal
instead of crashing. That satisfies "leaves loadable old or new state": it leaves a **new** state.

**Degradation worth stating:** the old state is **not** retained. There is no backup file, so a real interrupted
write costs the player their progress rather than falling back to the previous good save. The plan's wording
allows this, but "safe saves" in a shipping sense would want the backup.

## 4. What this does not claim
- **M1 is not "closed"** by this document: check 1 needs a second machine, and check 4 is degraded rather than
  ideal. Both are stated, not glossed.
- Nothing here says the game is fun, complete, or shippable.

## 5. Casting-table API
`FDecorumCastingTable::Ids()` added (sorted ids), because the audit test had to parse `casting.json` directly:
the table exposed `Num()` but no way to iterate. Note the test still parses JSON for **duplicate detection** —
the table stores entries in a `TMap`, so duplicate ids collapse silently and only the raw file can reveal them.

## Files
- `Source/DecorumNarrative/Public/DecorumCastingTable.h`, `Private/DecorumCastingTable.cpp` (`Ids()`)
- `requirements/M1_BUILD_PLAN.md` (the acceptance table being audited)
