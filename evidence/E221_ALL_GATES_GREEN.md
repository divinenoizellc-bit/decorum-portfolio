# E221 — Five gates green on one build; vehicle capability closed — VERIFIED

**Status: VERIFIED. Every gate this project maintains passes on the current build, including the new drive gate.
The vehicle task is closed as a capability, with its limits recorded rather than hidden.**

## 1. The five gates, same build
```
PREMISES      sweep: PASS=13 FAIL=0
ALL CAST      chapters=38 complete=38 totalScenes=83 · ALL CAST PASS
CAST AUDIT    tested=35 buried=1 of 35
DRIVE         heading change=98.8 deg · DRIVE PASS distance=695.3 (min 200.0) exit=1 onFoot=1
SUITE         success=17 fail=0
```
Run back-to-back on one packaged build and one editor binary, after the drive pawn changed `ADecorumCar`'s spawn
path — which is exactly the kind of change that broke this project before (E203).

## 2. What "vehicles as gameplay" means now
Closed as a **capability**, not as a physics feature:
- the player can own the car (chapter 003 key purchase),
- get in, drive it (695 cm, steer 98.8°),
- get out and keep their feet,
- and do all of that again after a reload (E219).

**What it is not:** a Chaos vehicle. That path could not engage a gear across five rounds of measurement and is
documented as deferred. The kinematic pawn is the shipped implementation of driving; the physics version would be
a later upgrade, not a fix to this one.

## 3. Remaining M3 items
From `M1_M2_EVIDENCE_REPORT.md`, the outstanding systems are:
- **day/time** — no clock cycle exists
- **economy depth** — repayment/interest are not modelled
- **branching scenes** for later chapters
- **audio**
- **the art pass** (venues are themed but not dressed to ship quality)
- vehicles **beyond** driving: the Chaos upgrade, collisions, sound

## 4. Honest limits of this evidence
- All five gates are log-based except the drive screenshot (E220).
- The `CAST AUDIT` number is unchanged at 1 of 35 buried — it measures a known visual issue, not a regression.
- Passing gates says nothing about whether the game is fun.
- The 695 cm / 98.8° figures come from one spawn point and one route, not a tour of the district.

## Files
- Gates: as listed; screenshots in `requirements/shots/DriveShot3_E220.png`
