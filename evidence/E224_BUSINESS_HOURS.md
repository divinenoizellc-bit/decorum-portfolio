# E224 — Business hours gate the vendor, and the refusal has a reason — VERIFIED

**Status: VERIFIED. The clock stopped being a display: a shop now refuses to trade outside its hours, the refusal
is logged with the clock reading, and the M2 slice still buys its keys during opening hours.**

## 1. The gate
`ADecorumKeyVendor::Interact` now asks the clock first:
```cpp
if (const UDecorumTimeSubsystem* Clock = GameInstance->GetSubsystem<UDecorumTimeSubsystem>())
{
    if (!Clock->IsBusinessHours())
    {
        UE_LOG(LogTemp, Log, TEXT("[DecorumVendor] %s: closed at %s - hours are %02d:00-%02d:00"), …);
        return false;
    }
}
```
It runs **before** the story gate, so "closed" and "not for sale yet" are distinguishable states rather than one
opaque failure.

## 2. Evidence, both sides of the boundary
```
[DecorumVendor] Stone_Auto_Sales: closed at SATURDAY 20:00 - hours are 09:00-19:00
[DecorumShopHours] 20:00 closed=0 (expected 0)

[DecorumVendor] Stone_Auto_Sales: will not sell the keys before the invite.
[DecorumShopHours] 09:00 open=0 (hours gate passed)

[DecorumShopHours] HOURS PASS
```
At **20:00** the vendor refuses *because of the hours*; at **09:00** the same call passes the hours gate and stops
at a different, story-related reason. That contrast is the point: the test distinguishes the two.

## 3. Regression check
```
[DecorumWalk] PURCHASE BEAT PASS  interact=1 ownsKeys=1 money=300
[DecorumWalk] Sequence complete.
SUITE 18/18
```
The M2 slice still buys at in-game morning time — a gate that broke the golden path would have been worse than no
gate at all.

## 4. What this does and does not change
**Does:** shops close; refusals are reasoned; the clock has a consumer.
**Does not:**
- show the player anything — the refusal is **log-only**, so a player pressing interact at 20:00 sees nothing;
- apply to the receiving desk, the bank or any other station — only the key vendor is gated;
- model opening times per venue, only one 09:00–19:00 window.

## 5. Honest limits
- The player-facing side is missing; **"closed" is invisible in-game** and must be surfaced next.
- Hours are whole-hour comparisons; 18:59 vs 19:00 is fine but partial hours are not expressible.
- The harness drives `Interact` directly, so this proves the guard, not the prompt text a player would read.
- Only one vendor and one item path were exercised.

## Files
- `Source/Decorum/Private/DecorumKeyVendor.cpp` — hours gate
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumShopHoursTest`
