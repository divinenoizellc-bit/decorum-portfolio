# E245 — Packaged Development build rebuilt with E243/E244 and re-verified

**Status: VERIFIED in the shipped binary.** Cooking and staging succeeded; the gates below were run against
`Packaged/Windows/Decorum/Binaries/Win64/Decorum.exe`, not the editor.

## 1. Build
- `BuildCookRun Development Win64` — **BUILD SUCCESSFUL** (4 m 50 s, exit 0).
- Package: **2,883 MB / 707 files**; packaged binary 321 MB.

## 2. Gates run against the packaged build
| Gate | Result |
|---|---|
| All-cast content walk | **ALL CAST PASS** — `chapters with scenes=38 complete=38 totalScenes=83`, `missing scenes=0` |
| Missing carrier (E244) | `[DecorumCast] npc_driver absent from level; spawned fallback in D30`, then `[DecorumAllCast] npc_driver talk=1 scenes=1 recorded=1` |
| Lamp / shop gate (E243) | `[DecorumLights] bound 75 interior and 9 street fixture(s)`, `shops closed: 0 interior lit, 9 street lit` |
| Night render | `Sun_2200.png` captured from the packaged build (**1.08 MB** vs 2.75 MB noon) |
| Launcher | Starts, mounts pak/IoStore, loads `L_Ardent_Metropolitan`, no fatal error, clean `PreExit Game` |

## 3. One real warning to fix next
The packaged run logged a **handled ensure** in `ULandscapeComponent::CreateSceneProxy()`:
`Ensure condition failed: !IsComponentPSOPrecachingEnabled() || bPSOPrecacheCalled` (Engine `PSOPrecache.cpp:296`).
It is engine-side, handled, and did not stop the game — but it is a genuine defect worth silencing (landscape PSO
precache is not called before scene proxy creation) and it may cost a hitch during cell streaming.

## 4. Honest limits
- Only the all-cast walk and the lamp gate were run packaged this round; the premises sweep, save/restore and
  performance samples were **not** re-run after the E243/E244 changes.
- The lamp count (75/9) is still a property of the loaded cell, not the whole district.
- The census's driver row is `reachable (runtime fallback)`; there is still no authored driver actor in the level.
- The packaged night shot's camera framing is not controlled (inherited limitation from E242).

## 5. Next
- Silence the landscape PSO ensure (or confirm it is benign engine noise with a targeted test).
- Generalise the cast guard into a data-driven cast floor.
- Re-run premises sweep + save/restore on the packaged build and record them in the ledger.
- Title screen (audit item) remains unimplemented.

## Files
- `Game/Decorum/Packaged/` — rebuilt Development package
- `requirements/shots/Sun_2200_E245_packaged.png`
- `Game/Decorum/Saved/Logs/Package_E244.log`, `PackagedCastWalk.log`, `PackagedSun.log`
