# E209 — The casting check is now a suite gate, and it was proven to bite — VERIFIED

**Status: VERIFIED. The suite grew from 16 to 17 tests, the new test validates casting data against the
screenplay and the scene chain, and a deliberately corrupted file fails it with named errors.**

## 1. The test
`Decorum.Content.CastingData` (`Source/DecorumEditorTools/Private/Tests/DecorumCastingDataTest.cpp`), data-only
so it runs with the rest of the suite instead of needing a running game:

1. every row has a non-empty, **unique** `npc_id`
2. every row names a **venue** and carries at least one scene
3. every scene id a row references **exists in the screenplay**
4. the **scene chain** carries at least the scenes casting assigns to that id (code and data agree)

It parses `casting.json` directly because `FDecorumCastingTable` exposes `Num()` but not iteration — a gap worth
noting for later.

## 2. It was proven to fail
Injecting a duplicate row and an unknown scene id:
```
mutated data -> success=0 fail=1
  Expected 'npc_id is unique (npc_blaze)' to be false.
  Expected 'npc_id is unique (npc_blick)' to be false.
  Expected 'npc_blick scene SCN_999_99 exists in the screenplay' to be true.
```
Then `casting.json` was restored from git (**0 changes**) and the suite returned to **17/17**.

That negative test matters more than the green one: a gate that has never failed is just an assertion that the
file parses.

## 3. Build changes
`DecorumEditorTools.Build.cs` gained the **`Json`** dependency (the test parses JSON directly); the first build
failed at link with unresolved `FJsonValue` symbols, which is what surfaced the missing dependency.

Also fixed: the test initially called `FDecorumScreenplay::EnsureLoaded()`, which is **private** — the public
getters load lazily, so the call was unnecessary and removed.

## 4. Gate state
```
SUITE       17/17   (was 16/16)
PREMISES    13/13
ALL CAST    38/38 · 83/83
CAST AUDIT  1 of 35
CASTING     CONSISTENT (runtime audit, E208)
```

## 5. Honest limits
- The suite covers the **data** half. The level half — every row has an actor, no duplicate actor — still needs
  the two-step runtime audit (`-DecorumTalkSweep` then `audit_casting_from_sweep.py`).
- The test checks ids and references, **not behaviour**: it cannot tell whether an NPC can be spoken to.
- It cannot see the scene chain's *unused* mappings (e.g. an id in code with no casting row) because
  `FDecorumSceneChain` exposes only per-id lookups, not its vocabulary.
- Adding `Json` to an editor-tools module is a narrow, test-only dependency.

## Files
- `Source/DecorumEditorTools/Private/Tests/DecorumCastingDataTest.cpp`
- `Source/DecorumEditorTools/DecorumEditorTools.Build.cs` (+ `Json`)
