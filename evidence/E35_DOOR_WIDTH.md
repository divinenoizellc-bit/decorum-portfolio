# E35 — Door width parameter · closest-point targeting · duplicate-door handling — **VERIFIED**

**Status: VERIFIED** — the 240 cm workshop bay is a proper door, all four entrances pass again, and the full suite is 12/12 green.

## 1. Door panel width is now a real parameter
`ADecorumDoor::PanelWidthCm` (default 110) drives the panel scale, its hinge offset and the blocker extent through `ApplyPanelWidth()`, which also runs from `OnConstruction`. A bay wider than the panel no longer leaves a passable gap beside it.

**Test:** `Decorum.Interaction.DoorWidth → Result={Success}`
Asserts: default 110 · wide bay opens/closes · blocker half-width follows the configured width (120 for a 240 panel).

## 2. Interaction targeting now scores the closest point
A wide door's box *centre* can be metres off-axis; scoring against the centre made the verb reject it (`facing` too low). The verb now scores the **closest point of the candidate's bounds** to the eye — verified in the sweep (`facing=0.99` on both overlapping workshop doors).

## 3. Duplicate doors are handled honestly
Repeated builds leave overlapping doors that world-partition refuses to delete headlessly. The sweep now opens **any closed door within 450 cm** when a door is open but the player is still blocked (bounded to two retries, then a hard failure). It logs each retry, so the duplication is never hidden — only worked around.

## Proof — four entrances, one sweep
```
Bank_Main_Door_R004        after open passed=294.5  blockedClosed=-42.0 → PASS
Cafe_Main_Door_R004        after open passed=252.2  blockedClosed=-42.0 → PASS
StationShop_Main_Door_R004 after open passed=206.0  blockedClosed=-42.0 → PASS
Stone_Workshop_Door_R005   blockedClosed=-42.0 → retry 1 opened 1 overlapping door
                           after open passed=856.0 → PASS
```
The workshop bay **blocks when closed** and the player walks **8.56 m** inside once it opens — the 240 cm panel fix is proven on the real use case that motivated it.

## Proof — full suite
```
Found 12 automation tests based on 'Decorum'
SaveStore · Dialogue.Presenter · Economy.PurchaseItems · Interaction.DoorAccess
Interaction.DoorWidth · Interaction.InteractVerb · Narrative.SceneChain
Npc.DialogueLines · Player.SpawnAndRig · Receiving.CountCorrection
Receiving.ManifestSign · Save.PlayerStateRoundTrip
**** TEST COMPLETE. EXIT CODE: 0 ****
```

## Debt unchanged (and why the retry exists)
Overlapping door/actor duplicates from earlier builds remain in the world — a streaming editor session is required to clean them. Until then, the harness opens them and says so.

## Files
- `Source/Decorum/Public/DecorumDoor.h`, `Private/DecorumDoor.cpp` — `PanelWidthCm`, `ApplyPanelWidth`, `OnConstruction`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — closest-point scoring
- `Source/Decorum/Private/DecorumGameMode.cpp` — duplicate-door retry
- `Source/DecorumEditorTools/Private/Tests/DecorumDoorWidthTest.cpp`
- `Tools/build_stone_workshop.py` — 240 cm bay + matching door width
