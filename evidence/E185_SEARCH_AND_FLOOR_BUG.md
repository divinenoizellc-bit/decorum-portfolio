# E185 — The candidate search, and the bug that made Meridian refuse everything — VERIFIED

**Status: VERIFIED. 67 themed pieces across eight venues with ONE residual intersection, and the reason
Meridian House had lost its entire theme was found: the guard was counting the floor.**

## 1. Candidate-offset search
E184's guard refused a piece outright when its designed position was blocked, which emptied rooms. The
tool now tries up to 20 offsets (±70/140/210/280/350 cm along the room's width and depth) and places the
piece at the first legal spot, still enforcing both guards.

Recovery from the strict rule:
```
Copper Veil      2 → 8      (2 pieces shifted to fit)
Sunset Index     4 → 7      (2 shifted)
D30 Casino       8 → 12
The Switchboard  3 → 9
Daymark          6           Ember Court 15     Soundwell 7
```

## 2. The real reason Meridian House was empty
Even with a 350 cm search it placed **zero**. The cause was in the occupancy list itself:
`Venue | <name> | floor` is a 2451 × 2335 cm box at the room's base, so **every piece starting at floor
level intersected it** and was refused. The guard was treating the floor as furniture.

The same mistake existed in the audit — which is why the audit kept disagreeing with the guard between
E183 and E184 (15 "overlaps" that were largely floor contact).

Both now skip `floor`, `plinth`, `ceiling`, `roof` by label. After that:
```
Meridian House bank  placed=3
```

## 3. Final measurement
```
Copper Veil 8 · D30 Casino 12 · Meridian House 3 · Ember Court 15 ·
The Switchboard 9 · Sunset Index 7 · Soundwell 7 · Daymark 6      = 67 pieces
Audit: 0 intersecting in seven venues, 1 in Meridian House
```
From **25 of 66 intersecting** (E183) to **1 of 67**, while keeping three more pieces than the strict rule
allowed.

## 4. Verified
```
PREMISES   13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST   38/38 chapters · 83/83 scenes · PASS
```

## 5. Honest limits
- **One Meridian piece still intersects something** and this round did not identify which actor; it is the
  last known placement defect.
- Composition remains unverified: there is still **no interior screenshot** (the E183 framing problem).
  Pieces are now legal, not necessarily well arranged.
- Floors excluded by label matching — a surface with an unexpected name would be treated as furniture again.
- Still primitives, not furniture art.

## Files
- `Tools/differentiate_venue.py` (candidate search, surface exclusion), `Tools/audit_theme_overlap.py`
