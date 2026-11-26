# E17 — Interaction door + access rules (M2)

**Status: FULLY VERIFIED (E17 + E17b).** The player can now open doors with the interact verb.

## 1. The door class (gameplay code)
`ADecorumDoor` (`Source/Decorum/Public/DecorumDoor.h`):
- **Access rules:** `Public` (anyone), `StaffOnly` (requires the user pawn to carry `Decorum.Staff`), `Locked` (refuses everyone).
- **State:** `IsOpen()` is inspectable; `Interact(User)` toggles and returns whether the state changed.
- **Stable identity:** `DoorId` for saves and story references.
- **Physics:** a panel that swings on its hinge plus a blocker box that blocks the capsule while closed and disables on open.

## 2. Proof — access rules (automation test)
```
Found 1 automation test: Decorum.Interaction.DoorAccess
Test Started.   Name={DoorAccess}
Test Completed. Result={Success}
**** TEST COMPLETE. EXIT CODE: 0 ****
```
Assertions proven: public allows an anonymous user · door starts closed · public interact opens · interact closes · staff door refuses an untagged pawn and stays closed · adding `Decorum.Staff` grants access · staff interact opens · locked door refuses even staff.

## 3. Proof — placement in the world
- Door placed at the D30 floor-route entrance: local (−600, 0, 0) → world (−24,053.7, 1,603.3, −319.1), yaw −8.842° (building yaw + 90 to span the doorway).
- Label: `D30 Ice | entrance door (main)`; `DoorId = D30_Ice_Entrance_Main`; access `Public`.
- **Persisted proof:** external-actor packages 880 → **881**; the new package (`XMNINZRHW3B2EDM493STT2.uasset`) contains the door label, read from its bytes.
- Raw: `requirements\_d30_doors.json`.

## 4. E17b — player-facing interact verb: VERIFIED
- **Input:** `Interact` mapped to **E** (`Config/DefaultInput.ini`), bound in `ADecorumPlayerCharacter` (via a `void()` wrapper — `BindAction` cannot take a bool-returning method).
- **Mechanic:** eye-level forward trace (300 cm) for `ADecorumDoor`, plus a 250 cm sphere reach centered 150 cm ahead for doorway-adjacent hits.
- **Proof:** automation `Decorum.Interaction.InteractVerb` → `Result={Success}`; `Decorum.Interaction.DoorAccess` → `Result={Success}`; `**** TEST COMPLETE. EXIT CODE: 0 ****`.
  - door in front opens · far door (900 cm) untouched · second interact closes · door starts closed.
- **Bug the test caught and fixed:** an open door was unfindable (blocker collision fully disabled → second interact hit nothing). Fixed: open doors keep query-only visibility collision (findable) while ignoring all physical channels (walk-through). Closed doors remain solid to every channel.

## 5. Everything E17 proves
| Claim | Evidence |
|---|---|
| Access rules enforced | automation: public/staff/locked all asserted |
| Door exists in the world at D30 | +1 external actor package; label in package bytes |
| Player can open/close by input | automation: interact verb opens and closes; distant door untouched |
