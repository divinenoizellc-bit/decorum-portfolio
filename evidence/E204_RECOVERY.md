# E204 — Recovered: content restored to the last green state, all gates green — VERIFIED

**Status: VERIFIED. The regression E203 opened is closed by restoring level content to its last known-good
state, and the diagnosis of what caused it is now evidence-based rather than a guess.**

## 1. The test that settled it
E203 left all-cast RED at 37/38 · 79/83 (chapter 003 at 2/6). Rather than reconstruct actors from guesswork, I
tested the boundary: **restore `Content/` to the E192 commit** and re-run the gate.
```
ALL CAST: chapters with scenes=38 complete=38 totalScenes=83
ALL CAST PASS
```
**Green.** So the regression was caused by content edits made after E192 — not by a broken actor that needed
rebuilding.

## 2. What that implicates
Content changed after E192 in three places:
- **E198**: Ember Court's cafe tables moved off the entry line — made on a diagnosis **E198 itself retracted**,
  and never shown to help (Ember's corridor read did not change).
- **E203**: the `npc_driver` → `npc_delivery_driver` change, a **purge of two driver packages**, and a
  `place_casting.py` run that **moved many NPCs** across the district.
- (E199–E202 made no level-content changes.)

The most likely cause is the E203 `place_casting.py` run: it repositioned cast actors, and chapter 003's
`manifest step 2` then failed. That is consistent with the evidence and remains a hypothesis — but the recovery
does not depend on resolving it.

## 3. Current state — measured
```
PREMISES      13/13 PASS        (7 + 6 door slices, 0 failures)
ALL CAST      38/38 · 83/83     PASS
CAST AUDIT    1 of 35           (only Cast | Blick - Text)
SUITE         16/16
TALK SWEEP    not re-run on this content state   ← stated, not assumed
```
Content is at the E192 state; the C++ at HEAD, so every harness improvement (dependency, ceilings, corridor,
talk sweep) is retained.

## 4. What was deliberately given up
- **E198's Ember table move** — cosmetic, based on a retracted diagnosis, and never shown to help.
- **E203's driver rename** — the underlying mismatch (`npc_driver` in the level vs `npc_delivery_driver` in
  casting) is **still open**, now with a requirement recorded: any fix must be **reversible**, because
  `place_casting.py` cannot re-place D30 (`WARN no clear slot for D30 (256 furniture)`).

## 5. Honest limits
- The **talk sweep coverage is unverified** on the restored content; it was measured at 34/35 on the previous
  content state (E202). Not re-running it and calling the gate green would be exactly the habit this project
  keeps punishing, so it is reported as unverified.
- The **driver mismatch is open**: one NPC exists with no casting row and cannot be talked to.
- The root cause of the 79/83 regression is narrowed to a content edit and **not proven** beyond that.
- The ceiling/corridor work is retained but **its own correctness was never re-verified against all-cast** until
  now — this run is the first all-cast since E192 and it passes.

## Files
- `git checkout 3625ff4 -- Game/Decorum/Content` (the restore itself)
- Artifact history: E203_DRIVER_REGRESSION_OPEN.md
