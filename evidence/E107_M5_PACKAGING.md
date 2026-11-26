# E107 — M5 started: packaging found editor-only APIs in runtime code — VERIFIED (fix), package still cooking

**Status: fixes VERIFIED in the editor build; the packaged build has not finished yet.**

## 1. Why packaging first
M5 is gold/certification. The single most valuable gold item this machine can actually check is **a packaged build that starts and finds its content** — everything else in the editor can work while shipping is broken.

## 2. Two shipping bugs found immediately
```
DecorumCar.cpp(158): error C2039: 'SetActorLabel': is not a member of 'APawn'
DecorumGameMode.cpp(1543): error C2039: 'GetActorLabel': is not a member of 'AStaticMeshActor'
```
Both are **editor-only** APIs. They compile in the editor target and do not exist in a cooked build — exactly the class of defect that only packaging reveals. Fixed with `#if WITH_EDITOR` (the game-mode fallback uses `GetName()` so the material-fixup logging still works in shipping).

## 3. A second, silent shipping bug fixed in config
The screenplay and casting table are read as **loose files**:
```
FPaths::Combine(FPaths::ProjectContentDir(), TEXT("Story/screenplay_rev004.json"))
FPaths::Combine(FPaths::ProjectContentDir(), TEXT("Story/casting.json"))
```
A packaged build only ships referenced assets, so both would have been **missing** — the game would have launched with no dialogue and no cast, silently. `Config/DefaultGame.ini` now declares:
```
[/Script/UnrealEd.ProjectPackagingSettings]
+DirectoriesToAlwaysStageAsNonUFS=(Path="Story")
```
Non-UFS keeps them as real files, which `FFileHelper` needs.

## 4. Package status — honest
```
BuildCookRun … -build -cook -stage -pak -archive
cook: 1869 / 1899 packages, stalled on shader permutations (car paint/translucency)
```
The cook has been running ~35 minutes and is stuck on the last 30 packages with repeated shader-compile waits. **Not yet verified**: staged tree, `Story/*.json` presence, packaged launch.

## 5. M5 plan written
`requirements/M5_GOLD_PLAN.md` — 10 verifiable items with status, plus the items that **cannot** be done here:
- PlayStation TRC and Xbox XR certification: **no dev kits, no platform SDKs** — blocked, not pending
- platform achievements/entitlements/save-data APIs: depend on the above
- suspend/resume: console-only contract
- storefront metadata/ratings, voice/music licensing: creator-side

## 6. State
```
SUITE   14/14 · EXIT CODE 0
ALLCAST 38/38 chapters, 83/83 scenes (unchanged)
PACKAGE in progress (1869/1899), unverified
```

## Files
- `Source/Decorum/Private/DecorumCar.cpp`, `DecorumGameMode.cpp` — `WITH_EDITOR` guards
- `Config/DefaultGame.ini` — Story staged as Non-UFS
- `requirements/M5_GOLD_PLAN.md`
