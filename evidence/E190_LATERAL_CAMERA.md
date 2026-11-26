# E190 — A lateral camera fixed the blocked frames; every venue now has a verdict — VERIFIED

**Status: VERIFIED. The two "unjudgeable" venues were re-shot from a clear angle, the casino was reviewed for
the first time, and no venue is FAIL any more.**

## 1. The fix
E189 found two frames blocked by an NPC or a wall edge and called for geometry changes. The cheaper and
better fix was the camera: `-LookLateral=<cm>` slides the stand point sideways along the frame axis, so a
blocked venue can be re-shot from a clear angle **without touching the level**.

## 2. What changed per venue
| venue | E189 | E190 | frame |
|---|---|---|---|
| **Ember Court** | PARTIAL (NPC dead-centre) | **PASS** | round table in the foreground, stools, a timber service counter with dark ends, the **menu board** on the wall, lit ceiling — the clearest business read in the project so far |
| **Soundwell** | FAIL (camera in an NPC) | **PARTIAL** | timber counter, the record bins, and a ceiling — but the **poster panel floats** free of the wall and reads as broken geometry |
| **D30 Casino** | not reviewed | **PARTIAL** | two gaming tables with **brass chip stacks**, stools, brass pendants under a capped ceiling — but a wall edge blocks part of the frame |

## 3. Final tally across all eight
```
PASS      Daymark · Copper Veil · Meridian House · Ember Court        (4)
PARTIAL   The Switchboard · Soundwell · D30 Casino                    (3)
WEAK      Sunset Index (floating poster slab)                          (1)
FAIL      —                                                            (0)
```

## 4. What still needs work, and it is now a short list
1. **The poster panel** in the records theme hangs in space (Soundwell and Sunset Index both show it). Either
   bracket it to the wall or drop it.
2. **Wall edges block two frames** (The Switchboard, D30 Casino) — a lateral value per venue would clear them;
   this round only had time for three venues.
3. Sunset Index needs a fresh angle and the panel fixed before it can be judged.

## 5. Gates
Only camera code changed — no level content. Gates stand from E188: premises **13/13**, all-cast
**38/38 · 83/83**.

## 6. Honest limits
- The lateral offsets used (Soundwell −220, Ember +240) were **picked and checked one at a time**, not searched.
- The Switchboard and Sunset Index were **not re-shot** this round; their verdicts are unchanged from E189.
- "PASS" means the business reads from one angle. It is not a composition review, and no frame here is
  production quality.
- The floating panel is diagnosed but **not fixed**; the diagnosis will be worth nothing until it is.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-LookLateral`
- `requirements/shots/Lat_Ember_Court_E190.png`, `Lat_Soundwell_E190.png`, `Lat_D30_Casino_E190.png`
