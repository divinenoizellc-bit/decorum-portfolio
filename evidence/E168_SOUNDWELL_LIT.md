# E168 — Soundwell lit: a black slab became a storefront — VERIFIED

**Status: VERIFIED with before/after captures and all gates green.**

## 1. The problem the previous round proved
E167 photographed the relocated shop and found it read as a **black slab**: it faces away from the sun at street level and had no light of its own, so the fascia was illegible and the flanks were dark masses.

## 2. What changed
`dress_soundwell_frontage.py` now places lighting with the geometry:
- **two warm point lights** either side of the sign band (1800 intensity, 1100 cm radius) so the fascia is legible
- **one warm point light inside the doorway** (1400), spilling onto the pavement

Same tag, same idempotent intent.

## 3. Before / after
- before: `screenshots` E167 `SwFrame_pos700_E167.png` — black slab, indistinguishable sign band
- after: `requirements/shots/Soundwell_litShaded_E168.png` — warm glow across the soffit and awning edge, the reddish fascia legible along its length, cast silhouetted under the awning, shop reading as open and lit from a shaded street

## 4. Two problems this round surfaced and fixed
1. **The dressing doubled.** The tool's cleanup uses `destroy_actor`, which cannot remove an unloaded World Partition actor, so re-running added a second set: **11 dressing actors for 4 intended pieces**. Purged at package level (`purge_soundwell_dressing.py`) and rebuilt once → **exactly 7** (4 pieces + 3 lights).
2. **A flank wall swallowed a character.** `Cast | Blick` respawned inside `SoundwellDress | flank left` — the dressing landed after casting, so the placement slot search could not know about it. Blick was purged and re-placed with the flanks present; it respawned at `(-20902, 1558)`, 9 m clear.

## 5. Verified
```
CAST AUDIT   1 of 35   (only Cast | Blick - Text, a text renderer in apartment furniture)
PREMISES     13/13 PASS
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```

## 6. Honest limits
- The cast under the awning read as **silhouettes**: the light serves the frontage, not their faces. A storefront light low enough to light people would be lower and less flattering to the fascia.
- The lit shot is one angle, at one time of day; the scene is still entirely dependent on that hand-placed light, not on a lighting system.
- No emissive material was created — this is point lights only, so the shop does not glow when seen from far away.
- The sign band carries no lettering; it is a lit fascia, not a sign.
- The duplicate-purge dance (destroy then package purge) is required for every dressing run and will keep biting until the tool gets a descriptor-based guard.

## Files
- `Tools/dress_soundwell_frontage.py` — lights + pieces
- `Tools/purge_soundwell_dressing.py`, `Tools/purge_npc.py`
- `requirements/shots/Soundwell_litShaded_E168.png`
