# E198 — Retraction: the corridor scan cannot read "0/12" as "blocked" — VERIFIED (correction)

**Status: VERIFIED as a correction. The fix I made is harmless and probably better; the diagnosis it was based
on is wrong and is withdrawn.**

## 1. What I tried this round
Two changes:
1. **Reverted the interior stand point** from 0.78 to 0.55 × half-depth. The 0.78 was set in E195 on an
   inference retracted in E196, and it had silently shifted every interior photograph away from the framing
   judged in E186–E193. Reverted; the code now carries the reason.
2. **Moved Ember Court's cafe tables off the entry line.** E197 measured Ember at 0/12 and I concluded the
   tables sat in the doorway→centre line. The tables moved from `x ≈ 0.10–0.34 w` to `x ≈ 0.24–0.40 w` and
   were re-placed (15 pieces).

## 2. The result that breaks the diagnosis
```
Ember Court   clear=0/12     ← unchanged after moving the tables
D30           clear=0/12     ← hand-built, walkable shop
Street        clear=12/12    ← open road
```
**Ember is still 0/12 with its tables moved out of the line.** So the tables were not the cause. Either the
sample line does not correspond to Ember's real entry, or something else blocks every sample — and the scan
cannot tell me which.

## 3. What this means for E197's claims
E197 said D30's 0/12 was "correct as a straight-line measure, because its racks sit across the line" and treated
that as proof the metric discriminates. **That confidence was overstated.** With two walkable rooms reading
0/12 and no way to separate "furniture across the line" from "the line is in a wall", the metric:

- **12/12 is weak positive evidence** — an open line is probably open.
- **0/12 is not evidence of anything** — it cannot be read as "blocked".

Retracted: *"Ember Court's cafe tables sit across the door-to-centre line"* and *"the scan discriminates"*.

## 4. What is still true
- The themed interiors read **12/12**: Copper Veil, D30 Casino, Meridian House, The Switchboard, Sunset Index,
  Soundwell, Daymark. That stands as weak positive evidence.
- The **doors are unaffected by the re-placement**: premises sweep **13/13**, 0 failures.
- The **stand-point revert** is a real improvement to photo comparability and is verified in code.

## 5. The deeper problem, stated plainly
A scan whose sample line is derived from `ambience_zones` cannot be trusted when a venue's room may not be
centred on its zone — and after E177 found venues sharing interiors, that assumption is exactly what is in
doubt. **Any reachability metric must be built from the room's own geometry** (its wall actors), not from a
design-space zone.

## 6. Honest limits
- Ember Court's tables moving is a **cosmetic change with no supporting evidence**; I have kept it because
  nothing argues against it, not because it was proven beneficial.
- Interior reachability remains **unverified**, now with three failed approaches and one retracted claim.
- No gates affected beyond the door check above (13/13); all-cast/audit/suite unchanged since E192.

## Files
- `Tools/differentiate_venue.py` (Ember table offsets)
- `Source/Decorum/Private/DecorumGameMode.cpp` (stand point reverted)
