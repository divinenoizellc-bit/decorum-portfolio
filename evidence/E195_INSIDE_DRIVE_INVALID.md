# E195 — Interior reachability harness built, first result INVALID — PARTIAL

**Status: PARTIAL, and the honest headline is that the measurement does not work. It reports what my test
method does wrong, not what the rooms do.**

## 1. Why the check was wanted
The premises sweep proves a **doorway opens**. Nothing proved that a player can then cross a themed room — and
the last fourteen rounds put ~65 collision pieces inside those rooms. A room can look right and be impassable.

## 2. What was built
`-InsideDrive=<cm>`: stand at the interior point, aim into the room, then move the pawn forward with sweeping
offsets and report how far it actually travelled. Blocked movement logs `BLOCKED at X of Y`.

## 3. The result, and why it means nothing
```
Copper Veil      BLOCKED at 0 of 420 cm
D30 Casino       BLOCKED at 0 of 420 cm
Meridian House   BLOCKED at 0 of 420 cm
Ember Court      BLOCKED at 0 of 420 cm
The Switchboard  BLOCKED at 0 of 420 cm
Sunset Index     BLOCKED at 0 of 420 cm
Soundwell        moved 420 of 420 cm
Daymark          BLOCKED at 0 of 420 cm
```
**Zero movement in seven of eight** is not a plausible finding about seven different rooms. It is a symptom of
the method: the pawn is a `Character` with a `CharacterMovementComponent`, and `AddActorWorldOffset` on a
character is fought by the movement component, which snaps it back — so the measured delta is ~0. Soundwell's
full 420 cm is the exception that proves the rule: something about that spawn let the offset stick.

**I therefore retract the inference in the first attempt of this round** that these seven stand points were
"inside geometry". The camera work from E186–E193 stands; this test found nothing about the rooms.

## 4. What the correct method is
Drive the pawn the way the **premises walk already does** — it moves the character successfully over 13 doors
and 176 cm past each threshold. That code path exists and works; the new harness should reuse it
(controller input / velocity) instead of teleport offsets, and only then can "can the player cross the room"
be measured.

## 5. Gates
Only camera and test code changed; no level content. Gates stand from E192:
**13/13 · 38/38 · 83/83 · 1/35 · 16/16**.

## 6. Honest limits
- The reachability question **is still unanswered** — the harness that was supposed to answer it is invalid.
- One round was spent building a measurement that returned its own artefact; that is recorded rather than
  dressed up as a finding.
- The stand-point change made this round (0.55 → 0.78 × half-depth) was made on a wrong inference. It does not
  alter level content, but interior photos taken from it will differ slightly from E193's and should be
  re-taken before the next review.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-InsideDrive`, stand-point change
