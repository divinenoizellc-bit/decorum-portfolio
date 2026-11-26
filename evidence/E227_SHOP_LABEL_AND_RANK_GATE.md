# E227 — The closed prompt names the shop, and the ranking rule is now a gate — VERIFIED

**Status: VERIFIED. The clumsy wording E226 recorded is fixed, and "a door must not outrank a counter" is a suite
test rather than an observation.**

## 1. Shop-level label
`ADecorumKeyVendor` gained `ShopLabel` (default `STONE AUTO`), separate from `DisplayLabel` (the item, `the keys`).
The closed prompt now uses the shop:
```
[DecorumClosed] prompt at 20:00: "CLOSED - STONE AUTO opens 09:00"
```
Screenshot `requirements/shots/ClosedShop_E227.png`: the plate centre-screen reads that line, with `SATURDAY 20:00`
in the clock corner.

## 2. The ranking rule became testable, then a gate
The selection rule was inline in `GetInteractPrompt`. It is now two statics:
```cpp
static int32 InteractPriorityFor(const UClass* ActorClass);   // doors 0, everything else 1
static bool BeatsCandidate(int32 NewPriority, float NewDistance, int32 BestPriority, float BestDistance);
```
and the new suite test **`Decorum.Ui.InteractSelection`** asserts:
```
vendor outranks a door
nearer door does not replace a vendor
vendor replaces a door even when farther
nearer vendor wins / farther vendor loses
unknown class ranks interactive
```
Suite **19 → 20, all passing**.

## 3. Honest limits
- The screenshot is a **close-up of a wall** — the prompt is legible but the composition is not presentable; this is
  evidence, not a beauty shot.
- Only the **key vendor** carries the closed branch; the receiving desk, count station and bank teller still say
  nothing when shut.
- The new test asserts the **arithmetic** of ranking, not that real actors are chosen correctly in the world.
- `ShopLabel` has a single default; multi-venue naming would need per-actor data.
- The prompt still says nothing for **other** refusals (no money, story gate).

## 4. Files
- `Source/Decorum/Public/DecorumKeyVendor.h` — `ShopLabel`
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — statics, shop label in prompt
- `Source/DecorumEditorTools/Private/Tests/DecorumTimeTest.cpp` — `Decorum.Ui.InteractSelection`
- `requirements/shots/ClosedShop_E227.png`
