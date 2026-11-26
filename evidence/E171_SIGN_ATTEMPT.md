# E171 — The sign still does not read; the shopfront otherwise holds — PARTIAL

**Status: PARTIAL. Three attempts at lettering a fascia have failed for a mechanical reason now identified. Everything else on the frontage is verified.**

## 1. What was tried
| attempt | change | result |
|---|---|---|
| E169 #1 | TextRender, yaw + 180 (facing inward) | invisible |
| E169 #2 | face the street, `z = floor + 292` | invisible — measured at **42 × 26 cm** |
| E171 #3 | face the street (`yaw + 90`), `-half_d − 64`, `world_size` 130 | still **42 × 26 cm** |

## 2. What the measurements say
A bounds probe of `SoundwellDress | sign text` returns:
```
min(-21147, 578, -39)  max(-21140, 621, -13)   size(7, 42, 26)
```
So the actor **exists, is at the frontage, and is correctly placed** — but it is a **42 cm wide quad**: far too small to read from the street, and it did not grow when `set_world_size(130)` was called. The property write is not taking effect through the Python API for this component, which is a mechanical dead end I have now hit three times.

The city's own signs ("COPPER VEIL" etc.) are visible, so the mechanism exists — but they were authored in the editor, and reproducing their asset path from Python has not worked.

## 3. What is verified on this build
```
PREMISES     13/13 PASS   (7 + 3 + 3 slices, 0 failures)
ALL CAST     38/38 chapters · 83/83 scenes · PASS
CAST AUDIT   1 of 35      (only Cast | Blick - Text)
SUITE        16/16
```
The kerb, flank returns, lit fascia (two sign-band lamps + doorway spill) and the shop's floor/cast all hold; the only thing missing is the shop's **name** on the band.

## 4. Honest position
- The fascia is **blank**. The shop is lit and dressed but anonymous, and three measured attempts have not changed that.
- The failure is understood (a 42 cm quad, `set_world_size` not applying) rather than mysterious, which is worth more than another guess.
- The next attempt should not be a fourth variation of the same API call. The options are: author the sign in the **editor** (a human step, matching how the visible signs were made), or find the actual **font/material asset** the existing signs use and copy its path.

## 5. Honest limits
- `TextRenderActor` may simply not render in this packaged build without a font asset; that is unproven.
- The sign has no collision, so it does not affect the sweep — but this has been re-verified rather than assumed.
- No screenshot this round adds information: the fascia is still empty.

## Files
- `Tools/dress_soundwell_frontage.py`, `Tools/purge_sign_text.py`, `Tools/probe_sign_bounds.py`
- `requirements/shots/SoundwellSign_v3_E171.png`
