# DECORUM — M0 Verification Report (2026-11-22)

Gate: blueprint M0 (preserve, verify, reset foundation). Status: **PASS**.

## 1. Reset executed (user order 2026-11-22)
All legacy removed permanently from the project folder. Quarantine: `C:\Users\psand\Desktop\_DECORUM_legacy_archive_20261122`.
Master intake untouched and verified: `C:\Users\psand\Desktop\Harness Machine\Decorum game build\DECORUM` — 45.75 GiB, 23,174 files.

## 2. Verified against blueprint hashes (all MATCH)
| File | SHA-256 prefix | Result |
|---|---|---|
| REV004 screenplay PDF | `813c2ce966d1ddfe` | MATCH |
| screenplay_rev004.json | `d6c85328a0f99138` | MATCH |
| Decorum-Win64-Shipping.exe | `86598dfa9a9d88ea` | MATCH |

## 3. Toolchain (pinned values confirmed on this machine)
| Component | Blueprint pin | Installed |
|---|---|---|
| Unreal Engine | 5.8.3, CL 58210709 | 5.8.3, CL 58210709 ✓ |
| CompatibleChangelist | 55116800 | 55116800 ✓ |
| Visual Studio | 2026 18.x | Community 2026 18.9 ✓ |
| MSVC | 14.50.35717 | 14.50.35717 (+14.51.36231) ✓ |
| Windows SDK | 10.0.26100.0 | 10.0.26100.0 ✓ |
| git | — | 2.55.0 ✓ |
| p4 CLI | — | present ✓ |

## 4. Kept foundation (post-reset project)
- `Extended Files\` — 33 source-pack items (from master).
- `Game\Decorum\Content\Decorum\World\` — 263 files: L_Ardent_Metropolitan.umap, L_Ardent.umap + D30 (13 folders), Stone (6), Blue Current (3), Central (4), Wayne (1), LandscapeLayerInfos, Materials.
- `Game\Decorum\Content\Decorum\Infrastructure\` — 343 files (roads/bridges/water).
- `Content\__ExternalActors__` 998 files + `__ExternalObjects__` 33 (map dependencies).
- `Content\Story\` — 6 story JSONs (screenplay payload).
- REV004 screenplay PDF (root).
- `requirements\ORIGINAL_VISION_SPEC.md` — original spec reconstructed from blueprint (original 34,779-byte file not on disk; Drive zip `Decorum Build Specifics .zip` id `1XIU3qCkbjRSGe8xMC38HJtHoWQjt4_WZ`).

## 5. Fresh skeleton
- `Game\Decorum\Decorum.uproject` — EngineAssociation 5.8; 8 engine-native plugins; WorldBLD dropped (Win64-only console blocker).
- `Config\` — fresh DefaultEngine/Game/Editor/Input; default map = L_Ardent_Metropolitan; Lumen + VSM + desktop maximum defaults.

## 6. Phoenix reference maps (user order: "get all maps on phoenix")
Downloading to `ReferenceMaps\Phoenix\`:
- DEM_n34w112_20261027.tif — 421.7 MB ✓
- DEM_n34w113_20260601.tif — 411.6 MB ✓
- n33w112 / n33w113 / n34w111 / n33w111 tiles — in flight
- OSM: Geofabrik Arizona 404 → BBBike Phoenix extract + Geofabrik shp fallback — in flight
- NAIP aerial: TNM API returned 0 items; alternate source pending.

## 7. Open items for M1
- Editor boot verification of the fresh project + retained map load (running).
- Fresh C++ module scaffold per blueprint doc 02 (DecorumCore/WorldSim/Economy/Narrative/Vehicles/UI/EditorTools).
- Version control admission (git init baseline; P4 evaluated for team scale).
- Save-safety design (single writer, QA/test profile isolation).
