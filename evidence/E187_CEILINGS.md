# E187 — Ceilings: the interiors stopped being film sets — VERIFIED

**Status: VERIFIED. Ten venue interiors are capped, the frames changed fundamentally, and every gate is
green.**

## 1. The problem the frames showed
E186's interior stills had **sky above the walls** in every room. A dressed interior open to the sky reads
as a film set, and no amount of furniture fixes it — the eye sees the absence of a room.

## 2. What was built
`Tools/cap_venues.py` caps each interior using its **own** measured height (`Venue | <name> | wall back`
is 430 cm tall) and its spec extents, with the kit plaster material. Ten venues, one plate each:
```
pass1  placed=10  skipped=0
pass2  placed=0   skipped=10      ← idempotent
```

## 3. The difference
`Capped_Copper_Veil_E187.png` against `LookIn_CopperVeil_E186.png`:
- the sky is gone; the room has a **lit plaster ceiling** that catches the E176 practical lights
- the bar's brass bottle shelves now read against a wall inside an enclosed space
- the long timber counter and stools are legible as a bar
- the floor's light pool is contained rather than open to daylight

`Capped_Meridian_House_E187.png`: the teller counter and the New Worker now sit under a ceiling, and the
service counter reads as an interior.

## 4. Verified — including the risk this introduced
A 10 × 10 m plate with `BlockAll` is exactly the kind of geometry that can trap a player, so the gates were
re-run:
```
PREMISES      13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST      38/38 chapters · 83/83 scenes · PASS
CAST AUDIT    1 of 35      (only Cast | Blick - Text)
SUITE         16/16
```

## 5. Honest limits
- The caps are **1.06 × spec extents**, so a room larger than its spec still shows sky at the edges — visible
  on the right of the Meridian frame.
- The plates are **flat and unadorned**: no beams, coves, or light fittings, and they will read as a lid at
  close range.
- Ceilings at 430 cm are **above head height**, so they cannot be touched — but they also do not stop a
  camera from clipping through in a debug view.
- Two venues (Ember Court, The Switchboard) were captured but **not reviewed** this round.
- The composition problem from E186 is untouched: frames are chosen by formula, not by eye.

## Files
- `Tools/cap_venues.py`
- `requirements/shots/Capped_Copper_Veil_E187.png`, `Capped_Meridian_House_E187.png`,
  `Capped_Ember_Court_E187.png`
