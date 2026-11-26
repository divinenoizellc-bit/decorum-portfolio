# E203 — I tried to fix `npc_driver` and broke a green gate — OPEN REGRESSION

**Status: REGRESSION OPEN. All-cast is RED at 37/38 chapters · 79/83 scenes, down from 38/38 · 83/83, and my
revert did not restore it.**

## 1. What I found
E202's one talk failure was a **naming mismatch**: `casting.json` has `npc_delivery_driver` with scene
`SCN_003_02` (real DELIVERY DRIVER dialogue in the screenplay: "Need a signature.", "It's all there.", "Man, I
got other stops."), while the level actor was `npc_driver`. The talk sweep also found **35** NPCs where the
casting table has **34**, i.e. a duplicate.

## 2. What I did
1. Changed the placement tool's id to `npc_delivery_driver` and moved the actor away from the receiving station.
2. Purged the stale packages — **2 actors**: `NPC | Delivery Driver` and `Cast | Delivery Driver`.
3. Re-placed via `place_d30_npcs.py`.

## 3. What broke
```
ALL CAST: chapters with scenes=38 complete=37 totalScenes=79     (was 38/38 · 83/83)
manifest step 1 interact=1 signed=1
manifest step 2 interact=0 signed=1                              ← fails here
```

## 4. What I tried, and what it did not fix
| attempt | result |
|---|---|
| move driver clear of the station | 37/38 — the tool's "position" argument does not move the actor; it lands at the same slot (-23195, 615) regardless |
| re-run `place_casting.py` | logs `WARN no clear slot for D30 (256 furniture)` — the cast-table actor for D30 **cannot be re-placed** by the generic slot search |
| revert id and position, purge and re-place | still 37/38 · 79/83 |

## 5. Current state, measured
- Talk sweep: **34 NPCs**, ids matching **all 34 casting rows** exactly, including `npc_delivery_driver`.
- All-cast: **RED** — one chapter incomplete, 4 scenes missing, failing at `manifest step 2`.
- Doors: **13/13** (verified before this change sequence).
- Cast audit: 1/35 buried (the Blick-Text renderer).

## 6. Leading hypothesis (not confirmed)
The original state had **two** actors for the driver — one from `place_d30_npcs.py` (`NPC | …`) and one from
`place_casting.py` (`Cast | …`). I purged both. The generic cast placement **refuses D30** because the hand-built
shop has 256 collision pieces, so the second actor cannot be recreated by that tool. Something in the missing
actor was contributing to the chapter that now fails.

## 7. What the next step must be
Give D30's cast row an **explicit placement** (fixed coordinates, bypassing the generic slot search) so the pair
can be restored exactly, then re-run all-cast. Until that is done this gate is red and should be treated as such.

## 8. Honest assessment
- **I broke a green gate while trying to fix a cosmetic mismatch**, and the revert did not undo it. That is the
  most important sentence in this document.
- The lesson is the one E198 already taught and I did not apply: **before purging actors to fix a data mismatch,
  prove the purge is reversible** — `place_casting.py` cannot re-place D30, so this purge was not.
- The talk-sweep improvement from E202 still stands (34/34 pass with ids now matching casting), but it was bought
  with a regression elsewhere, which is not a good trade until all-cast is green again.

## Files
- `Tools/place_d30_npcs.py`, `Tools/purge_driver_npc.py`
- Gate state: **ALL CAST RED (37/38 · 79/83)**
