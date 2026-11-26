# E58 — Dialogue comes from the screenplay — VERIFIED

**Status: VERIFIED.** NPCs no longer speak hard-coded lines: their dialogue is read from `Content/Story/screenplay_rev004.json`.

## 1. What was built
- **`FDecorumScreenplay`** (`DecorumNarrative`) — parses the screenplay once with `FJsonSerializer` and exposes dialogue by scene + speaker (case-insensitive), plus every scene id.
- **`ADecorumNpc`** — on spawn, looks up its own scene and speaker and adopts the script's lines; the placed lines remain a fallback when the spec has none for that character.
- **Module dependency** — `DecorumNarrative.Build.cs` now links the `Json` module (the first build failed with unresolved `FJsonValue` symbols until this was added).

## 2. Proof — the loader
`[DecorumScreenplay] parsed 83 scene(s), 83 scene(s) with dialogue`
New test `Decorum.Story.Screenplay` asserts:
- the file parses; all six chapter-003 scene ids exist in the spec
- **Smoke's exact manifest instruction line is present** (`Shipment coming in. Count it against this…`)
- Stone's lines load from SCN_003_04; speaker matching is case-insensitive; unknown speaker returns false
Result: suite is now **13/13 green**.

## 3. Proof — the NPCs adopt it
```
[DecorumNpc] npc_smoke using 5 screenplay line(s) from SCN_003_01
[DecorumNpc] npc_stone using 12 screenplay line(s) from SCN_003_04
[DecorumNpc] npc_d30 using 2 screenplay line(s) from SCN_003_01

Smoke: You back.
Stone: What's happening?
D30:   That's supposed to be normal.
```
Those are the page's lines ("You back.", "What's happening?", "That's supposed to be normal.") — not the invented ones they used before.

## 4. Gates
```
SUITE   13/13 · EXIT CODE 0
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS, scenes 1→6 in order
SWEEP   four premises entrances PASS
```

## 5. Remaining drift
- Scene **ids and prerequisites** are still hard-coded in C++ (`SceneForNpc`, `RequiredSceneFor`); the screenplay could drive both.
- `game` beats (e.g. "the player completes a legitimate purchase or financing route") are not yet modelled as objectives.
- Branch variants still unimplemented — chapter 003's scenes have `"branches": []`, so there is nothing to branch on **in this chapter**; later chapters do.

## Files
- `Source/DecorumNarrative/Public/DecorumScreenplay.h`, `Private/DecorumScreenplay.cpp`
- `Source/DecorumNarrative/DecorumNarrative.Build.cs` — Json dependency
- `Source/Decorum/Private/DecorumNpc.cpp` — screenplay line adoption
- `Source/DecorumEditorTools/Private/Tests/DecorumScreenplayTest.cpp`
