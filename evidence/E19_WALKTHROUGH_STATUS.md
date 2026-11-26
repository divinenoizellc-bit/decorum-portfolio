# E19 — Slice walk-through — **PASS**

**Status: PASS** (2026-11-22). The full loop works in the live game.

## The proven sequence
Run: `-game -DecorumWalkthrough` (self-driven).

| Step | Evidence | Result |
|---|---|---|
| Spawn outside the door | pawn at (−22,061.6, 746.9), door at (−22,308.7, 785.3), `closed=1` | start outside |
| Walk into the closed door | `passed=-42.0 cm`, `doorOpen=0` | ✅ blocked |
| Interact | `Interact result=1 doorOpen=1` | ✅ opened |
| Probe after opening | `probe sweep: clear` | ✅ path clear |
| Walk through | passed: 113.4 → 303.4 → 493.4 → 598.9 → **780.9 cm** | ✅ entered |
| Verdict | `PASS (blocked_closed=1 entered_open=1)` | **PASS** |

## What made it pass (each step evidenced)
1. **Doorway located by scan, not guesswork.** A capsule sweep across all four walls at 10 cm steps found: FRONT blocked across the entire storefront (263/271 positions); **REAR clear span at local x −110…−10** (a ~1 m service opening); the other clear spans were open building corners, not doors.
2. **Door relocated** from the front glazing (which has no opening) to the rear service entrance: local (−60, 1850, 0), `DoorId = D30_Ice_Service_Entrance`.
3. **Walk-through re-aimed** to enter along the venue's local −Y (through the rear doorway).
4. **Venue collision repaired** beforehand: 66 meshes across all 12 D30 folders switched to exact triangle collision (`CTF_USE_COMPLEX_AS_SIMPLE`) — the venue previously had zero collision.

## Content defects the scan also documented
- The front glazing has **no modeled doorway** — the storefront is a sealed curtain wall.
- The building's **rear corners are open** (walls do not meet) — approximately x ±1140…1350 and y 1840…2050. Must be closed before shipping.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — walk-through + 4-wall scan modes
- `Tools/place_d30_door.py` — rear door placement
- `Tools/set_all_d30_collision.py` — venue collision repair
- Evidence: this document + live game log
