# E266 — Grounding tightened: 33 of 35 within 6 cm in the Shipping build

## 1. What changed from E265
- The navmesh is accepted as ground **only within 30 cm of the actor root** (was 60 cm). Beyond that it is another
  level — a balcony, a mezzanine, a floor far below — and trusting it buried or lifted characters.
- The settling window is longer: ten checks over twelve seconds instead of four over six.
- A `-DecorumWideShot=<npc>` harness was added: a 5.5 m three-quarter view with a clear-angle search, because the
  close portrait fills the frame and cannot show whether a character stands on the ground.
- Shot harnesses reveal off-duty subjects (`SetActorHiddenInGame(false)`); their schedules hide them, which made two
  earlier photographs look like empty rooms.

## 2. Shipping measurement
```
[DecorumFeet] SUMMARY npc total=35 grounded=33 worst=npc_driver gap=-27.0 player_gap=2.2
```
`grounded` = |foot bone − ground reference| ≤ 6 cm, with the ground taken from the navmesh when it is near the root,
otherwise the root itself. Full per-character lines are written to
`%LOCALAPPDATA%\Decorum\Saved\Harness\FeetProbe.txt`.

## 3. The two that remain
| Character | Gap | Why |
|---|---|---|
| `npc_driver` | −27 cm | a vehicle-adjacent character whose pose ends ~27 cm below its own root and keeps drifting during the idle; a per-frame chase would jitter, so the offset stays bounded |
| `npc_vendor_owner` | −15 cm | his venue floor sits 30 cm **above** his root — the offset needed (+34 cm) exceeds the ±20 cm safety bound |

Both are recorded rather than hidden. Fixing them properly means correcting the authored placement in those two venues,
not loosening the runtime rule.

## 4. Honest limits
- Ground reference is navmesh-first; where a venue is not navmeshed the root is used, which is only correct if the level
  placed the actor on its floor.
- The correction is a bounded offset, not a physics hitch: it cannot fix a character whose animation itself moves the
  body far from its root.
- `npc_driver` and `npc_vendor_owner` remain visible outliers.

## 5. Next
- Per-scene outfit variety from data.
- Fix the two placements in their venues.
