# E110 — Gamepad support proven by test; packaged build re-verified — VERIFIED

**Status: VERIFIED.** Every player action and axis now has a gamepad binding, asserted by a unit test, and the repackaged build still passes the full content.

## 1. The gap
`Config/DefaultInput.ini` had keyboard and mouse mappings only:
```
Jump=SpaceBar · Run=LeftShift · Interact=E
MoveForward=W/S · MoveRight=D/A · Turn=MouseX · LookUp=MouseY
```
A pad player could not interact at all. `Interact` is the one binding whose absence makes the game unplayable.

## 2. What was added
```
Interact = Gamepad_FaceButton_Left      (keeps E)
Jump     = Gamepad_FaceButton_Bottom    (keeps SpaceBar)
Run      = Gamepad_LeftShoulder         (keeps LeftShift)
MoveForward = Gamepad_LeftY   MoveRight = Gamepad_LeftX
Turn        = Gamepad_RightX  LookUp    = Gamepad_RightY
```

## 3. Proof without a pad
No controller is attached to this machine, so rather than claim a hand test, a new automation test asserts the **registered mappings**:
`Decorum.Input.GamepadBindings` checks that Interact, Jump and Run each have a gamepad key, that MoveForward/MoveRight/Turn/LookUp each have a gamepad axis, and that Interact **keeps** its keyboard binding (support added, nothing removed).

```
SUITE   15/15 · EXIT CODE 0      (14 previous + GamepadBindings)
```

## 4. Packaged build re-verified after the change
Repackage: `Result: Succeeded`, exit code 0 (warm cache ≈ 3 min). Then the packaged exe with `-DecorumAllCastWalk`:
```
[Decorum] Save store ready: …/Packaged/Windows/Decorum/Saved/SaveGames/…
[DecorumAllCast] chapters with scenes=38 complete=38 totalScenes=83
[DecorumAllCast] ALL CAST PASS
Decorum_player.sqlite   32768 B
```

## 5. Honest limit
The test proves the **bindings exist**; it does not prove a physical controller drives the game. That needs hardware in someone's hands.

## 6. M5 status
| Item | Status |
|---|---|
| A1 packaged build | ✅ verified |
| A2 story staging | ✅ verified |
| A3 starts + loads story | ✅ verified |
| A4 save durability | ✅ verified in package |
| A5 no missing assets | ✅ verified |
| A6 crash-free runs | ✅ verified |
| A7 gamepad support | ✅ bindings + test |
| A8 HUD text externalisation | ❌ strings still literals |
| A10 frame-time baseline | ❌ not measured |
| premises sweep inside package | ❌ editor-only so far |
| console certification | ⛔ blocked (no dev kits/SDKs) |

## Files
- `Config/DefaultInput.ini` — gamepad actions and axes
- `Source/DecorumEditorTools/Private/Tests/DecorumInputTest.cpp` — `Decorum.Input.GamepadBindings`
- `Source/DecorumEditorTools/DecorumEditorTools.Build.cs` — `InputCore` dependency
