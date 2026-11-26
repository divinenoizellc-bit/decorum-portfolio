# E28 — Stone Auto lot-bay access + First Keys at the workshop — **VERIFIED**

**Status: VERIFIED** — the Stone workshop frontage is reachable, the keys are bought there, and the sealed reception is documented with evidence.

## The finding
Four separate scans now measure the Stone block:
1. **Reception approaches** (8 directions, 1,800 cm): **all blocked** — `SM_Wayne_masonry` at **distance 0** on the two main axes: the authored Stone reception fits **inside the Wayne block's walls**. The bay probes also hit the reception joinery itself at distance 0.
2. **Lift-bay approaches** (8 directions, 1,500 cm): **clear on 45/90/135/225/270/315**; blocked only at 0° (`SM_Wayne_masonry`, 36 cm) and 180° (346 cm).

**Conclusion:** the workshop interior is sealed by another block's masonry; the **lot-side bay frontage is open** — and that is where SCN_003_06 belongs (the keys are handed over at the lot).

## What was placed
`Stone Auto | sales counter (lot bay)` — tag `DECORUM_STONE_VENDOR_R003` — at world (−23540.7, −3556.9, −164.1), 500 cm out from the lift frame along the clear 90° direction. It is preferred by the interaction beat ahead of the earlier lot counter.

## Proof — full slice loop, fresh save
```
RECEIVING BEAT PASS   (interact=1 signed=1 countsMatch=1 doorPhasePassed=1)
NPC BEAT PASS         (talked=1 lines 0→1 metRecorded=1)
[DecorumEconomy] purchased dunley_keys for 200; money now 300.
[DecorumVendor] Stone_Auto_Sales: item=dunley_keys price=200 purchased=1 money=300
PURCHASE BEAT PASS
```
The purchase now happens at the workshop bay — Stone Auto is an address the player can use.

## Honest limits
- **The workshop interior cannot be entered**: the reception is inside Wayne's masonry. Playing scenes 04/05 inside the workshop needs an entrance cut through that wall (content work), or relocating the workshop shell.
- The keys beat uses the **bay counter**, not the reception; the interior counter (`R002`) remains sealed and out of play.
- Three vendor actors now exist in the world (R001 lot, R002 reception, R003 bay) — the earlier two are content debt that cannot be deleted from a headless editor.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — Stone reception + lift-bay scans, vendor preference
- `Tools/place_stone_vendor_r003.py`, `requirements\_stone_vendor_r003.json`
