# E212 — Silent corruption is now caught: checksum sidecar — VERIFIED

**Status: VERIFIED. The last hole E211 documented is closed: a save that still opens but is not the file we wrote
is rejected and the good copy is restored.**

## 1. The hole
E211's recovery only fired when the schema failed. A database can be damaged in a way that **still opens and
initialises**: the old code would then promote the damaged file over the good backup, and the player would lose
the run silently, with no error anywhere.

## 2. What was added
- `Close()` writes **`Decorum_player.sqlite.sha`** — the MD5 of the database bytes as they were at the last clean
  close — next to the `.prev` backup, so both describe the same state.
- `Open()` compares the live file's MD5 with the sidecar after the schema initialises. On mismatch it logs the
  expected and found hashes, closes, restores `.prev`, and re-initialises.

## 3. The test
Header intact, **100 bytes flipped at offset 15,000** of a 20,480-byte save (so SQLite can still open it):
```
[Decorum] Save checksum mismatch (expected A319E32E…, found 22366E46…); restoring the good copy
[DecorumNarrative] restored 7 scene(s) from the journal (0 unknown)
[DecorumNarrative] restored 7 done scene(s); active chapter 3.
[Decorum] backup on close: ok, checksum: A319E32E…
```
The damaged file **opened successfully** — only the checksum caught it — and the run was recovered intact,
with the restored file re-promoted under the correct hash.

## 4. Verified alongside
```
SUITE   17/17
SLICE   6 beats PASS · "Sequence complete." · save + .prev (20,480) + .sha (32 bytes) all written
```
The walkthrough still passes end to end with the new save logic, and now leaves a checksum on close.

## 5. M1 acceptance
| # | check | state |
|---|---|---|
| 4 | interrupted write leaves a loadable state | **PASS — safe, previous state restored, and silent corruption detected** |
| 1 | second-machine reproducibility | still **NOT TESTED** |

**M1 remains open solely on check 1**, which cannot be tested on this machine.

## 6. Honest limits
- MD5 detects **accidental** damage; it is not a security mechanism.
- The checksum covers the file at close; a crash mid-session still loses that session's progress (unchanged).
- One generation only: corrupt file **and** damaged `.prev` means no recovery.
- If the `.sha` sidecar is itself lost, the check silently passes — absence of evidence is treated as fine.
- Proven by flipping bytes, not by a genuine disk fault.

## Files
- `Source/DecorumCore/Private/DecorumSaveStore.cpp` — `HashFileBytes`, checksum verify in `Open()`, sidecar in `Close()`
