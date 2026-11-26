# DECORUM — M1 Verification Report (foundation gate)

**Gate:** blueprint M1 — clean reproducible build, one canonical world, safe saves, version control.
**Status:** ✅ **PASS — all acceptance checks green** (including from-scratch rebuild).
**Date:** 2026-11-22 · Engine: UE 5.8.3 CL 58210709 · Toolchain: MSVC 14.50.35717, Windows SDK 10.0.26100.0, VS 2026 18.9.

## 1. Foundation built (first-party only)
Seven modules + editor tools compiled and linked, zero vendor modules in the baseline target:
```
Source/
├── Decorum.Target.cs / DecorumEditor.Target.cs
├── Decorum/            (game module)
├── DecorumCore/        (transaction service API)
├── DecorumWorldSim/    (world simulation shell)
├── DecorumEconomy/     (ledger shell)
├── DecorumNarrative/   (story graph shell)
├── DecorumVehicles/    (vehicle shell)
├── DecorumUI/          (UI shell)
└── DecorumEditorTools/ (editor-only)
```
**Build result:** `Result: Succeeded` — editor target green (first full pass: 44 actions, 211 s; with WorldBLD compiled: 149 actions, 443 s; clean baseline with WorldBLD disabled: green).

## 2. Compile fix applied
One error surfaced and was fixed: `C4458: declaration of 'LogicalTick' hides class member` in `DecorumCoreSubsystem.cpp`. Parameter renamed to `InLogicalTick` in header + implementation. Rebuilt green.

## 3. Module DLLs (SHA-256 prefixes)
| Module | Size | SHA-256 (16) |
|---|---:|---|
| UnrealEditor-Decorum.dll | 48.5 KB | `4cdf2b8e97a5bed4` |
| UnrealEditor-DecorumCore.dll | 77 KB | `a63c3a8ed0455d1d` |
| UnrealEditor-DecorumEconomy.dll | 48.5 KB | `cfdc685204f7092b` |
| UnrealEditor-DecorumEditorTools.dll | 48.5 KB | `bc94c5e303353427` |
| UnrealEditor-DecorumNarrative.dll | 48.5 KB | `f15d5dadbe7f9745` |
| UnrealEditor-DecorumUI.dll | 48.5 KB | `43cb90de49b1ca91` |
| UnrealEditor-DecorumVehicles.dll | 48.5 KB | `05fa80854761fb95` |
| UnrealEditor-DecorumWorldSim.dll | 48.5 KB | `62d52670e069f343` |

## 4. Safe-save design stub (in place, store pending M2)
`UDecorumCoreSubsystem` exposes the single authoritative transaction surface:
- `Execute(CommandId, ExpectedRevision, InLogicalTick, PayloadJson)`
- **Idempotent retries** — the same command id never posts twice.
- **Stale-caller rejection** — `ExpectedRevision` must match the current revision.
- **Monotonic revision + logical tick** tracking.
- Store integration (SQLite single-writer, atomic commit, two generations, QA namespace isolation) is the next engineering step — the API shape is locked now so content code can be written against it.

## 5. One canonical world verified
Editor boot with the C++ project loaded `L_Ardent_Metropolitan.umap` — **0 errors**, 1 warning, 1,801 log lines. The saved metropolitan map remains the single world candidate.

## 6. Version control
Git repo with LFS attributes; baseline commits recorded through `427d566` (M1 baseline config). Vendor/sample content excluded from git history (authoring assets; master is the backstop). **Tag: `m1-baseline`** on the clean-rebuild commit.

## 7. Vendor / sample integration (creator directive: use WorldBLD + City Sample)
- **City Sample restored for authoring:** `Content\CitySampleVehicles` (1,186 files, 6.03 GB) + `Content\CitySampleCrowd` (1,434 files, 6.06 GB) — vehicle rigs/bodies for the Dunley Merit + traffic, crowd rigs for pedestrians. Cook selects only referenced assets; not redistributed via git.
- **WorldBLD 1.4.8 restored:** `Plugins\WorldBLD` (1,805 files) — **verified to compile** against this project (its editor module built clean in the 149-action pass). **Disabled in the baseline uproject** per M1 rule; re-enable per authoring session, bake outputs to native geometry, never ship the Win64-only runtime modules.
- **Truth about the supplied "WorldBLD_1.4.15_UE58.zip":** it is **not** a tool — header bytes are PNG (`89 50 4E 47`), 1672×941 image (a D08-style sunlit retail-arcade streetscape board) misnamed. Preserved as `Tooling\mystery_board.png`. The only WorldBLD plugin on disk is **1.4.8** (master). A real 1.4.15 would need re-download from the vendor.

## 8. M1 acceptance checklist
| Check | Result |
|---|---|
| Clean build (editor target) | ✅ PASS |
| Compile fix verified | ✅ PASS |
| One canonical world loads | ✅ PASS (0 errors) |
| Safe-save API stub | ✅ in place (store = M2 work) |
| Version-control baseline + tag | ✅ |
| No legacy zombies (vendor runtime in baseline) | ✅ WorldBLD explicitly disabled |
| From-scratch rebuild reproducibility | ✅ **PASS** — Binaries + Intermediate deleted, full rebuild succeeded (44 actions, 202.89 s, exit 0) |

**Next:** M2 — the four-block playable slice. First engineering steps: save store behind `UDecorumCoreSubsystem`, player/pawn + movement, then the D30 receiving scene and the Stone Auto purchase loop.
