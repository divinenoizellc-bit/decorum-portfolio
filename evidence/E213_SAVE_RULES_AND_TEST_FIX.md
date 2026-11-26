# E213 — Save-recovery rules completed; the test that the new rules broke — VERIFIED

**Status: VERIFIED. All three recovery cases behave correctly, and the one test the new rules broke is fixed
properly rather than by disabling the rules.**

## 1. The last rule from E212
E212 left one gap: **a missing `.sha` silently passed**. Now:
```
no sidecar, backup present  -> accept once, log the hash, write the sidecar   (old saves migrate)
sidecar present, unreadable -> treat as damage, restore the backup
sidecar present, readable   -> normal compare
```

## 2. Three cases, tested
| case | log | result |
|---|---|---|
| first run, no sidecar, no backup | — | save + `.prev` + `.sha` all written |
| **sidecar deleted** | `no checksum sidecar for an existing save; recording 929860AB…` | **7 scenes restored**, `.sha` regenerated |
| **sidecar replaced with `DEADBEEF…`** | `checksum mismatch (expected DEADBEEF…, found 929860AB…); restoring the good copy` | **7 scenes restored**, correct hash re-promoted |

## 3. The regression the rules caused — and the honest near-miss
`Decorum.Save.PlayerStateRoundTrip` started failing: *"no saved position before writing"* was false, because the
recovery path was **restoring a previous test run's backup into the QA namespace**.

First fix deleted `.prev`/`.sha` **at the end of the test** — which does not help, because the damage happens at
**`Open()`**, before that cleanup runs. Second fix moved the cleanup **before** `Open()` and introduced a
duplicate variable declaration.

**The near-miss:** after that failed compile I ran the suite anyway and it reported **17/17 — from the previous
binary**. That number was meaningless. Recording it here because "suite green" only means something when the
build that ran is the build that compiled.

## 4. Final state
```
SUITE        17/17   (genuine rebuild, duplicate declaration fixed)
SAVE CASES   3/3     (first run, deleted sidecar, garbage sidecar)
SLICE        unchanged; 6 beats + "Sequence complete." verified in E212
```

## 5. Honest limits
- Recovery now has three tested paths, but none of them simulates a **real** power loss mid-write.
- The QA namespace inherits production recovery behaviour; that surfaced a real design question — should QA
  namespaces back up at all? Currently they do, and the test compensates.
- One generation only, no security value in MD5, per E212.

## Files
- `Source/DecorumCore/Private/DecorumSaveStore.cpp` — sidecar rules
- `Source/DecorumEditorTools/Private/Tests/DecorumPlayerStateTest.cpp` — cleanup before open
