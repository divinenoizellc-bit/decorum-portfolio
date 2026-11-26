# E82 — Chapter 010 ordering enforced — VERIFIED

**Status: VERIFIED.** `SCN_010_02` (TAKE MY NAME OFF) cannot be recorded before `SCN_010_01` (SHOW THE TRACE), and the refusal is proven at runtime, not just asserted in a unit test.

## 1. The rule
`FDecorumSceneChain::RequiredSceneFor(SCN_010_02)` now returns `SCN_010_01`. Because `TryAdvance` already consults `CanAdvance`, Seay refuses to advance the scene until the sponsor rep has shown the trace.

## 2. Proof — runtime, in order
```
[DecorumOrderTest] armed
[DecorumNarrative] SCN_010_02 blocked (prerequisite SCN_010_01 not done).   ← Seay first: refused
[DecorumOrderTest] step 0 npc=npc_seay talk=1 trace=0 seay=0
[DecorumNarrative] scene done: SCN_010_01 (1 total)                          ← sponsor: trace shown
[DecorumOrderTest] step 1 npc=npc_sponsor talk=1 trace=1 seay=0
[DecorumNarrative] scene done: SCN_010_02 (2 total)                          ← Seay again: allowed
[DecorumOrderTest] step 2 npc=npc_seay talk=1 trace=1 seay=1
[DecorumOrderTest] ORDER PASS
```
Note `talk=1` in step 0: Seay still speaks his line (conversation works) but the **scene is not recorded** — which is the correct behaviour: the character talks, the milestone does not advance.

## 3. Unit level
`Decorum.Narrative.SceneChain` gained `010_02 needs 010_01` and `010_02 blocked before the trace` — suite still **14/14**.

## 4. Gates
```
SUITE   14/14 · EXIT CODE 0
SWEEP   5/5 PASS
SLICE   6 beats PASS
ORDER   ORDER PASS
```

## 5. Remaining
- Chapter 009 has no ordering rule (`SCN_009_01` and `SCN_009_02` are independent).
- The dialogue line index still advances when a scene is refused, so a player can hear all of Seay's lines without the milestone.
- No way to re-trigger a refused scene's gating message in the UI (only the log says "blocked").

## Files
- `Source/DecorumNarrative/Private/DecorumNarrativeSubsystem.cpp` — prerequisite
- `Source/DecorumEditorTools/Private/Tests/DecorumNarrativeTest.cpp` — two assertions
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumOrderTest`
