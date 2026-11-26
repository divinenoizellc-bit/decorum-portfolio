# E248 — NPC schedules: who is standing there now depends on the clock

**Status: VERIFIED in editor and in the packaged build.** The clock, business hours and lighting already existed;
characters did not. Every NPC stood in the same spot at 03:00 as at 15:00.

## 1. What was built
- **Data:** `Content/Story/npc_schedules.json` — a start/end hour for all **34** casting entries, including genuine
  night shifts (`npc_k_e` 18-2, `npc_bullseye` 18-4, `npc_snipe` 20-3, `npc_primro` 22-6) so the wrap-midnight case
  is exercised by real content, not only by a test.
- **Rule:** `FDecorumScheduleTable::HourWithin(Hour, Start, End)` — static, handles windows that wrap midnight
  (23:00 is inside 18-2, 02:00 is outside because the end is exclusive), and treats Start == End as a 24-hour post.
- **Actor:** `ADecorumNpc::ApplySchedule(Hour)` reads its window once, hides/unhides the body and toggles collision,
  and logs each transition. Off-duty characters are absent, not merely idle.
- **Clock wiring:** the game mode applies every NPC's window whenever the clock's hour changes, and logs the district
  count (`[DecorumSchedule] hour 14: 29 on duty, 5 off duty`).
- **Harness:** `-DecorumScheduleProbe=<hour>` sets the clock, applies every window, logs the counts, photographs the
  district and quits.
- **Suite:** new `Decorum.World.NpcSchedules` test — 13 assertions covering day shift, wrap-around night shift,
  24-hour post, and the authored table (`npc_d30` must be 09-19).

## 2. Evidence
```
editor   -DecorumScheduleProbe=3   → hour=03 on=2  off=32
editor   -DecorumScheduleProbe=14  → hour=14 on=29 off=5
packaged -DecorumScheduleProbe=3   → hour=03 on=2  off=32
packaged -DecorumScheduleProbe=14  → hour=14 on=29 off=5
packaged live clock 14:00 → 15:00  → 29 on duty, then 28 on duty   (a shift ended while the game ran)
packaged all-cast walk             → missing scenes=0 · 38 chapters complete · 83 scenes · ALL CAST PASS
SUITE 26/26 (0 failures)
```
- `requirements/shots/Schedule_0300_E248.png` — 03:00, the district nearly empty.
- `requirements/shots/Schedule_1400_E248.png` — 14:00, the cast present.

## 3. Honest limits
- Presence is the whole schedule: nobody **walks** between venues, so an NPC pops into existence at its window rather than arriving. Movement needs a path/queue system the level's dynamic navigation can support but that does not exist yet.
- Windows are the same on every weekday; no day-of-week variation.
- The all-cast walk interacts with off-duty NPCs by calling `Interact()` directly, so its "ALL CAST PASS" proves scene
  reachability, **not** that a player could meet an off-duty character in the world.
- Hidden NPCs still exist for the coverage census, which counts placed actors rather than present ones.
- The wrap rule is tested, but "on duty at exactly 02:00" is a design choice (exclusive end) that content has not
  contradicted.

## 4. Next
- Walk-in/walk-out transitions driven by the same windows.
- Day-of-week variation for large events (chapter 037's public event night).
- Choice-panel screenshot and a mid-conversation reload test (the remaining feasible audit items).

## Files
- `Content/Story/npc_schedules.json`
- `Source/DecorumNarrative/{Public,Private}/DecorumScheduleTable.*`
- `Source/Decorum/{Public,Private}/DecorumNpc.*` — `ApplySchedule`, `IsOnDuty`
- `Source/Decorum/Private/DecorumGameMode.cpp` — hourly application + probe
- `Source/DecorumEditorTools/Private/Tests/DecorumScheduleTest.cpp`
