# E150 — Clearance map complete: the six "failures" were a parsing bug, not stalls — VERIFIED

**Status: VERIFIED. All 11 venues measured; exactly two are uninhabitable.**

## 1. The six "no result" venues were never a stall
E149 recorded six venues as unmeasured, suspecting a stall. The truth is duller: `FParse::Value` **stops at the first space**, so `-DecorumZoneScan=Meridian House` parsed the venue as **"Meridian"**, which does not exist, and the run exited immediately after logging:
```
[ZoneScan] scanning 'Meridian' on a 5x5 grid at floor z=-319 (11 zone(s) loaded)
[ZoneScan] zone 'Meridian' not found in ambience_zones.json
```
The six missing venues were exactly the six whose names contain spaces — `Ember Court`, `Copper Veil`, `Meridian House`, `Velvet Current`, `Sunset Index`, `The Switchboard`. D30, Soundwell, Street, Daymark and D30 Casino are single words and worked.

**Fix:** quote the value — `-DecorumZoneScan="Meridian House"`. No code change was needed; the harness invocation was wrong. That is worth stating plainly: the earlier "measurement gap" was my own tooling, and it took one quoted rerun to close.

## 2. Complete clearance map (5×5 body grid, in-engine)
```
Venue              clear / 25
Street                 23
Velvet Current         23
Copper Veil            21
Sunset Index           19
Ember Court            18
Meridian House         18
The Switchboard        18
D30                    17
D30 Casino             17
Soundwell               0   ← uninhabitable
Daymark                 0   ← uninhabitable
```

## 3. What this settles
- **Nine of eleven venues are fine.** The six NPCs clipping in Soundwell and the earlier flagging of Daymark are not scattered bugs; they are the two venues that are physically impossible, and everything else measures clear.
- **Soundwell:** the room is inside `Ardent_Central_Spine_00_C007` / `Ardent_Central_Public_Apron_C007`, with a parked vehicle and its own lockers in the way.
- **Daymark:** consistent with the prop audit finding that its props sat under the terrain — its floor is below the landscape.
- The decision is now narrow and specific: **two venues to re-site**, not a systemic level problem.

## 4. Gates
Content and binary are unchanged from the E149 build (this round only changed the invocation), so the same evidence applies:
```
SUITE            16/16 · EXIT CODE 0
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
CAST AUDIT       10 of 35 clipping
```

## 5. Honest limits
- A 5×5 grid is coarse; a venue could be usable between sample points.
- One height band above the floor: stages and steps are invisible.
- "Clear" means no WorldStatic overlap at a body-sized box — it says nothing about whether a position is narratively sensible.
- The quoting rule now has to be remembered by anyone driving this flag; the tool should reject an unknown venue loudly, which it does, but only after the run has started.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumZoneScan` (quoted values required for names with spaces)
