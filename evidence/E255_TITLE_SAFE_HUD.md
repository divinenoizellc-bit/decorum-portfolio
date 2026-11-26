# E255 — Title-safe HUD: one margin rule, applied to every anchor, and a suite test

**Status: DONE and tested.** First item of the certification hardening pass (safe zone).

## 1. What was wrong
The HUD placed its chapter panel at **28 px** from the frame edge, its clock at **34 px**, and its branch line at
**34 px / 74 px**, all *fixed pixels* regardless of resolution. At 1080p that is 2.5 % of the frame width — inside the
overscan a television can crop — and at 720p the panel sits only 28 px from the edge. A console quality bar expects
critical text inside a proportional safe area.

## 2. What was built
One header rule, `FDecorumSafeZone` (`Source/DecorumUI/Public/DecorumSafeZone.h`):
- `Margin(W,H)` = **4 % of the shorter side**, clamped to **24–96 px**;
- `TopLeft(W,H)` for left-anchored items;
- `RightAnchorX(W,H,ItemW)` for right-anchored items.

Every HUD anchor now uses it: the chapter panel and its title text, the checklist rows (offset from the panel), the
district clock, and the purchase-branch line under the clock.

## 3. Verification
Suite **27 / 27** with a new `Decorum.Ui.SafeZone` test (9 assertions):
```
1080p margin is proportional      (43.2 px)
720p margin is proportional        (28.8 px)
small windows clamp at the floor  (>= 24 px)
large frames clamp at the ceiling (<= 96 px)
top-left anchor uses the margin
right anchor leaves room for the item
right anchor is inside the safe area
```

## 4. Honest limits
- The rule is applied to the anchors that were hard-coded; other HUD text (interaction prompt, save warning, dialogue) already centres itself and was not re-anchored.
- The test proves the arithmetic, not that every drawing call reads the helper — that is a code review property, and the four anchors were changed by hand.
- No 4K/8K capture was taken; the clamp values are unit-tested only.
- Console overscan varies per TV; 4 % is a common safe value, not a certified one.

## 5. Remaining certification items
- Controller-disconnect pause.
- Save-integrity check on load (corrupted journal must fall back to the backup, with a test).
- Language fallback for a missing UI string (with a test).

## Files
- `Source/DecorumUI/Public/DecorumSafeZone.h`
- `Source/Decorum/Private/DecorumHud.cpp` — anchors
- `Source/DecorumEditorTools/Private/Tests/DecorumSafeZoneTest.cpp`
