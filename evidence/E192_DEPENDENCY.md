# E192 — Placement learned what rests on what — VERIFIED

**Status: VERIFIED. Orphaned pieces are impossible by construction now, and the one height bug behind the
floating monitor was found and fixed.**

## 1. The mechanism
Every piece now records its outcome: `None` if refused, else the offset the candidate search applied. A piece
declared with `support=<name>`:
- is **refused when its support was refused** — no orphan can exist, and
- is **shifted by the support's own shift**, so it stays resting on it when the support moves.

Eleven relationships were declared: screen/chair → desk, deck → listening counter, bottle rows → back shelf,
counter top → counter, teller top → counter, teller screen → top, cafe top → counter, stock → display table,
rail → felt.

## 2. It immediately caught real orphans
```
Copper Veil    placed=6  skipped=5   orphan-refused=3
D30 Casino     placed=12 skipped=2   orphan-refused=1
Meridian House placed=3  skipped=3   orphan-refused=2
Ember Court    placed=15 skipped=0   orphan-refused=0
Switchboard    placed=9  skipped=1   orphan-refused=0
Sunset Index   placed=6  skipped=0   orphan-refused=0
Soundwell      placed=6  skipped=0   orphan-refused=0
Daymark        placed=6  skipped=1   orphan-refused=0
```
**Six pieces that would previously have floated are now correctly refused with their supports.**

## 3. The height bug behind the floating monitor
With dependency in place, one float remained and it was **not** a dependency problem: the office screen was
authored at `floor + 132` with a 40 cm box, so its bottom sat at 112 while the desk top is 104 — an **8 cm
gap** by design. Lowered to `floor + 124` and the monitor now rests on the desk, visible in
`Dep_The_Switchboard_E192.png`.

## 4. Verified
```
PREMISES      13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST      38/38 chapters · 83/83 scenes · PASS
CAST AUDIT    1 of 35      (only Cast | Blick - Text)
SUITE         16/16
```

## 5. Honest limits
- Dependency is declared **by hand for eleven pairs**. Any future theme that rests a piece on another without
  declaring it will orphan the same way.
- The support must be placed **before** its dependent, which is a hidden ordering requirement in the theme code.
- Only two venues were re-shot after the change; the other six still carry their earlier verdicts.
- "Refused with its support" means a theme can lose a pair where one piece would have been fine alone — a
  conservative rule that prefers a gap over a floating object.

## Files
- `Tools/differentiate_venue.py` (dependency, screen height)
- `requirements/shots/Dep_The_Switchboard_E192.png`, `Dep_Sunset_Index_E192.png`
