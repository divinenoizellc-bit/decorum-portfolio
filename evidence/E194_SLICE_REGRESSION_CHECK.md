# E194 — The slice still plays after the world changed around it — VERIFIED

**Status: VERIFIED. The full M2 journey passes on the current build with identical numbers to E173, sixteen
rounds after it was last proven.**

## 1. Why this mattered
Between E173 (slice verified end-to-end) and now, the world changed a great deal: ten venue ceilings, seven
themed fixture sets (~65 pieces), illuminated interiors, a re-sited venue, and four new placement guards. All of
that sits **inside the same buildings the slice walks through**. None of it had been re-proven against the
actual player journey.

## 2. The run (fresh save)
```
[DecorumWalk] Door phase: passed=176.0 cm, station found=1
[DecorumWalk] Receiving beat: interact=1 signed=1 countsMatch=1 doorPhasePassed=1
[DecorumWalk] RECEIVING BEAT PASS
[DecorumWalk] NPC BEAT PASS ×4   (scenesDone 3 → 4 → 5 → 6)
[DecorumWalk] Purchase beat: interact=1 ownsKeys=1 money=300
[DecorumWalk] PURCHASE BEAT PASS
[DecorumWalk] Sequence complete.
```
Save written: `Decorum_player.sqlite`.

## 3. The relaunch (save kept)
```
[DecorumTitle] at start: visible=1 awaitingChoice=0
[DecorumTitle] calling StartGame()
[DecorumTitle] title cleared; asking continue/new
[DecorumEconomy]   restored money=300 items=1 grants=0
[DecorumNarrative] restored 7 scene(s) from the journal (0 unknown)
[DecorumVehicles]  restored owned vehicle=ardent_sports_car
[DecorumNpc]       npc_d30 / npc_smoke / … restored at line 1
```

## 4. Comparison with E173 — the point of the check
| measure | E173 | E194 |
|---|---|---|
| door phase | 176.0 cm | 176.0 cm |
| receiving beat | PASS | PASS |
| scenes after four NPC beats | 3 → 6 | 3 → 6 |
| purchase | ownsKeys=1, money=300 | ownsKeys=1, money=300 |
| reload: money / items | 300 / 1 | 300 / 1 |
| reload: scenes restored | 7 | 7 |
| vehicle, NPC lines | restored | restored |

**Identical.** The world work did not disturb the playable slice.

## 5. Gates on this build (from E192, unchanged since)
```
PREMISES 13/13 · ALL CAST 38/38 · 83/83 · CAST AUDIT 1/35 · SUITE 16/16
```

## 6. Honest limits
- The walkthrough is **scripted**: it drives the pawn and calls interact programmatically. It proves the
  systems and the data flow, not that a human can find their way.
- It exercises **D30's exterior and the street**: the themed interiors are not on its path, so this is not
  evidence that the interiors are reachable on foot — the premises sweep covers doors, not interior navigation.
- `-DecorumNoAutosave` was used, so the save came from the walkthrough's own step.
- One run, one seed; no visual capture this round.

## Files
- evidence log `EVIDENCE_LEDGER.md` (this entry), E173 for the original run
