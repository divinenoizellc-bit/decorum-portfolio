# E226 — Selection ranks role before distance; the closed prompt is finally on screen — VERIFIED

**Status: VERIFIED. E225's goal is met: a player standing at a shut counter sees `CLOSED - … opens 09:00`, in a
screenshot, with the clock reading 20:00 in the corner.**

## 1. Two real fixes
1. **Selection ranks role before distance.** `GetInteractPrompt` now scores candidates: doors = 0, everything else
   (vendor, stations, NPCs, car, lift, bed) = 1, and only falls back to distance within a rank. A door between the
   player and a counter can no longer steal the prompt.
2. **The harness aimed the player away from the target.** It reused the pre-teleport direction, so the facing dot
   was **−0.31** and nothing qualified. Now it faces the vendor from the new position (dot **0.80**).

The second is a **test bug, not a game bug**, and it wasted two rounds of E225 — worth recording plainly.

## 2. The evidence
```
[DecorumClosed] eye=… vendor=… dist=91 facing=0.80 blocked=0 by=none
[DecorumClosed] prompt at 20:00: "CLOSED - the keys opens 09:00"
```
Screenshot `requirements/shots/ClosedShop_E226.png` shows:
- the prompt plate, centre screen: **`CLOSED - the keys opens 09:00`**
- the HUD clock, top right: **`SATURDAY 20:00`**
- the chapter panel as usual

So the two features meet: time says the shops are shut, and the interface says so in the player's own view.

## 3. Suite
```
19/19   (including Decorum.Ui.ClosedShopPrompt)
```

## 4. Honest limits
- The wording is clumsy: **"the keys opens"** — the label is the *item*, not the shop, and the verb does not agree.
  It should read something like `CLOSED - STONE AUTO opens 09:00`.
- The scene is dark and blurry in the shot; the prompt is legible but the setting is not presentation quality.
- Only the key vendor was exercised; other vendors/stations would need the same branch to say they are closed.
- The ranking change is proven only by this case; no test asserts "vendor beats door in general".
- The player still sees nothing when the *system* refuses for another reason (no money, story gate) — only the
  hours case speaks.

## 5. Next
Two small, honest follow-ups: a **shop-level label** for the prompt (so it reads as a place, not an item), and the
same closed-branch for the other stations. Then the interaction layer is consistent — every refusal that has a
player-visible reason says it.

## Files
- `Source/Decorum/Private/DecorumPlayerCharacter.cpp` — ranked selection
- `Source/Decorum/Private/DecorumGameMode.cpp` — facing fix, diagnostics
- `requirements/shots/ClosedShop_E226.png`
