# E191 — The floating poster is gone; a sharper defect replaced it — VERIFIED (fix) + NEW FINDING

**Status: VERIFIED that the poster panel fix worked. It also exposed a general class of defect that the
guards created: orphaned pieces.**

## 1. The fix
The poster panel in the records theme hung at a guessed offset and rendered as a slab floating in mid-air in
**both** records venues. Rather than guess again at a wall offset, the piece was **dropped** from the theme,
and the tool now carries the reason in place so it is not restored by accident.

Re-placed: `Soundwell/records placed=6`, `Sunset Index/records placed=6` — one fewer piece each, by design.

## 2. Confirmed gone
`Fixed_Sunset_Index_E191.png` and `Fixed_Soundwell_E191.png` show the records interiors **without** the
floating slab. The defect E189 diagnosed and E190 re-diagnosed is closed.

## 3. The sharper defect it exposed
With a clean look at two more rooms, two **orphaned** pieces are visible:
- **Sunset Index**: the brass "deck" sits **8 cm above** the listening counter — a bar hanging in space.
- **The Switchboard**: a **monitor floats on the wall** with no desk beneath it.

Both have the same cause and it is the guards' fault: the **support piece was refused** (by the doorway or
occupancy guard, or moved by the candidate search) while the **dependent piece was kept at its designed
height**. The theme places a screen at `desk + 28 cm`; when the desk is refused, the screen is placed anyway.

That means my own safety rules are *creating* floating objects — a general problem, not two unlucky pieces.

## 4. What the fix has to be
Placement needs **dependency**: a piece that sits on another either moves with it, is refused with it, or is
re-anchored to the support's final position. The tool currently has no notion of one piece resting on another.

## 5. Verified
```
PREMISES      13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST      38/38 chapters · 83/83 scenes · PASS
CAST AUDIT    1 of 35      (only Cast | Blick - Text)
```

## 6. Honest limits
- **Soundwell's frame still does not show its theme** — at lateral −220 the camera stands at the shop mouth
  looking out at the street and the NPC crowd; the counter is at the frame edge. A different lateral and a
  deeper stand point are needed before that venue can be judged.
- The orphan defect is **diagnosed, not fixed**: two are visible now and others may exist wherever a support
  was refused.
- Only three venues were re-shot this round; the other five still carry E189/E190 verdicts.
- All frames remain one angle, chosen by hand.

## Files
- `Tools/differentiate_venue.py` (poster dropped, with the reason recorded)
- `requirements/shots/Fixed_Sunset_Index_E191.png`, `Fixed_Soundwell_E191.png`,
  `Fixed_The_Switchboard_E191.png`
