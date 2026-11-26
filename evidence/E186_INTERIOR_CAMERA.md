# E186 — An interior camera that works, and two venues seen from inside — VERIFIED

**Status: VERIFIED. `-LookInside` frames a venue's interior predictably, and it exposed two harness bugs
that had been silently faking evidence.**

## 1. What was wrong with every previous "interior" capture
`-LookBack` steps along the frame axis, so it landed outside, against a wall, or inside a fixture. But the
four captures in the first attempt of this round were **the same room at four different hashes** — the
same Copper Veil frame for "Meridian House", "Ember Court" and "The Switchboard". Two causes:

1. **A quoted name with a space does not survive the command line** — `FParse::Value` stops at the first
   space, so `-DecorumLookAtVenue="Meridian House"` parsed as `"Meridian` and matched no zone.
2. **With no match the pawn simply stayed where the save put it** — which was Copper Veil, from the
   previous run's autosave. So each "venue" was photographed at the previous venue's position.

Both are now fixed: `-DecorumLookAtVenue=Meridian_House` maps underscores to spaces and strips quotes, and
capture runs delete the save first.

## 2. The flag
`-LookInside` stands **0.55 × the venue's half-depth** inside the doorway and aims **0.35 × half-depth**
into the room, using the venue's own `hy` from `ambience_zones.json`. Framing is therefore predictable per
venue instead of a per-venue guess.

## 3. Two interiors, seen
- `LookIn_CopperVeil_E186.png` — the bar from inside: **brass bottle-row shelves** along the back wall,
  dark counter units, cylinder stools, the long timber counter, and Luke at the threshold.
- `Real_Meridian_House_E186.png` — the bank from inside: **timber teller counter**, a dark screen unit,
  the partition spine, and a **New Worker** standing at the counter.

The themed pieces are real, are inside their rooms, and are visible from the player's eye line.

## 4. What the frames also show
- The pieces read as **primitives**: floating brass slabs, plain black boxes, freestanding cylinders.
- **Rooms have no ceiling** — sky is visible above the walls in both frames.
- Stools are oversized and unsupported; the bar has no back-bar details beyond the shelves.
- Composition is incidental: the partition column in Meridian stands mid-frame.

## 5. Honest limits
- **Ember Court and The Switchboard were captured but not reviewed** — this round checked two of the four.
- The save-deletion fix means captures no longer inherit a position, but a run with no save may also start
  at the default spawn if the venue lookup fails; that failure mode is silent.
- No gate was re-run: this round changed **camera code only**, no level content. Last verified gates remain
  E185's **13/13** sweep and **38/38 · 83/83** all-cast.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-LookInside`, venue-name mapping
- `requirements/shots/LookIn_CopperVeil_E186.png`, `Real_Meridian_House_E186.png`
