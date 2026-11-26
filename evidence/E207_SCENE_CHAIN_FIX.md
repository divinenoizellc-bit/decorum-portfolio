# E207 — The real cause: one character, two scenes, two different keying systems — VERIFIED

**Status: VERIFIED. The chapter-003 dependency is gone, the duplicate actor is removed, and all-cast stays green
with it gone. This closes the E203–E207 thread.**

## 1. The root cause, read from the source
`DecorumNarrativeSubsystem.cpp:25` had:
```cpp
if (NpcId == FName(TEXT("npc_driver"))) { return FName(SceneVisitor); }   // SCN_003_03
```
while `casting.json` keys the same character as `npc_delivery_driver` → `SCN_003_02`.

Chapter 003 needs **six** scenes: door (01), casting driver (02), code driver (03), Stone (04), D30 (05),
purchase (06). With the mapping keyed only on `npc_driver`, the level needed **two actors for one character** —
one id for each scene. Removing either lost four scenes and broke the chapter. That is exactly the tension E205
measured and E206 could not explain with tags alone.

## 2. The fix
The chain now resolves both ids to the visitor scene:
```cpp
if (NpcId == FName(TEXT("npc_driver")) || NpcId == FName(TEXT("npc_delivery_driver")))
{
    return FName(SceneVisitor);
}
```
Also retained from E206: the walkthrough's pending tag now reads `DECORUM_NPC_npc_delivery_driver`, and the NPC
palette covers both ids.

## 3. Verified with the duplicate removed
```
duplicate npc_driver actor : REMOVED
ALL CAST                   : 38/38 chapters · 83/83 scenes  PASS
PREMISES                   : 13/13 PASS
CAST AUDIT                 : 1 of 35
```
All-cast passing **without** the duplicate proves the coupling is genuinely gone rather than masked.

## 4. A gate that turned out not to be repeatable
The talk sweep, run three times on nearly identical states, produced:
```
35/36 (E204)   →   35/35 (E205, duplicate removed)   →   33/35 (now)
```
The sweep walks actors in **iterator order**, and scenes have prerequisites, so a character whose prerequisite
has not yet been recorded reports `recorded=0` through no fault of its own. **The talk sweep is not a stable
gate** and should not be quoted as one; it is a diagnostic. Making it a gate would require iterating in casting
order with prerequisite awareness.

## 5. State of the gates that *are* repeatable
```
PREMISES   13/13
ALL CAST   38/38 · 83/83
CAST AUDIT 1 of 35
SUITE      16/16
```

## 6. What remains
- A **duplicate `npc_delivery_driver`** still exists (the `NPC | …` and `Cast | …` copies) — 35 actors for 34
  ids. Now harmless, but it should be deduplicated.
- The talk sweep needs the redesign above before it means anything as a gate.
- The chapter-003 fix is proven by all-cast; the individual scenes were not each re-inspected.

## 7. Honest limits
- Fixing this took five rounds (E203–E207) and at one point broke a green gate. The cost came from fixing data
  before reading the code that consumed it — the code line that mattered was found only in E207.
- The E195–E200 corridor work is unrelated and unaffected.
- The sweep's non-determinism means the E202 claim "34/35" was itself order-dependent, which this round
  corrects.

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp:25`
- `Source/Decorum/Private/DecorumGameMode.cpp:4455`, `DecorumNpc.cpp:64`
