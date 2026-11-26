# E263 — The premises walk had never actually run, and the final Shipping gates

**Status: all six shipping gates pass. One long-standing harness bug fixed.**

## 1. The bug: `-DecorumPremisesWalk` armed and did nothing
The sweep is driven by `AdvanceBlueCurrentWalk`, which the tick only calls **when `bBlueWalk` is set**. The
premises flag armed the door queue and set `WalkModeName` but never set `bBlueWalk`, so the state machine never
advanced — in the editor as well as in Shipping. That is why the earlier Shipping run "armed with 13 doors" and exited
without a single capture.

Proof it now drives, from the editor with a two-door slice:
```
door=Bank_Main_Door_R007 PASS passedOpen=555.8 blockedClosed=-42.1
door=Cafe_Main_Door_R004 PASS passedOpen=448.4 blockedClosed=-42.2
SWEEP COMPLETE: tested=2 passed=2 PREMISES-PASS=YES
```

## 2. Second bug: measuring movement from a wall
The gamepad gate measured forward and stick movement from wherever the player spawned. In one build that spot faced a
wall: `wasd=92.0cm stick=0.0cm` — a working stick reported as broken. The harness now teleports to the open Bank
forecourt and resets the view before each measurement.

## 3. Final Shipping evidence (all from `Decorum-Win64-Shipping.exe`)
```
AllCast    missing=0 chapters=38/38 scenes=83 ALL CAST PASS
Gamepad    title=YES pause=YES jump=90.0cm wasd=211.8cm stick=213.3cm PAD-PASS=YES
NavProbe   nav ready in 0.33s, bounds valid (district extents)
Premises   tested=13 passed=13 PREMISES-PASS=YES
           Bank, Cafe, StationShop, Stone_Workshop, Soundwell, Ember_Court, CopperVeil,
           MeridianHouse, VelvetCurrent, SunsetIndex, Daymark, TheSwitchboard, D30Casino
TalkReload after reload: npc=npc_d30 line=19   (conversation state survived save + reload)
Title      Title_Shot.png captured
```
Each line is a file under `%LOCALAPPDATA%\Decorum\Saved\Harness\` because Shipping is packaged without logging.

## 4. What the sweep measures, honestly
For every door: settle outside, drive into the closed door (`blockedClosed` ≈ −42 cm means the player did **not** pass),
interact to open it, then drive through (`passedOpen` 180–886 cm). A pass therefore means the doorway is genuinely
walkable and the closed door genuinely blocks.

## 5. Limits
- The earlier E195–E198 numbers came from the same state machine, so any claim about `-DecorumPremisesWalk` before
  this fix should be read as unverified; the sweep is verified now, 13/13 in Shipping.
- The title evidence is a screenshot, not an assertion about its content.
- Shipping gates are measured on this machine's D3D12/SM6 path only, without console hardware.

## 6. Objective status
Authored garments (E258), groom hair (E258), face presentation (E261), appearance data (E260), pad-stick proof and the
Shipping gates (E262/E263) are all done and evidenced.
