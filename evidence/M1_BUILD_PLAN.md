# DECORUM — M1 Build Plan (the moment Unreal reopens)

**Gate (blueprint M1):** a clean, reproducible UE 5.8.3 build from pinned inputs; **one canonical world**; **safe saves**; version control; a second machine can restore it. No polish, no content production — only a foundation that cannot corrupt a player.

**Preconditions (all must hold before step 1):** reference set signed off (only the ChatGPT board approval is outstanding) · creator says go · pinned toolchain verified (done: UE 5.8.3 CL 58210709, VS 2026 18.9, MSVC 14.50.35717, SDK 10.0.26100.0).

---

## Step 1 — Module scaffold (fresh code, bottom-up)
Create per blueprint doc 02's module graph. **Minimal compilable skeletons first** — empty subsystem classes, no gameplay.

```
Source/
├── Decorum.Target.cs              (game target: Win64, Development/Shipping)
├── DecorumEditor.Target.cs        (editor target)
├── Decorum/                       (game module — composition root)
│   ├── Decorum.Build.cs           deps: Core, CoreUObject, Engine, + all six runtime modules
│   ├── Decorum.h / .cpp
├── DecorumCore/                   deps: Core, CoreUObject, Engine, GameplayTags, GameplayAbilities, SQLiteCore
│   ├── Public/DecorumCoreSubsystem.h      (UGameInstanceSubsystem: Execute(commandId, expectedRevision, logicalTick, payload), ID registry, simulation clock, transaction service)
│   ├── Private/DecorumCoreSubsystem.cpp   (M1: open save slot, allocate IDs, commit no-op transactions)
├── DecorumWorldSim/               deps: DecorumCore + Engine
├── DecorumEconomy/                deps: DecorumCore
├── DecorumNarrative/              deps: DecorumCore, DecorumWorldSim, DecorumEconomy
├── DecorumVehicles/               deps: DecorumCore, DecorumWorldSim, DecorumEconomy, ChaosVehiclesPlugin
├── DecorumUI/                     deps: the six runtime modules + UMG, Slate, CommonUI
└── DecorumEditorTools/            editor-only: the six runtime modules
```
Update `Decorum.uproject` with the module list **only after** the scaffold compiles in the editor target. Keep WorldBLD/Python/MCP out of the runtime list.

## Step 2 — Config profiles
- `Config/DefaultEngine.ini`: default map `L_Ardent_Metropolitan` (already set); Lumen GI/reflections + VSM on; split **tested device profiles** from editor conveniences (the legacy low-memory overrides do not return by default).
- `Config/DefaultGame.ini`: project identity/version.
- Save namespace config: **QA/automation saves in a separate namespace from player saves** — the legacy auto-run's save deletion is forbidden by design.

## Step 3 — Save system design (before any gameplay)
- Single writer, stable command IDs, integer-cents ledger, atomic commit of ledger+ownership+branch.
- Two validated generations; interrupted-write test must always leave a loadable old or new generation.
- Player/test profile isolation enforced in the save adapter.
- Fixture set: duplicate command retry, storage-full, corrupt generation, legacy import stub.

## Step 4 — Source control
- Project already initialized (git + LFS attributes committed). For team scale, the blueprint default is P4 (Helix) `//Decorum/main` + private `decorum-pipeline` git. Decision deferred to team size; **git baseline now is the safety net**.
- Binary lock: `.uasset/.umap/.ubulk/.uexp/.uptnl/.blend/.fbx/.psd/.tif` are LFS/lockable (already configured).
- Commit the scaffold + configs as the M1 baseline; tag it `m1-baseline`.

## Step 5 — Clean builds
```
Build.bat DecorumEditor Win64 Development -Project=...\Decorum.uproject -WaitMutex
Build.bat Decorum Win64 Development        -Project=...\Decorum.uproject -WaitMutex
Build.bat Decorum Win64 Shipping           -Project=...\Decorum.uproject -WaitMutex
RunUAT.bat BuildCookRun -project=... -noP4 -platform=Win64 -clientconfig=Shipping -build -cook -stage -pak -iostore -archive -archivedirectory=<new dir> -unattended -utf8output
```
Record: UBT selected toolchain, warnings/errors, exe SHA-256, cook log digest, artifact size.

## Step 6 — Editor verification (second boot)
- Open the project; start PIE through the editor's own Play control (not scripts).
- Load `L_Ardent_Metropolitan`; record missing-reference list (expected: `BP_ArdentSportsCar` — vehicles were purged with the reset and return as fictional bodies in M2).
- Confirm ordinary saves are untouched; confirm the QA namespace is separate.

## Step 7 — M1 acceptance evidence (what closes the gate)
| Check | Pass condition |
|---|---|
| Build reproducibility | Second clean machine/checkout builds Development + Shipping from the same commit |
| Portable cook | Cooked package runs with no editor, no vendor login, offline |
| One world | One saved world owns geography/actors on the normal route |
| Safe saves | Interrupted-write fixture leaves loadable old or new state; player slots untouched |
| Version control | Restore from the tagged baseline reproduces the inputs |
| No legacy zombies | Zero WorldBLD runtime modules in the shipped dependency list; no auto-run touching story saves |

**Estimated M1 shape:** 1–2 days of engineering for scaffold+configs+builds if the toolchain behaves; the save fixture work is the substantive part. Everything after M1 (M2 slice) is where content begins.

## Explicit non-goals for M1
No gameplay, no vehicles, no interiors, no AI, no city expansion, no polish. If it appears in M1, it exists only to prove the foundation.
