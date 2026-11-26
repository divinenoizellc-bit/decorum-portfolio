# E172 — The shop has its name: the missing piece was a font — VERIFIED

**Status: VERIFIED. The fascia now carries "SOUNDWELL", legible in the rendered capture.**

## 1. How it was solved
Three earlier attempts failed because I kept adjusting position, facing and size while the actual
requirement was invisible: **a `TextRenderComponent` needs a font asset or it renders a tiny,
featureless quad.**

Rather than a fourth guess, I loaded a sign that *does* render (`Ember Court | sign text`) and
inspected it:
```
class      TextRenderActor
component  TextRenderComponent
text       "EMBER COURT"
world_size 52.0
font       /Engine/EngineFonts/RobotoDistanceField
color      warm white
```
Copied verbatim, the Soundwell sign went from **42 cm wide** to **346 × 70 cm**:
```
[SignBounds] min(-21194, 275, -39)  max(-21140, 621, 31)
[SignBounds] size(54, 346, 70)
[SwDress] sign created with font=RobotoDistanceField
```
And it is visible in `requirements/shots/SoundwellNamed_E172.png` — white letters across the
reddish fascia, under the warm soffit light.

## 2. Why five rounds of this were worth it
Every failure was recorded with its measurement (facing, position, size, then the font discovery),
so each attempt narrowed the field instead of repeating it. The last one took one inspection step
because the previous ones had already ruled out everything else.

Two self-inflicted detours, both recorded: `set_world_size` never worked through the component
setter (the property write via `set_editor_property` is what applies), and one generated patch
corrupted the tool file with an unterminated string, which was reverted from git before any level
change was made.

## 3. Verified on this build
```
PREMISES     13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST     38/38 chapters · 83/83 scenes · PASS
CAST AUDIT   1 of 35      (only Cast | Blick - Text)
SUITE        16/16
```

## 4. Honest limits
- The lettering is legible but **dim** at this hour: it is white text on a shaded fascia, and the
  band's own lighting is what makes it read. At other times of day it may wash out.
- The sign is a single line of default text — no logo, no materials, no glow.
- `RobotoDistanceField` is the engine default font; the city's other signs use the same, so this is
  consistent rather than designed.
- The tool still creates the sign only when missing; changing the text later requires a purge.

## Files
- `Tools/inspect_sign_mechanism.py` — the inspection that found the font
- `Tools/dress_soundwell_frontage.py` — font-carrying sign creation
- `requirements/shots/SoundwellNamed_E172.png`
