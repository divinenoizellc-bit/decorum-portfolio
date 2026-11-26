# E236 — The branch has a consumer: the story reads differently depending on how you paid — VERIFIED

**Status: VERIFIED. E235's mechanism now changes what the player reads, and both variants are proven — including the
financed path that had never been taken.**

## 1. What was added
- `UDecorumNarrativeSubsystem::FormatPurchaseBranchLine(Variant)` — **pure**:
  - `keys_cash` → `PAID IN FULL - nobody owns a piece of you.`
  - `keys_financed` → `FINANCED - the bank owns a piece of you until the loan clears.`
  - anything else → empty
- `GetPurchaseBranchLine()` — that line for the branch actually recorded
- **HUD** draws it top-right under the clock, so the consequence of the purchase is legible during play

## 2. Evidence
**Suite (24/24)** — `Decorum.Narrative.Branches` gained:
```
cash line is not empty
financed line is not empty
the two outcomes read differently
an unknown branch says nothing
```

**Runtime, two processes:**
```
run 1  branch=keys_financed line="FINANCED - the bank owns a piece of you until the loan clears."
       BRANCH-LINE PASS (differs from cash=1)
run 2  [DecorumNarrative] restored branch keys_purchase as keys_financed
       BRANCH-LINE PASS (differs from cash=1)
```

**Screenshot** — `requirements/shots/BranchLine_E236.png`: the HUD shows
`FINANCED - the bank owns a piece of you until the loan clears.` directly beneath `SATURDAY 09:00`.

## 3. What this proves and what it does not
**Proves:** the branch changes the text a player reads; the financed variant produces different text from cash; the
choice survives a restart and still drives the line; the line is visible on screen.
**Does not prove:** that a **real financed purchase** produces it — the harness records the branch directly, because no
run has yet bought the keys *while a loan is outstanding*. The link between "took a loan" and "purchased financed" is
still only the pure resolver.

## 4. Honest limits
- The **cash line has never been photographed**; the slice records `keys_cash` but the shot is of the financed branch.
- The text is **hard-coded in C++, not data**. A writer cannot change it without a rebuild, and there is no
  localisation path — inconsistent with the screenplay-driven dialogue elsewhere.
- The line is drawn whenever the branch exists, **not as a timed beat** — it simply sits on screen.
- One line for one branch; the mechanism is general but there is no content.
- HUD placement is fixed for 1920x1080.

## 5. Next
Move the line into data (the screenplay or a strings table) so writers own it, and let a later scene read the branch
rather than the HUD — that is the difference between a receipt and a story.

## Files
- `Source/DecorumNarrative/*/DecorumNarrativeSubsystem.*` — line formatter + accessor
- `Source/Decorum/Private/DecorumHud.cpp` — HUD line
- `Source/DecorumEditorTools/Private/Tests/DecorumNarrativeTest.cpp` — variant assertions
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumBranchLine`, `-DecorumBranchShot`
- `requirements/shots/BranchLine_E236.png`
