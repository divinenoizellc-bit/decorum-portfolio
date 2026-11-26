# E27 — NPC dialogue foundation (chunk 003 scenes 03–05) — **VERIFIED**

**Status: VERIFIED** — NPCs speak, first meetings are durable, and the full slice loop (receiving → dialogue → purchase) passes fresh and after a reload.

## The mechanic
`ADecorumNpc` (Decorum module):
- Line set per NPC; **Interact advances the line and wraps** at the end.
- **First contact is a durable story fact** — `story:met:<npc>` committed through Core once.
- People are **solid to bodies but transparent to interaction sight lines** (`ECC_Visibility` ignored), so an NPC standing in front of a desk does not hide it.
- The interaction verb requires **looking at a person** (facing ≥ 0.75) to talk; furniture keeps the generous 0.30 reach.

## The cast placed in D30 (from the voice roster / screenplay)
| NPC | Location (world cm) | Lines |
|---|---|---|
| Smoke | (−22703.9, 846.8, −274.1) | "Count it against this. If it match, sign it…" · "He right. Fix the count." · "This your signature?" |
| D30 | (−23485.0, 705.2, −274.1) | "You're on the floor today." · "Close it out before you go." |
| Delivery Driver | (−22431.4, 581.8, −274.1) | "Shipment's in. Count it before I go." · "Paperwork's on the desk." |
| Stone | (−23336.5, 358.2, −274.1) | "You still counting other people's boxes?" · "Come by the lot when you're done." |

## Proof — unit test
```
Decorum.Npc.DialogueLines → Result={Success} → EXIT CODE: 0
```
Asserts: starts at line 0 · speaks · advances · wraps to the first line.

## Proof — full slice loop, fresh save
```
[Decorum] Count corrected at D30_Receiving_Desk: manifest=12 delivered was 11, now 12.
RECEIVING BEAT PASS   (interact=1 signed=1 countsMatch=1 doorPhasePassed=1)
NPC BEAT PASS         (talked=1 lines 0→1 metRecorded=1)
PURCHASE BEAT PASS    (interact=1 ownsKeys=1 money=300)
```

## Proof — reload (new process)
```
[DecorumRestore] signature=1 recount=1 revision=4
RECEIVING BEAT PASS   (interact=0 — restored)
NPC BEAT PASS         (metRecorded=1)
PURCHASE BEAT PASS    (ownsKeys=1 money=300 — restored)
```
Four durable commands came back (recount · signature · meeting · purchase).

## Bugs found and fixed this round
1. **NPC blocked the desk's sight line** — the sign beat failed (`signed=0`) because Smoke stood between the approach and the desk. Fixed: NPCs ignore the visibility channel.
2. **Person-vs-furniture reach** — nearest-interactable made a person beat a desk. Fixed: people require facing ≥ 0.75, furniture 0.30.
3. **Harness didn't aim at the person** — the talk failed at facing 0.46. Fixed: the walk-through now looks at the NPC before interacting (as a player would).

## Honest limits
- **Line progress is runtime state** — it resets per session; only the first meeting is durable. Dialogue progress persistence is future work.
- Dialogue is **text in the log** (no UI, no audio) — the voice roster's lines are the text source.
- Possible **duplicate NPC actors** from re-placement (world-partition packages can't be deleted headlessly) — cleanup pending in a streaming session.

## Files
- `Source/Decorum/Public/DecorumNpc.h`, `Private/DecorumNpc.cpp`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — person-aware interaction rule
- `Source/Decorum/Private/DecorumGameMode.cpp` — NPC beat in the walk-through
- `Tools/place_d30_npcs.py`, `DecorumEditorTools/Private/Tests/DecorumNpcTest.cpp`
