# E59 — Bank financing: the bank has a purpose, and the purchase route is real — VERIFIED

**Status: VERIFIED.** The bank now does what the screenplay's SCN_003_06 game beat requires: it supports a legitimate route to affording the car.

## 1. What was built
- **`UDecorumEconomySubsystem::AddFunds(Amount, Reason)`** — a one-time durable credit. The grant is written to the journal **before** the money is credited, so a crash or reload cannot double-pay.
- **`ADecorumBankTeller`** — a financing desk placed behind the Meridian Bank counter. Interacting once arranges financing; interacting again is refused.
- **Interaction + HUD** — the teller is a first-class interactable with the prompt `E   Apply for financing`.
- **Economy restore** — the journal's grant is reconstructed at startup (`restored money=… grants=…`).

## 2. Proof — runtime, two processes
```
run 1 (fresh save)
  [DecorumEconomy] restored money=500 items=0 grants=0
  [DecorumEconomy] granted 2000 for auto_financing; money now 2500.
  [DecorumBankWalk] first interact granted=1 money 500 -> 2500
  [DecorumEconomy] grant auto_financing already paid.      ← second interact refused

run 2 (new process, same save)
  [DecorumEconomy] restored money=2500 items=0 grants=1     ← grant survived
  [DecorumEconomy] grant auto_financing already paid.
  [DecorumBankWalk] first interact granted=0 money 2500 -> 2500
```
HUD in a fresh session confirms it: money reads **2500** (`requirements/shots/Bank_teller.png`).

## 3. Proof — unit
`Decorum.Economy.PurchaseItems` extended: no grant initially · grant credits 2000 · balance includes it · grant remembered · **second grant refused with unchanged balance** · zero grant refused · nameless grant refused. Suite **13/13**.

## 4. Gates
```
SUITE   13/13 · EXIT CODE 0
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
SLICE   RECEIVING · NPC ×4 · PURCHASE — all PASS
```

## 5. Why this matters for the milestone
SCN_003_06's `game` beat said: *"The player completes a legitimate purchase or financing route supported by the live economy."* That is now a real mechanic with durable state, not narrative text — and the bank is no longer an empty shell.

## 6. Remaining
- Only one financing product (2000, one-time); no repayment, interest, or rejection path.
- The teller is a simple cylinder behind the counter — no dialogue, no rate sheet.
- Financing is available without prerequisites (it is not gated on the chapter's arrival scene).

## Files
- `Source/DecorumEconomy/Public/DecorumEconomySubsystem.h`, `Private/…cpp` — `AddFunds`, `HasGrant`, restore
- `Source/Decorum/Public/DecorumBankTeller.h`, `Private/DecorumBankTeller.cpp`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — interaction search + prompt
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumBankWalk` self-test
- `Source/DecorumEditorTools/Private/Tests/DecorumEconomyTest.cpp`
- `Tools/place_bank_teller.py`, shot `Bank_teller.png`
