# E247 — The title screen was real; its backdrop was not. Fixed and verified from inside the renderer

**Status: VERIFIED.** The audit's "no separate title screen" was stale — a title has existed since E155 — but the
backdrop let the live world bleed through, which is what made it read as text over the game rather than a screen.

## 1. What was measured
Window capture kept showing the title as a dark centre band, while the HUD's own numbers said the overlay covered the
full frame:
```
[DecorumHud] backdrop=(1280,720) canvas=(1280,720) viewport=(1280,720) dpi=1.00
```
Pixel statistics settled it: in the packaged frame the sides measured `(34,40,53)` with standard deviation ~5 and the
centre `(54,58,70)` with deviation ~28 — i.e. the centre was **the live 3D world** showing through a 93%-opaque overlay,
not a clipped rectangle.

## 2. Two real defects, both fixed
1. **World bleed.** Title and choice overlays were drawn at alpha 0.93 / 0.92. They are now **fully opaque** `(0.012, 0.016, 0.028, 1.0)`, so the title is its own screen.
2. **Clip-dependent full-screen drawing.** `AHUD::DrawRect` is clipped to `Canvas->ClipX/ClipY`, which can be narrower than the canvas. A `DrawFullScreenRect` helper now lifts the clip for the duration of the draw (sized from the larger of canvas and real viewport), then restores it. All four full-screen overlays (title, pause, choice, warm-up curtain) use it.

## 3. Evidence path
Window capture is unreliable for this screen, so the game photographs itself:
`-DecorumTitleShot` waits 3 s, calls `FScreenshotRequest`, logs, and exits.

```
[DecorumTitleShot] captured …/Title_Shot.png
```
`requirements/shots/Title_E247.png` (packaged Development build, in-game screenshot, **39 KB** against 221 KB before the
opacity fix) shows a clean full-screen title: **DECORUM · A CITY THAT KEEPS ITS RECEIPTS · PRESS E OR GAMEPAD A TO BEGIN**.

## 4. Honest limits
- The title is still a **HUD overlay over the live world**, not a separate level or animated attract screen; the world is simply no longer visible through it.
- Only the title state was photographed packaged this round; the continue/new-game choice panel is covered by earlier evidence (E126) and was not re-shot.
- The pause and curtain overlays were changed by the same helper but not re-photographed.
- `-DecorumTitleShot` ships in the build; it only fires from the command line.

## 5. Next
- Clock-driven NPC schedules.
- Optionally an animated backdrop (a slow district camera move) behind the title while it is opaque.

## Files
- `Source/Decorum/Private/DecorumHud.cpp` — `DrawFullScreenRect`, opaque title/choice
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumTitleShot`
- `requirements/shots/Title_E247.png`
