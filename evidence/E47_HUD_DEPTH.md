# E47 — HUD depth: prompt · money · chapter — **VERIFIED**

**Status: VERIFIED with a frame containing all four HUD elements at once.**

## 1. What was added
| Element | Behaviour |
|---|---|
| **Interaction prompt** | centre of screen, names what the player is looking at and can use: `E   Talk to Smoke`, `E   Open door`, `E   Sign the manifest`, `E   Recount the shipment`, `E   Buy the keys (200)` |
| **Money** | top-right, live from the economy subsystem (shows 300 after the First Keys purchase) |
| **Chapter** | top-left: `CHAPTER 003 — YOUR NAME ON IT` |
| **Dialogue plate** | bottom: speaker + line (from E31/E40, unchanged) |

The prompt is produced by `ADecorumPlayerCharacter::GetInteractPrompt()`, which runs the **same candidate search as the verb** (reach 350 cm, closest-point-of-bounds scoring, line-of-sight, person facing ≥ 0.75, furniture ≥ 0.30) — so the prompt can never describe something the E key would not use.

## 2. Proof — one frame, all four
`requirements/shots/HUD_dialogue_prompt.png`:
```
CHAPTER 003 — YOUR NAME ON IT                      300
                        E   Talk to Smoke
                        Smoke
                        Count it against this. If it match, sign it. If it don't, come get me.
```
Log for the same run:
```
[DecorumInteract] chosen=DecorumNpc_..._1532575137 at 110 cm
[DecorumDialogue] Smoke: Count it against this… (serial=1)
[DecorumShot] viewport Screenshot issued (view 4)
```
The NPC is visible in frame — navy shirt, cream head, standing by the counter.

## 3. Gates
```
SUITE   12/12 · EXIT CODE 0
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 4. Honest notes
- The chapter string is hard-coded to 003; it should read from the narrative subsystem once chapters advance.
- Money shows a bare number with no currency glyph (the economy stores whole units).
- No objective/checklist HUD (e.g., "count → sign → talk"), no interaction wheel, no inventory view.
- The prompt does not yet show a disabled state ("locked" door, "need keys").

## Files
- `Source/Decorum/Public/DecorumPlayerCharacter.h` / `Private/DecorumPlayerCharacter.cpp` — `GetInteractPrompt()`
- `Source/Decorum/Private/DecorumHud.cpp` — prompt, money, chapter drawing
- `requirements/shots/HUD_dialogue_prompt.png`
