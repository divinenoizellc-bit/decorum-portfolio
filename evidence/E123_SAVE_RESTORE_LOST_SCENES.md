# E123 — The save survived, but restore dropped 67 of 83 scenes — VERIFIED FIXED

**Status: VERIFIED. A story-progress bug that only a cross-launch test could find.**

## 1. How it was found
Nothing until now had ever restarted the packaged game and asked what survived. This round did, with a new one-line summary in the restore path:

```
restored scenes=16 money=500 at (-20251.2, 7305.8, -124.9)
```
Sixteen — after a run that had just recorded **83** scenes.

## 2. The database was fine
Querying the SQLite file directly:
```
tables: ['meta', 'commands']
  commands rows=121
  commands scene rows=83
```
All 83 scene commands were **saved correctly**, with `money` and position. The fault was entirely on the read side.

## 3. Root cause
`UDecorumNarrativeSubsystem::Initialize` rebuilt `DoneScenes` from a **hard-coded list of 16 scene ids** — the scenes that existed when that code was written. Every scene added afterwards (the casting-table chapters, 67 of them) was written to the journal and then **never read back**. A player who quit and returned would silently lose most of their story progress.

## 4. The fix
- `UDecorumCoreSubsystem::GetCommandIds()` — the core now exposes every committed command id.
- The narrative subsystem restores by **enumerating `scene:*:done` commands** and validating each id against the screenplay (unknown ids are counted and skipped, not trusted).

## 5. Verified across a real restart
```
[DecorumNarrative] restored 83 scene(s) from the journal (0 unknown)
[DecorumNarrative] restored 83 done scene(s); active chapter 38.
[DecorumPersistence] restored scenes=83 money=500 at (-20251.2, 7305.8, -124.9) from …Decorum_player.sqlite
```
Run 1: fresh save + all-cast walk → 38/38 chapters, 83/83 scenes. Run 2: plain relaunch, nothing scripted → all 83 restored, chapter 38 active, money and position intact.

## 6. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
PACKAGED SLICE   6/6 PASS
RESTART          83/83 scenes restored (was 16)
```

## Files
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h`, `Private/DecorumCoreSubsystem.cpp` — `GetCommandIds`
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — enumeration-based restore
- `Source/Decorum/Private/DecorumGameMode.cpp` — `[DecorumPersistence]` summary line
- `Tools/inspect_save.py` — reads the journal directly
