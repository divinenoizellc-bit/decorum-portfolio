# E220 — Steering works, and the car is visible — VERIFIED

**Status: VERIFIED. The two gaps E219 left are closed: the car steers (measured), and a screenshot shows the
Ardent where it claims to be, rather than the mesh being assumed.**

## 1. Steering, measured
```
[DecorumDrive] heading change=98.7 deg (start yaw 0.0)
[DecorumDrive] DRIVE PASS distance=695.3 (min 200.0) exit=1 onFoot=1
```
With `-DecorumDriveSteer`, the harness holds `D` and right-axis input; the car's heading changed **98.7°** while
still travelling, and the run still passes. A second run (windowed) measured **98.8°**.

## 2. The car, seen
Three screenshots, each exposing a real defect:

| shot | what it showed | fix |
|---|---|---|
| `DriveShot_E220.png` | motion-blurred smear, giant teal/yellow shapes | motion blur off for shots |
| `DriveShot2_E220.png` | **camera inside the car body** (interior geometry filling the frame) | seat camera → chase camera |
| `DriveShot3_E220.png` | **a correct chase view of the orange Ardent on the street**, district and HUD visible | — |

The shell mesh's real size is now measured too: `shell SM_SportsCar bounds=471 cm -> scale 0.956`. It was never
oversized — the camera was simply inside it.

## 3. What the final screenshot shows
The car on the road under daylight, storefront and street furniture to the left, parking lines and lamps around,
with the HUD reading `CHAPTER 003 — YOUR NAME ON IT`, its six scenes listed, and `SCENES 0/6` — accurate for a
drive test that does not play the chapter.

## 4. Evidence files
- `requirements/shots/DriveShot_E220.png` — first attempt (blurred)
- `requirements/shots/DriveShot2_E220.png` — camera inside the body
- `requirements/shots/DriveShot3_E220.png` — **correct**

Recording all three matters: the first two are why the third is trustworthy.

## 5. Honest limits
- The car is **kinematic** — no suspension, wheel slip, engine sound or tyre marks.
- `SCENES 0/6` is expected here and shows the drive test does not exercise the chapter.
- The key events are synthetic; nobody has watched a human drive with a real keyboard on a windowed build.
- The chase camera is placed by hand, not collision-aware; it can clip through geometry behind the car.
- Collision quality is unchanged: glancing blocking hits occur while travelling.
- **Chaos vehicle remains broken and deferred**; this is a different implementation of driving.

## Files
- `Source/Decorum/Private/DecorumDrivePawn.cpp` — chase camera, shell auto-fit by measured bounds
- `Source/Decorum/Private/DecorumGameMode.cpp` — steering test, motion blur off for shots
