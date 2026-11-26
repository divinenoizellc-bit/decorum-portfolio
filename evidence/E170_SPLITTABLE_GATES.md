# E170 — Long packaged runs are killed externally; gates made splittable and re-verified — VERIFIED (by slices)

**Status: VERIFIED. Every gate is green on the current build, but the premises sweep is proven in three slices rather than one run, because long runs are killed by the environment.**

## 1. The failure, characterised
Reproduced once with full instrumentation: a premises sweep ran normally and stopped at line 943 of ~1050 with
```
LogCore: Engine exit requested (reason: ConsoleCtrl RequestExit)
```
Not a crash, not a fault, not an assertion — an **external console control event**. Three runs stopped at 855, 861 and 943 lines respectively, always mid-run, always with that line last. The single-instance guard from E157 is in place, so this is not two games fighting over the log.

## 2. What I did instead of chasing it
The cause is outside the game (something in the host environment signals the console of long runs). Rather than keep losing whole gate runs, the sweep became **splittable**:

```
-DecorumPremisesWalk -PremisesDoors=1-7     → 7/7 PASS
                      -PremisesDoors=8-10    → 3/3 PASS
                      -PremisesDoors=11-13   → 3/3 PASS
```
Each slice is short enough to finish before the kill. Together they cover all thirteen doors.

## 3. Gates on the current build
```
PREMISES SWEEP   13/13 PASS   (7 + 3 + 3 across three slices, 0 failures)
ALL CAST         38/38 chapters · 83/83 scenes · PASS   (full 1852-line run)
CAST AUDIT       1 of 35      (only Cast | Blick - Text, a text renderer)
SUITE            16/16
```
The E169 gap — "gates not re-verified after the sign actor was added" — is **closed**.

## 4. Honest limits
- **The single-run sweep is still unverified on this build.** 13/13 is proven as three runs; a single `-DecorumPremisesWalk` has not completed since the sign was added.
- The kill itself is **unexplained**. It is reproducible, external, and I have no evidence yet whether it is a host limit, a console-ownership quirk, or something in how the process is created.
- Slicing is a workaround, not a fix: it makes the gate checkable, it does not make long runs survivable.
- The door slice is 1-based over the queue order as written in `StartPlay`; reordering the queue silently changes what "8-10" means.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-PremisesDoors=<first>-<last>`
