# E22 — Chunk 003 receiving loop (SCN_003_01→03)

**Status: VERIFIED** — the discrepancy/recount/sign loop runs end to end, and survives a reload.

## The loop (matching the screenplay canon)
1. **SCN_003_01** — the shipment is at the dock; the manifest says 12, the delivery is short (11).
2. **SCN_003_02** — signing is refused while the count does not match.
3. **Recount** — the crate interaction corrects the count to the manifest total and records the correction durably.
4. **Sign** — the desk then accepts the signature and records it durably.

## Proof — fresh save (database deleted)
```
chosen=DecorumDoor at 87 cm               → door opened, entered
[DecorumRestore] signature=0 recount=0    → shipment arrived short: manifest=12 delivered=11
chosen=DecorumCountStation at 144 cm      → Recount: interact=1 countsMatch=1
[Decorum] Count corrected: manifest=12 delivered was 11, now 12
chosen=DecorumReceivingStation at 135 cm  → [Decorum] Receiving manifest signed (count=12)
Receiving beat: interact=1 signed=1 countsMatch=1 doorPhasePassed=1
RECEIVING BEAT PASS
```

## Proof — reload (same save, new process)
```
[DecorumRestore] signature=1 recount=1 revision=2
[Decorum] Receiving manifest at D30_Receiving_Desk restored as signed.
Receiving beat: interact=0 signed=1 countsMatch=1 doorPhasePassed=1
RECEIVING BEAT PASS
```
Both durable commands (recount + signature) came back; **nothing was re-applied**.

## Unit tests
```
Decorum.Receiving.CountCorrection → Result={Success}
Decorum.Receiving.ManifestSign     → Result={Success}
EXIT CODE: 0
```
CountCorrection asserts: discrepancy → refuses sign · crate corrects · counts match · crate has nothing further to fix · desk then signs.

## Design change forced by evidence
The interaction verb previously searched by collision overlap, which **could not see the crate** (it sat below eye level). Rewritten to search interactables **by class**, require line of sight, and pick the **nearest looked-at** candidate within 350 cm — so the door beats the desk behind it, and the crate beats the desk beyond it.

## Known layout debt (documented, not hidden)
- The shipment crate sits on the doorway axis (~130 cm inside), so a straight walk stops at 56 cm past the door plane. The harness proves entry (56 cm) and the loop works, but **the crate must move off the axis** before this reads as a clean walk-through.
- The editor could not stream that cell headlessly to move it; the fix needs either a streamed editor session or a map edit.

## Files
- `Source/Decorum/Public/DecorumCountStation.h`, `Private/DecorumCountStation.cpp`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — class-based nearest-interactable verb
- `Source/Decorum/Private/DecorumGameMode.cpp` — recount phase + restore of both commands
- `Tools/place_d30_count_station.py`, tests `DecorumCountingTest.cpp`
