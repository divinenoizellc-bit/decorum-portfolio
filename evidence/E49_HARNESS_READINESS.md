# E49 — Screenshot harness made deterministic — **VERIFIED**

**Status: VERIFIED.** Cold-start captures are now reliable; the proof harness no longer races the game.

## 1. Two real bugs in the evidence harness
1. **Cold-start race.** The shot was armed with a fixed 4 s timer. On a cold start the level was still streaming, so the harness captured (and interacted with) nothing — that is exactly what produced the empty "run 1" in E48's proof.
   **Fix:** the shot now waits on **actual readiness** — a repeating 0.5 s check that the player pawn exists **and** `WorldPartitionSubsystem::IsStreamingCompleted()` is true, with a 25 s failure exit. Logged proof: `world ready after 2.0s (streaming completed=1)`.
2. **Interact-before-teleport.** In the dialogue view the harness called `TryInteract()` **inside** the view-branch, before `SetActorLocation()` ran — so it interacted from the old position and found no candidates (the camera log looked perfect while nothing happened).
   **Fix:** the interaction is now scheduled 0.4 s **after** the camera move (`PerformDialogueInteract`), then the capture 2 s later.

## 2. Proof — cold start, full HUD
`requirements/shots/HUD_dialogue_final.png` (fresh save, new process):
```
[DecorumShot] world ready after 2.0s (streaming completed=1)
[DecorumInteract] chosen=DecorumNpc at 190 cm
[DecorumNpc] Smoke: Count it against this…
[DecorumShot] dialogue interact -> 1
```
Frame contents: chapter marker · money (300) · `E  Talk to Smoke` prompt · Smoke's line on the dialogue plate · the NPC visible in the room.

## 3. Gates
```
SUITE   12/12 · EXIT CODE 0
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 4. Why this mattered
Every claim in this project rests on these captures. A harness that silently interacts with nothing can produce a frame that *looks* like a pass — exactly the false-pass risk the evidence discipline exists to prevent. Both failure modes are now removed and logged.

## Files
- `Source/Decorum/Public/DecorumGameMode.h` — `TryCaptureWhenReady`, `PerformDialogueInteract`
- `Source/Decorum/Private/DecorumGameMode.cpp` — readiness gate, deferred interaction
- `requirements/shots/HUD_dialogue_final.png`
