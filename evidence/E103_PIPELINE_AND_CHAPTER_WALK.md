# E103 — Safe rebuild pipeline + all-cast chapter walk — VERIFIED

**Status: VERIFIED.** One command rebuilds the world without ghost actors, and a new walk reports chapter completion from actual conversations.

## 1. `Tools/rebuild_world.ps1` — the pipeline the ghost bug required
Order: **build venues → place cast → dedupe descriptors → delete extra packages (editor closed) → coverage census → premises sweep.**

Verified end to end on a full rebuild:
```
== building venues        venues built=7 save=True
== placing cast           removed=23 placed=22 skipped(no venue)=0
== finding duplicates     252 labels, 129 duplicated, 136 packages written
== removed 136 duplicate package(s)
== coverage census        (per-chapter reachability)
== premises sweep         PASS=13 FAIL=0
```
This is the first time a rebuild **and** placement has finished with the sweep still green, because the duplication they cause is now cleaned automatically.

## 2. `-DecorumAllCastWalk` — the M4 completion proof
Talks to **every NPC in the level**, in scene order, repeating the conversation up to three times because a character can carry several scenes.

```
chapters with scenes=38   complete=17   scenes recorded=50
ALL CAST PARTIAL
```
| Result | Chapters |
|---|---|
| complete | 001, 007, 009, 010, 012, 013, 017, 018, 020, 023, 024, 027, 029, 032, 034, 035, 036 |
| partial | 002, 005, 008, 011, 014, 016, 019, 021, 022, 025, 026, 028, 030, 031, 038 |
| none | 003, 004, 006, 015, 033, 037 |

Before multi-conversation support the same walk reported **7 complete**; it now reports **17**.

## 3. What the zeros mean
- **Chapter 003** cannot complete by conversation alone: it needs the manifest/receiving flow. The main walkthrough covers it — **slice 6/6**.
- The scenes are reachable (coverage 81/83); the walk leaves 31 scenes unrecorded because of prerequisites, single-scene carriers being talked past, or scenes whose carrier is the same character in a later chapter.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   13/13 PASS
SLICE   6 beats PASS, 0 FAIL
CAST    CAST PASS (story=9)
ALLCAST 17/38 chapters complete, 50 scenes (PARTIAL, as expected)
COVERAGE 81/83 scenes reachable
```

## 5. Remaining
- 21 chapters still partial; each needs its blocking scene identified.
- Chapter 003's path is proven by the slice, not by this walk.
- 2 screenplay scenes have no speaker.

## Files
- `Tools/rebuild_world.ps1`
- `Source/Decorum/Private/DecorumGameMode.cpp`, `Public/DecorumGameMode.h` — `-DecorumAllCastWalk`
