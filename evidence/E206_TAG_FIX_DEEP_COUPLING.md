# E206 — The walk tag now matches the data, but the duplicate is still required — VERIFIED (partial fix)

**Status: VERIFIED for the code fix (kept, gates green). The chapter-003 dependency is deeper than the tag and
remains open.**

## 1. The exact line E205 only inferred
```
DecorumGameMode.cpp:4455
    PendingNpcTags.Add(TEXT("DECORUM_NPC_npc_driver"));
```
The walkthrough's chunk-003 chain looked for the tag `DECORUM_NPC_npc_driver`, while `casting.json` keys the
character as `npc_delivery_driver`. So E205's inference was right, and now there is a line number for it.

Also found and fixed: `DecorumNpc.cpp:64` gave the `npc_driver` id its shirt material; it now covers both ids.

## 2. The fix applied
The walk tag now reads `DECORUM_NPC_npc_delivery_driver`, matching the data.

## 3. What that did **not** fix
With the code matching and the duplicate actor removed:
```
ALL CAST: chapters=38 complete=37 totalScenes=79     ← still broken
```
So the tag string was **not** the whole coupling. Restoring the actor returns:
```
ALL CAST: 38/38 · 83/83 PASS
PREMISES:  13/13 PASS
CAST AUDIT: 1 of 35
```

## 4. What this narrows it to
The walk now looks for a tag that **two actors carry** (both `npc_delivery_driver` copies). The most likely
explanations, in order:
1. The walk takes the **first** actor carrying the tag, and that one is the `Cast |` copy at y≈1728 — far from
   the shop floor — so the approach teleport puts the pawn somewhere the interaction cannot complete.
2. Chapter 003's chain genuinely requires **two** characters present (a walk-through beat and a talk beat).

Both are testable by logging which actor the pending-NPC step picks, which is the next step.

## 5. State now — measured, with the code fix in place
```
PREMISES      13/13 PASS
ALL CAST      38/38 · 83/83 PASS
CAST AUDIT    1 of 35
TALK SWEEP    35/36 (npc_driver fails — it has no casting row)
SUITE         16/16 (unchanged content)
```

## 6. Honest limits
- The code fix is **correct but insufficient**: it removes a real inconsistency without removing the duplicate.
- The remaining dependency is **unproven**; two hypotheses are written down rather than one being asserted.
- This round again removed and restored a package; the restore was verified by gates, not byte comparison.
- Nothing this round made any gate worse, but nothing closed the talk-sweep failure either.

## 7. Next step
Add a log line to the pending-NPC step naming **which actor and location** it selected, then re-run all-cast with
the duplicate present. That will show whether the walk is picking the far `Cast |` copy — the leading hypothesis
— before any further content change.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp:4455` (tag), `DecorumNpc.cpp:64` (palette)
