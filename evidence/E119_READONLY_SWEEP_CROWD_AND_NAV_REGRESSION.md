# E119 — Read-only sweep and crowd fix landed; the nav bake broke interior pathing — PARTIAL

**Status: two fixes verified, one regression found in my own E118 work.**

## 1. Read-only sweep — VERIFIED
```
BEFORE Content: 2235 read-only      AFTER Content: 0
Config: 0 · Source: 0
```
`Tools/clear_readonly.ps1` clears the attribute and is now a **preflight** in `Tools/rebuild_world.ps1`, because a read-only asset silently swallows every save (E118).

## 2. Crowd manager warning — VERIFIED gone
Nothing in the project uses crowd management (the only "Crowd" strings are City Sample *visuals*, not MassCrowd). The warning was engine noise from a manager that cannot find nav data at creation time.
```ini
[/Script/NavigationSystem.NavigationSystemV1]
CrowdManagerClass=None
```
Result in the packaged build: **`CrowdFollowing` lines: 0** (was 1 per launch).

## 3. The regression my E118 bake introduced
The navigation probe now fails **inside the D30 venue**:
```
older packaged logs : [DecorumNav] Path found: points=2 length=417.6 cm
packaged after bake : [DecorumNav] Error: Path query failed inside the D30 venue.
```
So the baked navmesh does **not** cover D30's interior. A headless build only bakes the World Partition cells that are loaded, and D30's interior is evidently not in that set. Before the bake, navigation was built at runtime from the live world, so it worked — at a cost of 1.44 s per launch and a ~330 ms first-frame stall.

**That means E118's numbers were real but its asset was incomplete:** the 380 → 51 ms improvement came with broken interior pathing, which is not a trade a shipping build can make.

## 4. The decision this forces
| Option | Nav correctness | Cost |
|---|---|---|
| Keep the current static bake | **broken inside venues** | none |
| Revert to dynamic nav | correct | 1.44 s load + ~330 ms stall (hidden by the E116 curtain) |
| Bake **per cell** (correct fix) | correct | engineering work: load every World Partition cell before `Build()` |

## 5. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
WARNINGS         CrowdFollowing 0 · total warnings 0
NAV              path query FAILS inside D30 (regression)
```

## Files
- `Tools/clear_readonly.ps1` (new), `Tools/rebuild_world.ps1` (preflight)
- `Config/DefaultEngine.ini` — `CrowdManagerClass=None`
- E118's bake library remains in place pending the per-cell fix
