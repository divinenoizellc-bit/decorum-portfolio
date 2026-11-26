# E228 — Every vendor refusal now has a reason the player can read — VERIFIED

**Status: VERIFIED. Closed, invite-gated and unaffordable are three different sentences instead of one silent
failure.**

## 1. What changed
`ADecorumKeyVendor::DescribeRefusal(User)` mirrors `Interact`'s checks and returns the first applicable line:
```
closed   -> CLOSED - <ShopLabel> opens <HH>:00
invite   -> LATER - you do not have the invite yet
funds    -> NOT ENOUGH - this costs $<dollars>.<cents>
```
`GetInteractPrompt` shows that line when non-empty, so the prompt never promises something the vendor will refuse.

## 2. Evidence
```
20:00 (shut)   -> "CLOSED - STONE AUTO opens 09:00"
09:00 (open)   -> "LATER - you do not have the invite yet"
```
The second line is the important one: it proves the refusal is *specific*, not a generic "closed".

## 3. Suite — 20 → 21
`Decorum.Ui.Refusals` asserts:
```
LATER - you do not have the invite yet
NOT ENOUGH - this costs $200.00
NOT ENOUGH - this costs $20.05     (cents padded)
CLOSED - STONE AUTO opens 09:00
```

## 4. Honest limits
- The **funds refusal was never exercised at runtime** — only its formatter is tested. Reaching it needs a story
  state with the invite done and no money, which no harness currently sets up.
- The **harness logs "prompt at 20:00" even in open-hours mode** (a stale label in my own test code) — cosmetic, but
  it makes the log misleading and should be fixed.
- The screenshot shows the same close-up of a wall; the prompt is legible, the composition is not presentable.
- The receiving desk, count station and bank teller still say nothing when they refuse.
- When a refusal shows, the prompt loses its `E` affordance prefix, so the player no longer sees that the thing is
  interactive at all — arguably worse than the silence for discoverability.
- Only the keys item has a story gate; ordinary goods fall straight through.

## 5. Next
Fix the two defects this round names: an `E` prefix retained on refusals (`E  CLOSED - …`) and the harness label.
Then extend the same idea to the stations, and finally exercise the funds path with a harness that grants the
invite and drains the wallet.

## Files
- `Source/Decorum/Public/DecorumKeyVendor.h`, `Private/DecorumKeyVendor.cpp` — `DescribeRefusal`, formatters
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — prompt uses the refusal
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — `Decorum.Ui.Refusals`
