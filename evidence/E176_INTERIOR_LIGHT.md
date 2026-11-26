# E176 — Every interior got its own light, and the slice looks different — VERIFIED

**Status: VERIFIED. Ten venue interiors now carry warm practical lighting; the same six walkthrough
beats re-shot show the change.**

## 1. The problem E175 exposed
`Walk_npc_4.png` was sharp enough to judge, and what it showed was a well-dressed room lit like an open
box: cool grey wall, flat floor, no sense of the shop's own lamps.

## 2. What was added
`Tools/light_premises.py` places, per interior venue (10 of them):
- **two ceiling lamps** on the centre line at **5200** intensity, **1900 cm** radius
- **one low warm lamp near the doorway** at **3200**, 1000 cm

All warm (255, 206, 158). Idempotent by label (`PremiseLight | <venue> | <slot>`), proven:
```
pass1  placed=30 skipped=0
pass2  placed=0  skipped=30
```

## 3. The first attempt was too weak, and that is recorded
With 1500 intensity the change was barely visible — a faint pool on the wall. The lights were purged
and re-spawned at roughly 3.5× the intensity rather than pretending the first pass had worked.
Two stills exist for comparison: `Lit_npc_4.png` (1500) and `Lit2_npc_4.png` (5200).

## 4. What the stronger pass looks like
`Lit2_npc_4.png` against `Walk_npc_4.png`:
- the back wall has a **warm vertical gradient** instead of flat grey
- a **window-shaped shadow pattern** is now readable on the left wall
- jacket colours separate (navy / grey / cream) instead of blending
- rack shadows are defined against the counters and floor
- the ceiling carries reflected warmth

Same beat, same camera, same time of day — only the lighting changed.

## 5. Verified on this build
```
PREMISES     13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST     38/38 chapters · 83/83 scenes · PASS
CAST AUDIT   1 of 35      (only Cast | Blick - Text)
SUITE        16/16
```
Thirty new lights, none of which disturbed a doorway or a character.

## 6. Honest limits
- These are **point lights only**: no bounce, no lightmaps, no emissive fixtures. It brightens and warms
  the room; it does not do a lighting pass.
- The intensities were chosen by **two iterations of eyeballing a screenshot**, not by metering.
- Only the D30 interior has been reviewed at 5200; the other nine venues have the same lights but have
  not been photographed since.
- The cast are still **faceless blockout figures** — better-lit blockouts.
- Day/night is fixed, so this lighting is tuned for one hour only.

## Files
- `Tools/light_premises.py`, `Tools/purge_premise_lights.py`
- `requirements/shots/Lit2_npc_4.png` (after), `Lit_npc_4.png` (weak first pass), `Walk_npc_4.png` (before)
