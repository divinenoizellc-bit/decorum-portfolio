# E211 — Interrupted writes now recover the previous state — VERIFIED

**Status: VERIFIED. M1's "safe saves" check goes from *degraded* to *safe*: a truncated save now restores the
last cleanly-closed state (7 scenes recovered) instead of starting blank.**

## 1. What E210 exposed
An interrupted write booted fine but **lost the run**, because `Open()` copied the live file to `.prev`
*before* opening it — so a truncated save overwrote its own good backup with the corrupt one.

## 2. Three faults, found one at a time
| # | fault | evidence | fix |
|---|---|---|---|
| 1 | backup written **before** validation | a truncated save left `.prev` equally truncated | validate first; restore from `.prev` on failure |
| 2 | `IFileManager::Copy` reported **success while writing nothing** | `save backup …: ok, exists-after=no` | replaced with an explicit read-bytes/write-bytes copy |
| 3 | the byte copy **failed while the database was open** | `save backup …: FAILED, exists-after=no` | the backup now happens in `Close()`, after the database closes and the file is unlocked |

The third one is the interesting one: while SQLite holds the file, it cannot be read out from under it. Writing
the backup at close is both simpler and more honest — `.prev` is by definition the **last cleanly-closed** state.

## 3. The test, end to end
```
live save            : 20,480 bytes
truncated live save  :    512 bytes          (.prev untouched at 20,480)
launch               :
  Warning: … 'PRAGMA journal_mode=WAL;': database disk image is malformed
  [Decorum] Save schema (meta) unusable: database disk image is malformed
  [Decorum] Live save is unreadable; restoring the previous good copy from …Decorum_player.sqlite.prev
  [DecorumNarrative] restored 7 scene(s) from the journal (0 unknown)
  [Decorum] backup on close: ok
after                : live 20,480 bytes, .prev 20,480 bytes
```
**Seven scenes recovered** — the player's progress survives an interrupted write.

## 4. Gates
```
SUITE   17/17   (SaveStore test covers open/close/reopen)
```
Content unchanged, so premises 13/13 · all-cast 38/38 · 83/83 · cast audit 1/35 stand from E210's build.

## 5. M1 acceptance, updated
| # | check | before | now |
|---|---|---|---|
| 4 | interrupted write leaves a loadable state | PASS (degraded — new state) | **PASS (safe — previous state restored)** |
| 1 | second-machine reproducibility | NOT TESTED | still **NOT TESTED** (single machine) |

**M1 is still not closed**: check 1 remains untestable here, and this document does not claim otherwise.

## 6. Honest limits
- Recovery restores the **last cleanly-closed** state, so a crash loses everything since the previous clean exit
  — that is the correct, conservative behaviour, but it is not "no data loss".
- Only one generation is kept (`.prev`); a second corruption before a clean close would lose the backup too.
- The restore path has been proven with a **truncated file**, not with a real power cut mid-write.
- The backup is a full file copy; there is no checksum, so a *silently* corrupted database that still opens would
  be promoted over the good copy.

## Files
- `Source/DecorumCore/Private/DecorumSaveStore.cpp` — reordered backup, byte copy, backup-on-close
