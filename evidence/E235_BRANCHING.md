# E235 — Branching scenes: a choice that survives a reload — VERIFIED

**Status: VERIFIED. M3's last named system. A branch records which way a scene resolved, restores from the journal,
and the real M2 purchase journey records one.**

## 1. What exists
`UDecorumNarrativeSubsystem`:
- `RecordBranch(Branch, Variant, User)` — durable, written as `branch:<name>:<variant>` command; refuses a no-op repeat
- `GetBranch(Branch)` — the chosen variant, or `NAME_None`
- `ParseBranchCommand(CommandId, OutBranch, OutVariant)` — **pure**, so the command format is testable
- `ResolveKeysBranch(bHasLoan)` — **pure**: the keys purchase is `keys_financed` if a loan is outstanding, else `keys_cash`
- restore scans the journal for `branch:` commands and repopulates the map

`ADecorumKeyVendor` records the branch when the keys are bought.

## 2. Evidence
**Suite 23 → 24** — `Decorum.Narrative.Branches`:
```
cash purchase resolves as keys_cash
financed purchase resolves as keys_financed
branch command parses / name parsed / variant parsed
a scene command is not a branch / a malformed branch is rejected
```

**Two processes**:
```
run 1  [DecorumBranch] recorded=1 variant=keys_cash -> branch=keys_cash      RECORD PASS
run 2  [DecorumNarrative] restored branch keys_purchase as keys_cash
       [DecorumBranch] existing branch=keys_cash                             RESTORE PASS
```

**The real journey, not just a harness** — the M2 slice now records a branch as it buys:
```
[DecorumNarrative] branch keys_purchase resolved as keys_cash
[DecorumWalk] PURCHASE BEAT PASS · money=300 · Sequence complete.
```

## 3. What this does not do
- **Nothing reads the branch yet.** No dialogue, scene or outcome changes because of it. It is a durable fact with
  no consumer — the mechanism exists, the narrative does not.
- The **financed path has never been taken at runtime**: no run has bought keys while a loan was outstanding, so
  `keys_financed` exists only in the pure resolver.
- **One branch only.** `keys_purchase` is the sole id; there is no registry, no validation that a variant is legal,
  and a typo'd branch name would simply never match anything.
- A branch recorded **after** a purchase cannot be undone; there is no "un-branch".
- Branch commands are replayed in journal order but the map keeps the **last** value per name, so a re-decision
  silently overwrites rather than versioning.

## 4. Honest limits
- The round proves a **mechanism**, not a storytelling capability: the narrative value depends entirely on future
  content reading `GetBranch`.
- Restore relies on commands being enumerated by `Core->GetCommandIds()`; if that ever paginates, branches would
  silently restore incomplete.
- The pure tests cover format and resolution, not the integration path (which only the two-run test does).

## 5. Next
Give the branch a consumer: at least one scene line or HUD beat that differs between `keys_cash` and `keys_financed`,
with a headless check that the two runs produce different text. That is what turns this from plumbing into choice.

## Files
- `Source/DecorumNarrative/*/DecorumNarrativeSubsystem.*` — branch API + restore
- `Source/Decorum/Private/DecorumKeyVendor.cpp` — records the purchase branch
- `Source/DecorumEditorTools/Private/Tests/DecorumNarrativeTest.cpp` — `Decorum.Narrative.Branches`
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumBranchTest`
