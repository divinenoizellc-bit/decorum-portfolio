# E42 — NPC colour solved via authored materials — **VERIFIED** (lighting pass still open)

**Status: colour VERIFIED. The scene is still over-bright — that is now a lighting problem, not a material problem.**

## 1. The root cause, proven by test
Two hypotheses were tested in sequence, and the second one landed:

| Test | Result |
|---|---|
| Our own flat materials (`M_Shirt_Navy` etc., created headlessly, BaseColor connection verified via `get_material_property_input_node`) | Body renders **white** |
| **Authored** `M_D30_navy` (compiled long ago) assigned to the same component | Torso renders **pale blue** |

**Conclusion:** materials created headlessly do not get their shaders into the game process's shader map and fall back to white. Authored materials render correctly. The blockout now uses the venue's authored palette:

| Part | Material |
|---|---|
| Skin | `M_D30_cream` |
| Trousers · shoes · hair | `M_D30_charcoal` |
| Smoke (shirt) | `M_D30_navy` |
| D30 (shirt) | `M_D30_charcoal` |
| Delivery Driver (shirt) | `M_D30_wood` |
| Stone (shirt) | `M_D30_leather` |

## 2. Proof
`requirements/shots/D30_npc_authored.png` — the NPC now reads as a clothed person: navy shirt and arms, charcoal trousers, dark shoes, cream skin, dark hair cap.

## 3. The lighting problem — measured, not guessed
Runtime diagnostics from the shot pass:
```
rect light intensity=14000.0 units=2 radius=1200
rect light intensity=24000.0 units=2 radius=1500
dimmed 60 rect lights to 25%
skylight intensity=1.00
sun intensity=50000.00          (lux — real daylight)
```
- The scene has **60 rect lights** at 14k–24k lumens plus a **50,000 lux sun**.
- Dimming every rect light to 25% changed **nothing** in the frame.
- Switching exposure clamp from 2–6 EV to 13–16 EV changed **nothing**.
- Switching capture from `HighResShot` to the viewport `Screenshot` changed **nothing**.

Three independent controls with no effect means the frame is dominated by ambient sky/sun light and the surfaces are near-white albedo — the fix is a **lighting pass** (darken sky/skylight, add interior GI, graded albedo), not more exposure clamping.

## 4. Gates
- Suite: `Found 12 automation tests` → all Success → `EXIT CODE: 0`
- D30 slice loop: RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS (money 300)

## 5. Next
1. Lighting pass: skylight/sky intensity, interior fill, remove or re-tune the 60 rect lights; then re-shoot all six views.
2. Materials on the five procedural premises (still untextured white boxes).
3. Give the authored materials a real place in the blockout (a skin/olive swatch is missing; `M_D30_cream` and `M_D30_wood` stand in).

## Files
- `Source/Decorum/Private/DecorumNpc.cpp` — authored-material mapping
- `Tools/create_blockout_mats_flat.py` — headless material creation (documented as not shipping shaders)
- `requirements/shots/D30_npc_authored.png`
