# E182 — Eight venues now announce what business they are — VERIFIED (placement), looks PARTIAL

**Status: VERIFIED for placement and doors; PARTIAL for appearance. Every themed venue places pieces
through the clearance guard and all 13 entrances still pass.**

## 1. Themes built
Five new sets were added to the guarded tool (bank, cafe, office, records, shop), joining bar and casino:

| theme | pieces (approx) | reads as |
|---|---|---|
| bar | back shelf, bottle rows, counter, stools, pendants | a place to drink |
| casino | felt tables, rails, chips, stools, pendants | a place to gamble |
| bank | teller counter, top, screen, queue posts, safe panel | a place to queue |
| cafe | service counter, menu board, 3 tables, 6 stools | a place to sit |
| office | partition spine, 3 desks, screens, chairs | somewhere to work |
| records | two bins runs, listening counter, deck, poster panel | a record shop |
| shop | 2 display tables with stock, shelf wall, till counter | a store floor |

## 2. Placement, with the guard doing its job
```
Copper Veil      bar      placed=7   refused=4
D30 Casino       casino   placed=14  refused=0
Meridian House   bank     placed=4   refused=2
Ember Court      cafe     placed=15  refused=0
The Switchboard  office   placed=9   refused=1
Sunset Index     records  placed=7   refused=0
Soundwell        records  placed=7   refused=0
Daymark          shop     placed=7   refused=0
```
Eight of ten venues now carry a business identity; **D30** is hand-built already (racks, tables,
counters) and **Street** is an outdoor zone, so both are legitimately unthemed.

## 3. One mistake, caught and fixed in the same round
Daymark was first invoked with `theme=shop` **before `shop` existed** — the tool logged `unknown theme`
and placed nothing. Rather than assume, the output was read, the theme written, and Daymark re-run:
`placed=7`. The inventory above is therefore complete, not hopeful.

## 4. Verified
```
PREMISES   13/13 PASS   (7 + 3 + 3 door slices, 0 failures)   ← with all eight venues themed
```
That is the important number: 50+ new collision objects across eight interiors, and **no doorway broke**,
because clearance is measured from the door actor rather than guessed.

Visual: `Themed8_EmberCourt_E182.png` shows Ember Court's cafe counter and a dark fixture inside, seen
through an open doorway with the "E Open door" prompt.

## 5. Honest limits
- These are **primitives**: boxes and cylinders in kit materials. They differentiate a venue; they are not
  furniture art, and at close range they read as blocks.
- **Composition has not been reviewed inside any room.** Both captures this round look in from outside.
- The guard **removes focal pieces** as well as blocking ones: Meridian House's bank keeps only 4 of 6
  pieces, so its teller line is likely incomplete.
- Velvet Current remains unthemed; D30 and Street are unthemed by design.
- Piece counts differ per venue because refusals are geometry-driven.
- No collision test beyond the doorway sweep: a themed piece could still sit inside a display rack.

## Files
- `Tools/differentiate_venue.py` (bar, casino, bank, cafe, office, records, shop)
- `requirements/shots/Themed8_EmberCourt_E182.png`, `Themed8_MeridianHouse_E182.png`
