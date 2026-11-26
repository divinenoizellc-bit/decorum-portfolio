# E132 — Two copies of the game on one save file: refused safely, and now told to the player — VERIFIED

**Status: VERIFIED by experiment and capture.**

## 1. The question
The store's comment says "single-writer". Nothing had ever tested what a **second copy of the game** does with the same file.

## 2. What happened
Launched two instances (`-DecorumPerf` holding the store, then a second instance):
```
[Decorum] Save store ready: …                     ← first instance
[Decorum] Save store open attempt 1 failed (); retrying
… attempt 5 failed …
[Decorum] Save store failed to open … 
[Decorum] Save store unavailable — running in-memory only. No durable state.
```
**The second instance is refused, and the journal is not corrupted** — the safe outcome. But before this round the refusal was **invisible to the player**: they would play, and lose everything without a word.

## 3. What was added
1. **Five open attempts with a 250 ms backoff** instead of one — a transient lock (an antivirus scan, a backup tool) no longer costs a session.
2. **`UDecorumCoreSubsystem::IsStoreAvailable()`** — the game knows whether it is durable.
3. **A visible banner**, from `ui_strings.json`:
```
SAVE UNAVAILABLE  —  another copy of the game may be running
```
drawn bottom-left, clear of the chapter panel. (The first attempt drew it top-left **over** the chapter panel, making both unreadable — caught in the capture and fixed.)

## 4. Evidence
- Deterministic reproduction: a Python process holds `PRAGMA locking_mode=EXCLUSIVE` + `BEGIN EXCLUSIVE` on the save file, then the game starts. Five retry lines, then the error.
- Capture: `requirements/shots/SaveUnavailable_E132.png` — the banner is readable at the bottom-left while the chapter panel is intact top-left.
- `-DecorumScreenshot=<seconds>` was added as a generic evidence tool so any HUD state can be photographed, not just the choice panel.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
STORE            opens normally when uncontended ("Save store ready")
```

## 6. Honest limits
- The second instance **continues in memory** rather than refusing to start. The player is warned, but progress is still lost if they ignore the banner. Blocking play would be safer and is a design choice, not a technical limit.
- `GetLastError()` came back empty on the failed open, so the log cannot say *why* SQLite refused. The message now names the likely cause instead.

## Files
- `Source/DecorumCore/Private/DecorumSaveStore.cpp` — retry loop with backoff
- `Source/DecorumCore/Public/DecorumCoreSubsystem.h`, `Private/…cpp` — `IsStoreAvailable`
- `Source/Decorum/Private/DecorumHud.cpp` — banner (bottom-left)
- `Content/Story/ui_strings.json` — `save_unavailable`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumScreenshot=<seconds>`
- `Tools/hold_db_lock.py` — deterministic reproduction
