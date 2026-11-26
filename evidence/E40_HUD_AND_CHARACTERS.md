# E40 — HUD and characters photographed — **HUD VERIFIED, characters are placeholders**

**Status: HUD proof VERIFIED. Character proof confirms stand-ins (not a defect in evidence, a content gap).**

## 1. HUD — now visually proven
`requirements/shots/D30_dialogue_hud.png` shows the in-game subtitle plate during a live interaction with Smoke:
- speaker label **"Smoke"**
- line **"Count it against this. If it match, sign it. If it don't, come get me."**
- dark translucent band, drawn by the canvas HUD

The log for that run confirms the whole chain:
```
[DecorumInteract] chosen=DecorumNpc_..._1400868785 at 192 cm
[DecorumNpc] Smoke: Count it against this...
[DecorumDialogue] Smoke: ... (serial=1)
[DecorumShot] Screenshot (with HUD) issued
```
**Important finding:** `HighResShot` renders the scene **without** the canvas HUD. HUD proof requires the plain `Screenshot` viewport command — the shot self-test now uses it for the dialogue view.

## 2. Characters — proven to be placeholders
`requirements/shots/D30_npc_closeup.png` shows the NPC at 150 cm: a **white checkered rectangular column** roughly human height, standing at the counter. That is the stand-in body cube/head sphere, not a character.

So the frame does exactly what evidence should: it proves NPCs exist, are placed, are interactable and are **not** yet representations of people.

## 3. Shot self-test views (now six)
| View | Purpose |
|---|---|
| 1 | D30 storefront from outside |
| 2 | D30 retail interior |
| 3 | Bank exterior / district context |
| 4 | **dialogue HUD** (interact with Smoke, then viewport screenshot) |
| 5 | characters in the retail floor |
| 6 | **NPC close-up** |

## 4. Honest remaining visual gaps
- **Characters**: player is a capsule; NPCs are checkered columns. No skeletal meshes, no animation, no faces.
- **Materials**: procedural premises remain untextured white volumes; D30's authored materials read well.
- **HUD**: one plate proven; no interaction prompt, no money display, no objective display.
- **Sky/atmosphere**: exterior still blows out in direct view.
- **No audio** has ever been verified (nothing is wired).

## 5. What this changes for the plan
The slice is mechanically complete and now visually proven **where it matters (D30's room + dialogue HUD)**. What remains between this and "M2 playable slice" is **character representation** — the single largest visible gap — followed by materials on the procedural premises.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — views 4/5/6, `FireShot` with HUD-inclusive capture
- `requirements/shots/D30_dialogue_hud.png`, `D30_characters.png`, `D30_npc_closeup.png`
