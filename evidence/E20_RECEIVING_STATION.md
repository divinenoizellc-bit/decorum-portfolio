# E20 — Receiving station (first chunk 003 beat)

**Status: FULLY VERIFIED (E20 + E20b). The in-game beat runs end to end.**

## E20b — in-game beat: PASS (one run, self-driven)
```
chosen=DecorumDoor            → Interact result=1 doorOpen=1
Door phase: passed=176.0 cm   → station found=1
chosen=DecorumReceivingStation → interact=1 signed=1 countsMatch=1 doorPhasePassed=1
RECEIVING BEAT PASS
```
The verdict requires **doorPhasePassed=1 AND signed=1 in the same run**, so a stray/leaked signed state cannot fake it.

## Two real bugs the honest verdict caught (both fixed)
1. **Interaction worked through walls** — the verb scored candidates by direction only, so the manifest desk *inside* the venue was selected from *outside* the closed door. Fixed: every candidate must pass a line-of-sight trace to the reference point.
2. **The beat's verdict accepted leaked state** — it passed on `signed=1` even though the door phase had failed. Fixed: the verdict now requires the door phase to have passed in the same run.
3. **Scoring bug:** the door's score was 0.26 (below threshold) because scoring used the actor pivot (the hinge, offset 110 cm sideways). Fixed: score against the actual hit point / bounds centre. Door now scores correctly and is chosen ahead of the distant desk.

## The mechanic
`ADecorumReceivingStation` (`Source/Decorum/Public/DecorumReceivingStation.h`):
- **Interact** compares `ManifestCount` vs `DeliveredCount`.
  - mismatch → refuses to sign, logs the discrepancy (the chunk 003 "get Smoke" path)
  - match → signs, and the signature is recorded **durably through `UDecorumCoreSubsystem::Execute`** with an idempotent command id (`recv:<station>:sign:<count>`)
- Signed state is inspectable; a second interaction cannot double-sign.

## Proof — logic (automation test)
```
Found 1 automation test: Decorum.Receiving.ManifestSign
Test Completed. Result={Success}
**** TEST COMPLETE. EXIT CODE: 0 ****
```
Assertions: counts differ → cannot sign · station stays unsigned · corrected counts match · matching manifest signs · station is signed · already-signed cannot sign again.

## Proof — placement
- Station `D30 Ice | receiving manifest desk`, `StationId = D30_Receiving_Desk`, 12/12 counts.
- Placed at local (−60, 1600, 45) → world (−22,555.7, 823.7, −274.1), 250 cm inside the rear service door.
- **Persisted:** label `D30 Ice | receiving manifest desk` found in the new external-actor package (`NVMKPOMX6ZUQHLLEQXNYH6.uasset`); external-actor count 881 → 884.
- Raw: `requirements\_d30_receiving.json`.

## Honest observations
1. **Stale door actor:** the registry shows **2 `DecorumDoor` actors** — the original front door was never removed when the door moved to the rear, because its cell was not streamed during the placement pass (`removed previous -> 0`). It sits inside the sealed glazing and is harmless for play, but must be cleaned up. Cleanup method: stream/load that cell or remove by tag with a targeted cell approach.
2. **In-game beat not yet proven:** the walk-through (E19) proves reaching the venue interior; it does not yet walk to the desk and sign. Next: extend the walkthrough — after entering, approach the station, call `TryInteract`, and assert the station reports signed.

## Next
Remaining slice work: storefront doorway, stale door cleanup, the other seven premises, chunk 003 remaining scenes, First Keys purchase, in-slice save/reload.
