# E202 — Talk sweep gate: 34 of 35 characters answer; the failure is a data mismatch — VERIFIED

**Status: VERIFIED. Every named character now has a talk result, and the single failure is explained: one NPC
exists in the level but has no casting row.**

## 1. Why
E201 found only 5 of 34 cast had been talk-tested; the rest rested on the all-cast walk, which drives scenes but
does not prove each character answers an interaction. The sweep closes that gap.

## 2. The gate
`-DecorumTalkSweep` teleports in front of **every loaded `ADecorumNpc`**, interacts, and checks the scene chain —
the same logic as the single-NPC test, run over all of them, with coverage printed so partial runs cannot be
mistaken for full passes:
```
[TalkSweep] found 35 npc(s) loaded (expected 34)
[TalkSweep] npc_stash          talk=1 scenes=1 recorded=1
[TalkSweep] npc_content_lead   talk=1 scenes=1 recorded=1
[TalkSweep] npc_k_e            talk=1 scenes=1 recorded=1
[TalkSweep] npc_d30            talk=1 scenes=9 recorded=1
[TalkSweep] npc_los            talk=1 scenes=5 recorded=1
...
[TalkSweep] RESULT tested=35 pass=34 fail=1 noscene=0 expected=34
```

## 3. The one failure, and why it is a finding rather than a bug hunt
```
[TalkSweep] npc_driver  talk=1 scenes=1 recorded=0
[DecorumNpc] first meeting recorded for npc_driver (result=0, revision=49)
```
`npc_driver` is **present in the level** (its blockout body is built) but **absent from
`casting.json`**, which has 34 rows. That explains all three observations at once:
- the sweep found **35** NPCs where the casting table implies **34**;
- the scene chain still returns **one** scene id for the id, so it is not a "no scene" case;
- `Interact` returns **0** and no lines are printed, because there is no casting row to give it dialogue.

So the level contains a character the narrative data does not know about. It does not crash and blocks nothing —
it simply cannot be talked to.

## 4. The decision this creates (not yet made)
1. **Add a casting row** for `npc_driver` with dialogue and a scene, making it a real character; or
2. **Mark it deliberately silent** — a delivery driver with no lines — and record that as intent.

Either is fine; leaving it as an unexplained mismatch is not. It is deliberately **not fixed** this round,
because choosing between those two is a content decision, not a test result.

## 5. State of the gates
```
PREMISES      13/13          (doors)
ALL CAST      38/38 · 83/83  (chapters · scenes)
CAST AUDIT    1/35           (clipping; only the Blick-Text renderer)
TALK SWEEP    34/35 + driver explained   ← NEW
SUITE         16/16
```

## 6. Honest limits
- The sweep only sees **loaded** NPCs. It reports `found` vs `expected` for exactly that reason; a run that
  loaded 20 would say so instead of reporting 20 passing as a full pass.
- 0.7 s between interactions is enough to read state but the sweep does not verify **dialogue content** —
  only that an interaction records a scene.
- `npc_driver` remains untalkable until the content decision above is made.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumTalkSweep`
- `Content/Story/casting.json` — 34 rows (the level has 35 NPCs)
