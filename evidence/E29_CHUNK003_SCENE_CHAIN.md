# E29 — Chunk 003 six-scene chain — **VERIFIED**

**Status: VERIFIED** — all six scenes of "YOUR NAME ON IT" are playable beats, ordered, and durable.

## The chapter (from `screenplay_rev004.json`)
Chapter **003 — YOUR NAME ON IT**, six scenes:
| Scene | Title | Beat implemented |
|---|---|---|
| SCN_003_01 | SATURDAY | Jabari enters through the service entrance (door + walk) |
| SCN_003_02 | SIGN HERE | The delivery driver waits; count the shipment; sign (refused on mismatch) |
| SCN_003_03 | HE'S RIGHT THERE | The visitor/driver conversation on the floor |
| SCN_003_04 | STONE | Stone comes through the front |
| SCN_003_05 | THE INVITE | D30 catches him at end of shift |
| SCN_003_06 | FIRST KEYS | Buy the Dunley Merit's keys at Stone's lot bay |

## The chain (durable, ordered)
`FDecorumSceneChain` (pure, tested) + `UDecorumNarrativeSubsystem`:
- `npc_driver` → **SCN_003_03** (requires the signed manifest in the journal)
- `npc_stone` → **SCN_003_04** (requires 003_03)
- `npc_d30` → **SCN_003_05** (requires 003_04)
- Each completion commits `scene:<id>:done` through Core **once**; re-talking records nothing.
- On startup the subsystem restores the done set from the journal.

## Proof — pure chain test
```
Decorum.Narrative.SceneChain → Result={Success} → EXIT CODE: 0
```
Asserts NPC→scene mapping, prerequisites, order enforcement, and no repeats.

## Proof — full loop, fresh save
```
[DecorumNarrative] restored 0 done scene(s).
RECEIVING BEAT PASS
NPC BEAT PASS                       (Smoke — not chained)
scene done: SCN_003_03 (1 total)    NPC BEAT PASS
scene done: SCN_003_04 (2 total)    NPC BEAT PASS
scene done: SCN_003_05 (3 total)    NPC BEAT PASS
PURCHASE BEAT PASS                  (keys at Stone's bay)
```

## Proof — reload
```
[DecorumNarrative] restored 3 done scene(s).
SCN_003_03/04/05 already done; nothing recorded.
RECEIVING BEAT PASS · PURCHASE BEAT PASS
```
No duplicate commands on replay; the journal holds the chain.

## Honest limits
- **These are beats, not cinematics**: dialogue prints to the log; there is no dialogue UI, no voice audio, no camera staging yet.
- Scene text is line lists per NPC — the screenplay's branch structure (e.g. "IF JABARI SIGNS ANYWAY") is not yet implemented.
- The visitor of SCN_003_03 is represented by the Delivery Driver NPC.
- Line progress within a conversation is runtime-only; scene completion is durable.

## Files
- `Source/DecorumNarrative/Public/DecorumNarrativeSubsystem.h`, `Private/DecorumNarrativeSubsystem.cpp`
- `Source/DecorumCore/*` — `HasCommandContaining`
- `Source/Decorum/Private/DecorumNpc.cpp` — conversation advances the chain
- `Source/Decorum/Private/DecorumGameMode.cpp` — talk queue Smoke → driver → Stone → D30 → keys
- `Source/DecorumEditorTools/Private/Tests/DecorumNarrativeTest.cpp`
