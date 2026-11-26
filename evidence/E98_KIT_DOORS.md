# E98 — Kit venues got doors; the sweep tripled and a regression was caught and fixed — VERIFIED

**Status: VERIFIED.** The five kit venues are now real premises with entrance-gated doors: **sweep 11/11**. Three defects surfaced and were fixed along the way, including a slice regression I found before committing.

## 1. Doors on the kit
`build_venues.py` now spawns a `DecorumDoor` in each venue's front opening with id `<Venue>_Main_Door_R001`; the five ids were added to the standing premises sweep.
```
Bank · Cafe · Station · Workshop · Soundwell · Ember Court · Copper Veil · Meridian House ·
Velvet Current · Sunset Index · Daymark      → 11/11 PASS
```

## 2. Three defects, each found by a gate
**(a) An NPC stood 30 cm from Copper Veil's door** and took the sweep's interaction candidate:
`candidates … DecorumNpc dist=30` → the door never opened on the first attempt. Fix: cast stands back from the entrance (`half_d * 0.45`), and later D30's cast was pushed to the rear (`0.85`) because the M2 walkthrough uses fixed stations there.

**(b) Meridian House sat 68 cm above its ground** (`SM_BlueSite_Ground atZ=-388.1` vs floor −319.1), so the player dropped at the threshold and could not step through. Fix: every kit venue gets a **plinth** slab whose top is flush with the floor, extending over the approach.

**(c) NPC bodies blocked the player.** Setting NPC parts to `NoCollision` fixed the doorway blocking — and immediately **regressed the walkthrough from 6/6 beats to 4/6**: the harness drives at an NPC for 1.2 s and, with nothing solid to stop it, passed straight through, ending 3 cm away with a facing of 0.68 (below the interaction threshold). Fix: the harness now takes an explicit **200 cm standoff** and faces the target before speaking.
```
before:  RECEIVING PASS · NPC PASS · NPC FAIL(3 cm, facing 0.68) · NPC PASS · NPC PASS · PURCHASE FAIL
after:   RECEIVING PASS · NPC ×4 PASS · PURCHASE PASS        → 6/6
```

## 3. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   11/11 PASS
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
```

## 4. Remaining
- Kit rooms share one look (no per-venue identity, signage or palette).
- The kit venues' interiors are sparse: counter, table, two lights.
- Cast removal still leaves duplicates (this round removed **52** stale "Cast |" actors).

## Files
- `Tools/build_venues.py` (doors + plinths), `Tools/place_casting.py` (rear placement)
- `Source/Decorum/Private/DecorumNpc.cpp` (non-solid NPCs)
- `Source/Decorum/Private/DecorumGameMode.cpp` (11-door sweep, harness standoff)
