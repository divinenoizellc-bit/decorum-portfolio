# E126 — The choice panel is now seen, not just logged — VERIFIED

**Status: VERIFIED with a capture. Closes E125's evidence gap.**

## 1. Why a screenshot mattered
E125 proved the continue/new-game logic with logs. The panel itself had never been looked at, and "the HUD draws it" was an unverified claim.

## 2. Capture mechanism
`-DecorumChoiceShot` arms a three-second timer while the choice is up, calls
`FScreenshotRequest::RequestScreenshot(<ProjectSaved>/Screenshots/ChoicePanel.png)`, then exits by itself. No manual timing needed.

## 3. What the first capture exposed
`requirements/shots/ChoicePanel_E126.png` (final) — and the earlier take showed a real defect:
the two options were drawn from a **fixed offset** (`Width * 0.5f - 160`), so `CONTINUE — E` and
`NEW GAME — N` did not share a centre line; the longer string sat visibly left.

**Fix:** each line is now measured with `GetTextSize` and centred on its own width, so the options
form a block regardless of label length or localisation.

## 4. What the panel shows
A near-opaque dark panel over the live world (the D30 interior and three cast members are visible
behind it), `CONTINUE — E` in white and `NEW GAME — N` dimmer, both strings from
`Content/Story/ui_strings.json`.

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
```

## 6. Honest limits
- The panel is drawn **over the loaded world**, not on a separate title screen.
- Only 1600×900 was captured; scaling behaviour at other resolutions is unmeasured.
- Gamepad users can press `A`? No — the choice is bound to keyboard `E`/`N` only. A pad binding for the
  choice is still missing and is the next gap this feature leaves open.

## Files
- `Source/Decorum/Private/DecorumHud.cpp` — measured centring
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumChoiceShot`
- `requirements/shots/ChoicePanel_E126.png`
