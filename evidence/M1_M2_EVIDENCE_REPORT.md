# DECORUM — M1 & M2 Evidence Report

Compiled at commit 77 (round 62). Every claim below names the artifact that proves it and the command that re-checks it.

---

## How to verify everything in this report

```powershell
# 1. Build
& "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\Build.bat" DecorumEditor Win64 Development `
  "-Project=C:\Users\psand\Desktop\DECORUM\Game\Decorum\Decorum.uproject" -WaitMutex

# 2. Automation suite (13 tests)
& "C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" `
  "C:\Users\psand\Desktop\DECORUM\Game\Decorum\Decorum.uproject" -unattended -NullRHI -nosound -NoSplash -log -stdout `
  -ExecCmds="Automation RunTests Decorum;Quit" -TestExit="Automation Test Queue Empty"

# 3. Playable slice (chapter 003 end to end)
... -game -DecorumWalkthrough -NullRHI -unattended -nosound -NoSplash -log -stdout

# 4. Premises sweep (four shop doors, open/close, pass-through)
... -game -DecorumPremisesWalk -NullRHI -unattended -nosound -NoSplash -log -stdout

# 5. Screenshots (one view per process)
... -game -DecorumShot=N -windowed -ResX=1280 -ResY=720 -RenderOffscreen
#    N: 1 D30 storefront · 2 D30 interior · 3 bank frontage · 4 dialogue HUD · 5 characters
#       6 NPC close-up · 7 bank interior · 8 café interior · 9 apartment · 10 Blue Current
#       11 district · 12/13 street · 14 workshop
```

Latest verified state: **suite 13/13 · sweep 4/4 PASS · slice RECEIVING/NPC×4/PURCHASE PASS**.

---

## M1 — Seven-module foundation

| Requirement | Evidence | Where |
|---|---|---|
| Seven framework modules in UE 5.8.3 | `DecorumCore` · `DecorumWorldSim` · `DecorumEconomy` · `DecorumNarrative` · `DecorumVehicles` · `DecorumUI` · `DecorumEditorTools` (+ game module `Decorum`) | `Source/` |
| Clean editor build | `Result: Succeeded` on the current source | build command above |
| Single-writer save store | SQLite at `Saved/SaveGames/Decorum_<ns>.sqlite`; `meta` + `commands` journal; positional binds | `E01`, `E21`, `E54` |
| Design stubs safe-saved | Contracts + stubs in `Docs/` and the module headers | `M1_BUILD_PLAN.md`, `E05`–`E12` |
| Version-control baseline | 77 commits on `main`, clean tree at each evidence point | `git log --oneline` |
| Editor verification of `L_Ardent_Metropolitan` | Map loads, streams and renders; 68 screenshots | `requirements/shots/` |

**M1 status: satisfied.** The module boundary is exercised for real: Core owns durability, WorldSim owns world state, Economy owns money/items, Narrative owns scenes and screenplay text, Vehicles/UI/EditorTools each ship code that other modules call.

---

## M2 — Four-block playable slice

| Requirement | Evidence | Where |
|---|---|---|
| **8 premises, all enterable** | premises sweep passes four shop doors; D30 and Blue Current use their own doors; apartment + Stone lot reachable | `E37`, `E52`, `E64` |
| **Chunk 003 six scenes** | one run logs `SCN_003_01…06 (1→6 total)`; a new process logs `restored 6 done scene(s)` | `E56` |
| **Scene ordering enforced** | prerequisites + `RecordScene` gate + key vendor refuses before THE INVITE; 5 unit assertions | `E57` |
| **First Keys purchase** | keys buy at the Stone lot, gated on THE INVITE; economy refuses duplicates; restore rebuilds it | `E14`, `E57`, `E60` |
| **Free roam** | walk/sprint/camera, interaction reach 350 cm with LOS and facing rules; lift, bed, counters, doors all usable | `E40`, `E61` |
| **Save/reload** | player position, story flags, purchases, scene chain, dialogue line index all survive a new process | `E21`, `E48`, `E54`, `E59`–`E61` |
| Dialogue from the screenplay | `FDecorumScreenplay` parses 83 scenes; NPCs adopt the page's lines | `E58` |
| Bank financing (SCN_003_06 game beat) | one-time durable credit, proven not to double-pay across processes | `E59` |
| Shop economy | café coffee 25, filling station snack 15, Blue Current flat white 30 — durable, non-repeatable | `E60`, `E61` |

**M2 status: satisfied** on every named item, with the qualification below.

### The honest qualification
Everything mechanical is verified. Everything *visual* is a mix:
- **Authored content** (from the source archive): D30 Ice building + fitout, Blue Current building + fitout, Stone venue (Wayne block, lift, fitout), district streetscape, shade trees, landscape, site paving, parking, Stone access/bypass.
- **City Sample (free Epic content already in the project)**: 5 static-mesh cars parked on the frontage (`E62`, `E64`).
- **Placeholders**: Meridian Bank, Corner Cafe, Filling Station Shop, Apartment, Stone Workshop shells and their furniture are procedural cubes with flat authored materials (`E65` fixed their untextured state); NPCs are 13-primitive blockouts; no audio anywhere.

---

## Defect log (open, not hidden)

| # | Defect | Status |
|---|---|---|
| 1 | Five premises shells are procedural boxes | open — needs City Sample **Buildings** (free Fab claim) or a modelled kit |
| 2 | NPCs are blockouts | open — City Sample **Crowd** needs its assembly pass; the base mesh is `M_DebugPink` and body/clothing use different skeletons (`metahuman_base_skel` vs `SK_Base`) |
| 3 | No audio verified anywhere | open |
| 4 | Materials are flat colours, no textures/decals/wear | open |
| 5 | Level cannot be saved headlessly (`save_dirty_packages`/`save_current_level` return False) → material fixes applied at load | open, mitigated |
| 6 | Screenshot framing for some views is poor (view 13) | open |

---

## What M3–M6 still need
M3 world expansion, M4–M6 systems beyond the slice: vehicles as gameplay (the Ardent sports car exists but is not drivable), day/time, economy depth (repayment, interest), branching scenes for later chapters, audio, and the art pass above.
