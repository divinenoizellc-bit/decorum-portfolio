# E196 — Interior reachability: three harnesses, all invalid; the question is still open — PARTIAL

**Status: PARTIAL. I could not measure interior reachability this round. Three methods failed, each proved
invalid by a control, and the fallback measurement cannot answer the question.**

## 1. Attempt 2 — movement input
Rewrote `-InsideDrive` to use `AddMovementInput` (the call the premises walk uses successfully) instead of
teleport offsets:
```
Copper Veil STALLED at 42 · D30 Casino 42 · Meridian House 42 · Ember Court 0
The Switchboard 42 · Sunset Index 42 · Soundwell 0 · Daymark 43     (of 420 cm)
```
That looked like a finding — until the **controls**:
```
D30 (hand-built shop, walked through by the walkthrough)   STALLED at 0
Street (open road)                                        STALLED at 0
```
A hand-built shop and an open road both "stall", so the measurement is not about reachability.

## 2. Attempt 3 — start the game first
Hypothesis: the title screen blocks input. Added `StartGame()` before the drive. Re-ran:
```
D30 STALLED at 0 · Street STALLED at 0 · Copper Veil 42 · Ember Court 0 · Soundwell 0
```
Controls still fail. The hypothesis was wrong, or at least not the whole cause.

## 3. The fallback, and why it also cannot answer
The static zone scan (proven for doorways) samples capsule overlaps. Run over the eight interiors:
```
Copper Veil 6 clear points · D30 Casino 3 · Meridian House 4 · Ember Court 4
The Switchboard 5 · Sunset Index 7 · Soundwell 5 · Daymark 6       (of 25 sampled)
```
Those numbers are **not a reachability metric**: the scan samples the venue's *spec* footprint, which is
larger than some rooms, so points fall in walls and street and count as blocked. 3–7 of 25 cannot be read as
"this room is 20 % walkable".

## 4. What this round establishes
- **Interior reachability is still unverified.** Two harness attempts and one fallback yielded no usable answer.
- The controls (hand-built D30, open Street) are what exposed every failure. **A control saved me from
  reporting eight false positives** — the 42 cm "stalls" would have looked like a real defect.
- The zone-scan numbers must not be quoted as evidence about the rooms.

## 5. The method that should work next
A **static corridor scan**: walk sample points from the door threshold toward the room centre and test each
with the same capsule-overlap query the zone scan uses — no movement, no input, no title state. That is the
proven machinery applied along a line instead of a grid, and it answers exactly "is there a clear standing
path from the door into the room".

## 6. Also outstanding
The interior stand point was changed 0.55 → 0.78 × half-depth in E195 on a wrong inference and **has not been
reverted**; interior photos taken from it differ from E193's. No level content changed this round — test code
only — so the gates stand from E192: **13/13 · 38/38 · 83/83 · 1/35 · 16/16**.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-InsideDrive` (movement-input version), StartGame hook
