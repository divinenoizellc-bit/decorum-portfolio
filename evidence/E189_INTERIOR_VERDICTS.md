# E189 — All eight interiors photographed; seven reviewed; the verdict is mixed — VERIFIED (review)

**Status: VERIFIED as a review. Three venues read as their business, two are half-blocked, one is unreadable,
and one was captured but not examined.**

## 1. The captures
All eight themed venues were shot from inside on the fixed (bounded-ceiling) build, distinct hashes each:
`Sweep8_<venue>_E189.png` × 8.

## 2. Verdicts

| venue | theme | verdict | what the frame shows |
|---|---|---|---|
| **Daymark** | shop | **PASS** | two timber display tables with pale stock on top, dark shelf wall, red display, ceiling — the best composition of the set |
| **Copper Veil** | bar | **PASS** | brass bottle-row shelves on the wall, dark counter units, stools, long timber counter |
| **Meridian House** | bank | **PASS** | timber teller counter, dark screen unit, partition spine, a New Worker at the counter |
| **Ember Court** | cafe | **PARTIAL** | menu board, timber counters, stools all present — but an NPC stands dead-centre and covers the room |
| **The Switchboard** | office | **PARTIAL** | desks and the partition visible, but a wall edge blocks ~40% of the frame |
| **Sunset Index** | records | **WEAK** | timber counter reads, but the poster panel renders as a **floating dark slab** on the wall and the record bins are not legible |
| **Soundwell** | records | **FAIL** | the camera is pressed against an NPC; the theme cannot be seen at all |
| **D30 Casino** | casino | *not reviewed* | captured, not examined this round |

## 3. Two systematic faults the review exposes
1. **The camera lands inside people and walls.** Two of seven frames are blocked by an NPC or a wall edge. The
   `-LookInside` point is geometric and knows nothing about who is standing there.
2. **Free-floating primitives read as errors.** The poster panel and the brass bottle shelves hang with no
   visible support, and at room distance they look like misplaced geometry rather than fittings.

Both are fixable without touching the venues: an NPC-aware stand point, and either brackets on the wall pieces
or removal of the ones that hang in space.

## 4. What this round did *not* change
No level content changed: captures only. Gates therefore stand from E188 — premises **13/13**, all-cast
**38/38 · 83/83**.

## 5. Honest limits
- **D30 Casino was not reviewed**; the casino theme's interior look is still unverified.
- "PASS" here means *the furniture of the business is visible and reads*; it does not mean the room is well
  composed, well proportioned, or ready to ship.
- All frames are one angle from one point, chosen by formula.
- The verdicts are my judgement from single stills, not a playtest.

## Files
- `requirements/shots/Sweep8_*_E189.png` (8 captures)
