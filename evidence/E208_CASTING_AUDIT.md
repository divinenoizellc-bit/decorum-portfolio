# E208 — A casting consistency check, and the district now passes it — VERIFIED

**Status: VERIFIED. The audit that would have caught E203–E207 in minutes exists, the one inconsistency it found
is fixed, and every gate is green.**

## 1. Why this tool
Five rounds were spent on one character because three sources disagreed and **nothing compared them**. This
compares them every round.

## 2. Two attempts — the first one was wrong
| version | how it enumerated actors | result |
|---|---|---|
| editor-side | load descriptors, scan loaded actors | **nine false "missing actor"** rows — World Partition only had a subset of cells loaded |
| runtime-based | parse the `-DecorumTalkSweep` log, which sees **35** actors | accurate |

The editor-side version is kept in the repo as `audit_casting_data.py` with a note explaining why it cannot be
trusted; `audit_casting_from_sweep.py` is the one that works. This is the same trap the project hit with
themes and corridors: **the editor does not see the whole World Partition level.**

## 3. What it checks
1. every casting row has an actor in the level
2. every actor has a casting row
3. no `npc_id` has more than one actor
4. every casting scene id exists in the screenplay

## 4. Before and after
```
before : rows=34  ids=34  actors=35  duplicates={npc_delivery_driver: 2}   INCONSISTENT
after  : rows=34  ids=34  actors=34  duplicates=none  unknown scenes=none  CONSISTENT
```
The duplicate was the `Cast |` copy of the delivery driver; the `NPC |` copy at (-23195, 615) is the one the
walkthrough's tag lookup resolves, so that one was kept.

## 5. Gates after the dedupe
```
ALL CAST      38/38 · 83/83  PASS
PREMISES      13/13          PASS
CAST AUDIT    1 of 35        (only Cast | Blick - Text)
SUITE         16/16
CASTING       CONSISTENT
```

## 6. Honest limits
- The audit depends on the sweep run producing a log; it is a **two-step process**, not a single command, and it
  is not yet wired into the editor test suite.
- It checks **ids and scene references**, not behaviour: an actor can be consistent and still unreachable.
- The talk sweep itself remains **order-dependent** for its pass/fail counts (E207); only its *id list* is used
  here, which is order-independent.
- The editor-side script is retained but marked unusable for this purpose.

## 7. What it would have caught
The E203 regression was `npc_driver` present with no casting row and `npc_delivery_driver` present twice. Both
lines would have appeared immediately:
```
actors without row: ['npc_driver']
duplicate ids     : {'npc_delivery_driver': 2}
```

## Files
- `Tools/audit_casting_from_sweep.py` (the working audit)
- `Tools/audit_casting_data.py` (editor-side, retained with its limitation documented)
- `requirements/_casting_audit.json` (machine-readable report)
