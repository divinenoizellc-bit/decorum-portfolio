# E57 — Chunk 003 scene ordering enforced — VERIFIED

**Status: VERIFIED.** The six scenes are no longer just recorded; they must happen in the chapter's order.

## 1. The rule
`FDecorumSceneChain::RequiredSceneFor` now expresses the full chapter 003 order:

| Scene | Requires |
|---|---|
| SCN_003_01 SATURDAY | — (starts the chapter) |
| SCN_003_02 SIGN HERE | SCN_003_01 |
| SCN_003_03 HE'S RIGHT THERE | the signed manifest (journal) |
| SCN_003_04 STONE | SCN_003_03 |
| SCN_003_05 THE INVITE | SCN_003_04 |
| SCN_003_06 FIRST KEYS | SCN_003_05 |

Two enforcement points:
- `RecordScene()` refuses out-of-order scenes and logs `blocked (prerequisite … not done)`.
- **The key vendor will not sell the keys before THE INVITE** — the mechanic itself obeys the story, not just the journal.

## 2. Proof — happy path still runs in order
```
scene done: SCN_003_01 (1 total)
scene done: SCN_003_02 (2 total)   RECEIVING BEAT PASS
scene done: SCN_003_03 (3 total)   NPC BEAT PASS
scene done: SCN_003_04 (4 total)   NPC BEAT PASS
scene done: SCN_003_05 (5 total)   NPC BEAT PASS
scene done: SCN_003_06 (6 total)   PURCHASE BEAT PASS
```

## 3. Proof — the rule rejects violations
Unit test `Decorum.Narrative.SceneChain` extended with:
- `003_02 needs 003_01` · `003_06 needs 003_05` · `003_01 starts the chapter`
- `003_02 blocked before arrival` · `003_06 blocked before the invite` (CanAdvance false on an empty set)
Result `{Success}` as part of **12/12** suite.

## 4. Gates
```
SUITE   12/12 · EXIT CODE 0
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS, scenes 1→6 in order
SWEEP   four premises entrances PASS
```

## 5. Remaining narrative work
- No branch variants (the screenplay's "if Jabari signs anyway" style alternatives).
- Scene ids still hard-coded in C++; they should come from `screenplay_rev004.json`.
- No scene-gated dialogue variety (NPCs say the same lines before/after a scene).

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — prerequisites + RecordScene gate
- `Source/Decorum/Private/DecorumKeyVendor.cpp` — invite gate
- `Source/DecorumEditorTools/Private/Tests/DecorumNarrativeTest.cpp` — six new assertions
