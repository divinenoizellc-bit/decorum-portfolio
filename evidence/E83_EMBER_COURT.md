# E83 — EMBER COURT built and enterable — VERIFIED

**Status: VERIFIED.** The screenplay's meeting venue (chapters 017–038) now exists and is part of the standing premises gate.

## 1. Why Ember Court
The screenplay's 84 `set` lines show **EMBER COURT** as the meeting room for chapters 017 through 038 — more scenes than any venue except Jabari's apartment. It did not exist in the level.

## 2. What was built
`Tools/build_ember_court.py` — a 14 m × 10 m × 4.5 m venue on Block B's west end (local pad −4600, −2000):
- shell: floor, ceiling, 24 cm walls, front split around a 110 cm door slot
- **composed frontage**: split masonry bulkhead, two glazed bays, four piers, charcoal sign band with lit `EMBER COURT` sign
- interior: 7.2 m meeting table, four chairs
- **door `Ember_Court_Main_Door_R001`** with `panel_width_cm` 110
- 22 pieces, saved

## 3. A real bug the sweep caught
The first build failed:
```
PREMISES ENTRANCE FAIL (Ember_Court_Main_Door_R001)
standing on: … mesh=SM_D30_Road_C008 atZ=-427.1
settled at … Z=-332.98          (door floor is −319.10)
```
The lot's ground sits **~10 m below the frame floor**, so the sweep pawn fell under the building and could never reach the door. Fix: a **plinth slab** (1800 × 2400 × 140 cm) under the footprint and the approach, top flush with the venue floor. Sweep then passed.

## 4. Proof
```
PREMISES ENTRANCE PASS (Bank_Main_Door_R007)
PREMISES ENTRANCE PASS (Cafe_Main_Door_R004)
PREMISES ENTRANCE PASS (StationShop_Main_Door_R007)
PREMISES ENTRANCE PASS (Stone_Workshop_Door_R007)
PREMISES ENTRANCE PASS (Soundwell_Main_Door_R001)
PREMISES ENTRANCE PASS (Ember_Court_Main_Door_R001)   ← new, 6/6
```
`requirements/shots/Ember_Court2.png` — masonry frontage, glazed bays, `EMBER COURT` sign band, door, plinth apron.

## 5. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   6/6 PASS
SLICE   6 beats PASS
```

## 6. Remaining
- **No cast inside Ember Court yet** — Preme, Corey, Los, Tone, Lifted and Straight Lace all have scenes there (chapters 017–038).
- The plinth reads as a large dark apron; it wants paving material/kerb treatment.
- Interior lighting is two rectangles plus two washes, not venue-specific.

## Files
- `Tools/build_ember_court.py`, `requirements/_ember_court.json`
- `Source/Decorum/Private/DecorumGameMode.cpp` — sweep entry + view 19
- Shot: `requirements/shots/Ember_Court2.png`
