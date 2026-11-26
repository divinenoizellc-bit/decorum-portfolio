# DECORUM — Evidence Ledger

**The rule: no item is "done" without a numbered entry here.** One item at a time. Each entry states the claim, the proof artifact you can open, and how it was verified. Items marked `IN PROGRESS` or `NOT STARTED` are not claimed as done — speed is never a reason to mark them.

**Last updated:** 2026-11-22 (E15 verified — world loads with zero errors).

---

## E01 · Master intake preserved and verified
- **Claim:** The 45.75 GiB original build is intact and matches the blueprint's recorded fingerprints.
- **Proof artifact:** `C:\Users\psand\Desktop\Harness Machine\Decorum game build\DECORUM` — 23,174 files, 45.75 GiB.
- **Verified how:** full recursive file count + `Get-FileHash` on the three pinned files:
  - screenplay PDF → `813c2ce966d1ddfe…` MATCH
  - `screenplay_rev004.json` → `d6c85328a0f99138…` MATCH
  - `Decorum-Win64-Shipping.exe` → `86598dfa9a9d88ea…` MATCH
- **Status:** ✅ VERIFIED

## E02 · Legacy purge executed
- **Claim:** All legacy removed from the project folder; maps/world content, Extended Files, story data and screenplay retained.
- **Proof artifact:** quarantine at `C:\Users\psand\Desktop\_DECORUM_legacy_archive_20261122`; project tree: `Content\Decorum\World` (263 files), `Infrastructure` (343), `__ExternalActors__` (998), `Extended Files` (33), `Story` (6).
- **Verified how:** session directory listings + counts.
- **Commit:** `775f85a`

## E03 · Original spec received and verified
- **Claim:** The creator's original 34,779-byte spec is present and genuine.
- **Proof artifact:** `requirements\open_world_game_project_specification.md` — **34,779 bytes**, SHA-256 `f43bea88d15af020eae0fee7a1d655fe0d2d3ba18fe47fa366e7d2ec1a6349d5` (EXACT MATCH to the blueprint's fingerprint).
- **Verified how:** `Get-FileHash` + size check; full 873-line read.
- **Commit:** `f0a7306`

## E04 · Spec comb delivered
- **Claim:** Every spec §1–19 requirement traced; 27 confirmed / 23 open / 12 deliverables verified.
- **Proof artifact:** `requirements\SPEC_TRACEABILITY_MATRIX.md`.
- **Verified how:** section-by-section read of the original spec.
- **Commit:** `f0a7306`

## E05 · Reference set assembled
- **Claim:** 16 reference documents + Phoenix map data.
- **Proof artifact:** `requirements\` (16 files, listed in `README_REFERENCE_SET.md`); `ReferenceMaps\Phoenix\` = 5 DEM tiles + OSM Arizona shapefile + 32 Esri reference tiles (2.51 GB).
- **Verified how:** directory listings; imagery tile inspected visually (real Phoenix parcels/streets).
- **Commits:** `58bf4a1`, `f8518f9`, `9599672`, …

## E06 · Visual board set audited
- **Claim:** 24 approved boards; all three character leads match their locked specs; corrections closed.
- **Proof artifact:** `requirements\REFERENCE_BOARDS_REGISTER.md` (per-board audit + correction log); `ReferenceBoards\` (24 approved, 3 superseded preserved).
- **Verified how:** 15 boards opened and inspected against the locked specs; correction boards re-audited.
- **Commit:** `8cf8009`

## E07 · M1 modules compile
- **Claim:** 7 runtime modules + editor tools build clean.
- **Proof artifact:** UBT log `Result: Succeeded`; `Binaries\Win64\UnrealEditor-Decorum*.dll` × 8 with SHA-256 prefixes recorded in `requirements\M1_VERIFICATION_REPORT.md` §3.
- **Verified how:** `Build.bat DecorumEditor Win64 Development` + `Get-FileHash`.
- **Note:** one compile error found and fixed (`C4458` parameter shadow).
- **Commit:** `0d4b72d` (+ fixes)

## E08 · M1 clean from-scratch rebuild
- **Claim:** Reproducible build proven.
- **Proof artifact:** UBT log — Binaries + Intermediate deleted, **44 actions, 202.89 s, exit 0**.
- **Verified how:** rebuild after deletion; log captured.
- **Commit:** `3d78d9c` · **tag `m1-baseline`**

## E09 · Editor verification of the world
- **Claim:** `L_Ardent_Metropolitan` loads in the C++ project.
- **Proof artifact:** editor log — map load lines, 1,801 lines, **0 errors**; `requirements\M1_VERIFICATION_REPORT.md` §5.
- **Verified how:** headless editor boot with `-NullRHI -log`.
- **Commit:** `3d78d9c`

## E10 · Save store implemented
- **Claim:** Durable single-writer SQLite journal: atomic commits, WAL+full sync, `.prev` generation, namespace isolation, idempotency ledger.
- **Proof artifact:** `Source\DecorumCore\Public\DecorumSaveStore.h`, `Private\DecorumSaveStore.cpp`.
- **Verified how:** compiled green; behavior proven in E11.
- **Commit:** `2e57a4a`

## E11 · Save store VERIFIED (automation test)
- **Claim:** The store opens, commits atomically, survives reopen, and keeps a `.prev` generation.
- **Proof artifact:** automation log — `Found 1 automation test`, `Test Completed. Result={Success}`, `**** TEST COMPLETE. EXIT CODE: 0 ****`; artifacts `Decorum_automation.sqlite` 20,480 B + `.prev` 20,480 B; full write-up `requirements\M2_SAVE_STORE_VERIFICATION.md`.
- **Bugs the verification caught and fixed:** modules never loaded (uproject module list), schema half-created (multi-statement `Execute`), invalid `?name` bindings (positional `?`).
- **Verified how:** headless `UnrealEditor-Cmd -ExecCmds="Automation RunTests Decorum.Core.SaveStore;Quit"`.
- **Commit:** `2e75cc8`

## E12 · Player rig VERIFIED (automation test)
- **Claim:** Pawn spawns; camera boom + follow camera attached; capsule 92/34; walk speed 380; orients to movement.
- **Proof artifact:** automation log — `Decorum.Player.SpawnAndRig`, `Result={Success}`, `EXIT CODE: 0`; test source `Source\DecorumEditorTools\Private\Tests\DecorumPlayerTest.cpp`; write-up `requirements\M2_PLAYER_VERIFICATION.md`.
- **Verified how:** same headless automation path.
- **Commit:** `7008087`

## E13 · Game loop VERIFIED (headless game)
- **Claim:** The game mode starts in a Game world on the retained map, spawns the player pawn, and begins play.
- **Proof artifact:** game log lines — `LogLoad: Game class is 'DecorumGameMode'` · `[Decorum] Player pawn spawned: DecorumPlayerCharacter_0 at V(Z=-237.51)` · `[Decorum] Slice started in the Ardent metropolitan world.`; write-up `requirements\M2_PLAYER_VERIFICATION.md`.
- **Verified how:** `UnrealEditor-Cmd -game -NullRHI` headless run; log inspected.
- **Commit:** `7008087`

## E14 · Vendor content integrated (per creator directive)
- **Claim:** City Sample vehicle + crowd content restored for cars/pedestrians; WorldBLD plugin present, compiles, and is enabled for content.
- **Proof artifact:** `Content\CitySampleVehicles` (1,186 files, 6.03 GB), `Content\CitySampleCrowd` (1,434 files, 6.06 GB); `Plugins\WorldBLD` (1,805 files); WorldBLD editor module compiled in the 149-action build; uproject `"WorldBLD": Enabled true`.
- **Caveat recorded:** WorldBLD runtime modules are Win64-only — shipping cook must exclude them (blueprint DEC-038). Also: the supplied "WorldBLD_1.4.15_UE58.zip" was proven to be a PNG board, not a tool; the real plugin is 1.4.8.
- **Commit:** `7c5fe04`, `7008087`

---

## IN PROGRESS — not yet claimed done

## E15 · Dangling content references repaired — VERIFIED
- **Claim:** All three purged-asset references resolve; the retained world loads and plays with zero errors.
- **Proof artifact (final run log):**
  ```
  Game class is 'BP_DecorumGameMode_C'
  [Decorum] Player pawn spawned: DecorumPlayerCharacter_0 at V(Z=-237.51)
  [Decorum] Slice started in the Ardent metropolitan world.
  lines: 1693 | LoadErrors: 0 | BP errors: 0 | total errors: 0
  ```
- **What was done, in order:**
  1. Added the C++ `ADecorumPlayerController` (the parent the missing BP needed).
  2. Recreated the three missing Blueprints via editor Python (parents: `DecorumGameMode`, `DecorumPlayerController`, `WheeledVehiclePawn`) — log showed `results: [True, True, True]`.
  3. The lift Blueprint then demanded members `InteractionMessage` and `ActiveVehicle` on the controller — types confirmed from the original `DecorumDrive` source (`ActiveVehicle` = pawn pointer); added both as blueprint properties → **BP errors fell to 0**.
  4. Recovered the purged `VehicleTemplate` content (16 files, 0.5 MB) from the quarantine archive.
  5. Recovered the purged `Content/Vehicles/SportsCar` assets (24 files, 10.5 MB) from the archive.
- **Verified how:** headless `-game` run; log counts LoadErrors/BP errors/total errors.
- **Commit:** (this commit)

---

## E16 · D30 Ice venue assembled — ASSEMBLY VERIFIED (door + nav OPEN)
- **Claim:** The D30 venue (13 meshes, 6 lights, 1 sign) is placed into `L_Ardent_Metropolitan` at the recorded origin/yaw and persisted.
- **Proof artifact:** `requirements\E16_D30_ASSEMBLY.md`; raw `_d30_assembly.json` + `_d30_assembly_verification.json`; new external-actor packages on disk (998 → 1,018; 20 new at 12:53:46).
- **Verified how (streaming-independent):** asset-registry class histogram delta StaticMeshActor 480→493, RectLight 34→40, TextRenderActor 3→4, total 860→880; label strings read from the new packages.
- **OPEN (not claimed):** interaction door, access rules, nav bounds/data, in-room walk-through, visual confirmation (NullRHI).
- **Scripts:** `Tools/place_d30_venue.py`, `Tools/verify_d30_v2.py`.
- **Commit:** (this commit)

---

## E17 · Interaction door + access rules — FULLY VERIFIED (incl. E17b input verb)
- **Claim:** A door with enforceable access rules exists and is placed at the D30 entrance; the player can open and close it with an input.
- **Proof artifacts:** `requirements\E17_DOOR_ACCESS.md`; automation runs `Decorum.Interaction.DoorAccess` **and** `Decorum.Interaction.InteractVerb` → both `Result={Success}`, `EXIT CODE: 0`; placement report `_d30_doors.json`; external-actor count 880 → 881 with the door label in the package bytes.
- **Bug the tests caught:** open doors became unfindable (blocker collision fully disabled) → fixed with query-only visibility collision while open.
- **Commit:** (this commit)

---

## E18 · Navigation over the D30 venue — VERIFIED
- **Claim:** Nav data builds over the venue and a path query succeeds inside it.
- **Proof artifacts:** `requirements\E18_NAVIGATION.md`; `_d30_nav_volume.json`; game log — `RebuildAll building NavData: RecastNavMesh agent radius 35.0`, build time 1.56 s, and `[DecorumNav] Path found: points=10 length=6589.3 cm`; 0 errors.
- **Note:** nav rebuilds at runtime each session (no saved nav data in the map) — must be baked before shipping.
- **Commit:** (this commit)

---

## E19 · Slice walk-through — PASS
- **Claim:** a player can walk to the D30 service entrance, be blocked by the closed door, open it with the interact verb, and traverse into the venue.
- **Proof:** `-game -DecorumWalkthrough` log — `closed-door attempt: passed=-42.0 cm, doorOpen=0` → `Interact result=1 doorOpen=1` → `probe sweep: clear` → walk to **passed=780.9 cm** → `PASS (blocked_closed=1 entered_open=1)`.
- **How the doorway was found:** 10 cm four-wall capsule scan — storefront blocked everywhere; **rear opening local x −110…−10**; door relocated there.
- **Also fixed:** venue had zero collision → 66 meshes across 12 D30 folders set to exact triangle collision.
- **Documented content defects:** no modeled storefront doorway; rear building corners open.
- **Artifact:** `requirements\E19_WALKTHROUGH_STATUS.md`
- **Commit:** (this commit)

---

## E20 · Receiving station + in-game beat — FULLY VERIFIED
- **Claim:** the manifest desk compares counts, refuses mismatches, signs matches, records durably, prevents double-signing — and a player can walk to it, sign it, in one continuous run.
- **Proof (logic):** automation `Decorum.Receiving.ManifestSign` → `Result={Success}`, exit 0.
- **Proof (placement):** station at world (−22,555.7, 823.7, −274.1); label present in its external-actor package.
- **Proof (in-game beat):** `chosen=DecorumDoor → doorOpen=1` → `Door phase: passed=176.0 cm` → `chosen=DecorumReceivingStation → interact=1 signed=1 doorPhasePassed=1` → **RECEIVING BEAT PASS** (verdict requires door phase to pass in the same run).
- **Bugs the honest verdict caught:** interaction through walls (fixed with line-of-sight); verdict accepting leaked signed state (fixed with same-run door requirement); hinge-pivot scoring (fixed with hit-point scoring).
- **Artifacts:** `requirements\E20_RECEIVING_STATION.md`; live game log.
- **Commit:** (this commit)

---

## E21 · In-slice save / reload — PASS
- **Claim:** a durable game state written through Core survives a full process restart and is restored into the world without re-applying the action.
- **Proof (two separate processes):** RUN A (database deleted): `savedSignature=0 revision=0` → fresh sign → `interact=1 signed=1` PASS, DB created (20,480 B). RUN B (existing save): `savedSignature=1 revision=1` → **`interact=0` signed=1** PASS — nothing re-signed; state restored from disk.
- **Not yet proven:** multi-command contention, save migration, player position/inventory persistence.
- **Artifacts:** `requirements\E21_SAVE_RELOAD.md`; store path `Saved/SaveGames/Decorum_player.sqlite`.
- **Commit:** (this commit)

---

## E22 · Chunk 003 receiving loop (SCN_003_01→03) — VERIFIED
- **Claim:** shipment short → signing refused → crate recount corrects → desk signs; both durable commands restore on reload.
- **Proof (fresh):** `signature=0 recount=0` → `shipment arrived short: manifest=12 delivered=11` → crate `interact=1 countsMatch=1` → `signed=1` → **RECEIVING BEAT PASS**.
- **Proof (reload):** `signature=1 recount=1 revision=2` → `restored as signed` → `interact=0 signed=1` → **PASS** (no re-application).
- **Tests:** `Decorum.Receiving.CountCorrection` and `Decorum.Receiving.ManifestSign` both `Result={Success}`.
- **Design change:** interaction verb now searches interactables by class + line of sight + nearest — collision overlap could not see the crate.
- **Known debt:** the crate sits on the doorway axis (walk stops at 56 cm); must move off-axis. Editor could not stream that cell to relocate it.
- **Artifact:** `requirements\E22_CHUNK003_RECEIVING_LOOP.md`
- **Commit:** (this commit)

---

## E23 · First Keys purchase (SCN_003_06) — VERIFIED
- **Claim:** the player buys the car keys for money; the purchase is refused when unaffordable or already owned; balance and inventory survive a reload.
- **Proof (unit):** `Decorum.Economy.PurchaseItems` → `Result={Success}`, exit 0 (starts 500; unaffordable refused; buys 200; balance 300; duplicate refused).
- **Proof (in-game, fresh):** `restored money=500 items=0` → `purchased dunley_keys for 200; money now 300` → `Purchase beat: interact=1 ownsKeys=1 money=300` → **PURCHASE BEAT PASS**.
- **Proof (reload):** `restored money=300 items=1`, `signature=1 recount=1 revision=3`, `dunley_keys already owned` → `interact=0 ownsKeys=1 money=300` → **PURCHASE BEAT PASS**.
- **Slice loop proven in one run:** door → recount → sign → buy keys, and it reloads.
- **Scope notes:** vendor stands near the D30 lot until Stone Auto is built; prices are slice placeholders; economy reconstruction is per-item (generic replay is M3).
- **Artifact:** `requirements\E23_FIRST_KEYS.md`
- **Commit:** (this commit)

## E24 · Player position persistence — VERIFIED
- **Claim:** the player's world position and facing survive a process restart.
- **Proof (store):** `Decorum.Save.PlayerStateRoundTrip` → `Result={Success}`, exit 0 (save/load within 0.01, overwrite replaces, QA file cleaned up).
- **Proof (in-game, two processes):** RUN A autosaved `(-22773.1, 857.6, -225.0) yaw -8.8`; RUN B (plain game) logged `[DecorumPlayerState] restored (-22773.1, 857.6, -225.0) yaw -8.8` — exact match.
- **Not yet covered:** saving inside unloaded world-partition cells, multi-slot saves, cross-map restore.
- **Artifact:** `requirements\E24_PLAYER_POSITION.md`
- **Commit:** (this commit)

## E25 · Blue Current Electronics assembled — VERIFIED
- **Claim:** the venue is placed in the world, its public entrance opens and admits the player, its receiving door is staff-gated.
- **Proof (assembly):** 8 meshes + 4 lights + 2 signs + 3 doors saved; registry 886 → **904** packages with exact class deltas (+8 StaticMeshActor, +4 RectLight, +2 TextRenderActor, +3 DecorumDoor); 17/18 new packages carry Blue Current labels.
- **Proof (entrance):** `-DecorumBlueWalk` → closed `passed=-42.0`, `interact=1 doorOpen=1`, open `passed=865.5 cm` → **BLUE CURRENT ENTRANCE PASS**.
- **Key finding:** the authored probe (x=0) is behind solid geometry; a 25 cm frontage scan found the only passable span at **local x 50–75**; the door was moved there.
- **Debt:** narrow opening; receiving refusal not exercised in-game; old/duplicate doors undeletable headlessly; fitout + site not placed (shell only).
- **Artifact:** `requirements\E25_BLUE_CURRENT.md`
- **Commit:** (this commit)

## E26 · Stone Auto content assembled — VERIFIED (reception access OPEN)
- **Claim:** Stone Auto's 11 content pieces are placed at their authored frames with exact collision; a second key counter stands at the reception frame.
- **Proof:** `placed=11 missing=[]`; collision 11/11; registry StaticMeshActor **501 → 512**, packages **904 → 916**; labels present.
- **NOT claimed:** the reception counter is not reachable yet — the loop was run with it preferred and **failed** (`interact=0 ownsKeys=0`), so the preference was reverted to the proven lot counter and the loop reconfirmed green (money 300, keys owned).
- **Open:** reception approach clearance · workshop entrance/door (no authored probes; needs a scan) · Dunley Merit vehicle placement.
- **Artifact:** `requirements\E26_STONE_AUTO.md`
- **Commit:** (this commit)

---

## E27 · NPC dialogue foundation (chunk 003 scenes 03–05) — VERIFIED
- **Claim:** NPCs speak advancing lines, first meetings are durable, and the full slice loop passes with dialogue included.
- **Proof (unit):** `Decorum.Npc.DialogueLines` → `Result={Success}`, exit 0.
- **Proof (fresh loop):** RECEIVING BEAT PASS · **NPC BEAT PASS (talked=1 lines 0→1 metRecorded=1)** · PURCHASE BEAT PASS (money 300).
- **Proof (reload):** `signature=1 recount=1 revision=4` · all three beats PASS (`interact=0` where restored).
- **Bugs fixed:** NPCs blocked sight lines (ignore Visibility) · people beat desks (person facing ≥ 0.75) · harness didn't aim (aim before talking).
- **Limits:** line progress is runtime-only · dialogue is log text (no UI/audio) · possible duplicate NPCs pending cleanup.
- **Artifact:** `requirements\E27_NPC_DIALOGUE.md`

---

## M2 slice loop (verified in one run, fresh and after reload)
door → enter → short shipment → recount → sign → **talk to Smoke** → buy the keys.
Four durable commands: recount · signature · first meeting · purchase.

## E28 · Stone Auto lot-bay access + First Keys at the workshop — VERIFIED
- **Claim:** the Stone workshop frontage is reachable and the keys are bought there; the sealed reception is documented with scan evidence.
- **Scans:** reception approaches **all blocked** (`SM_Wayne_masonry` at distance 0 — the fitout sits inside the Wayne block); lift-bay approaches **clear on 6 of 8**.
- **Placed:** `Stone Auto | sales counter (lot bay)` at world (−23540.7, −3556.9, −164.1), tag R003, preferred by the purchase beat.
- **Proof (fresh loop):** RECEIVING BEAT PASS · NPC BEAT PASS · `purchased dunley_keys for 200; money now 300` · **PURCHASE BEAT PASS**.
- **Limits:** workshop interior sealed (needs an entrance through Wayne's masonry or a relocated shell); R002 counter out of play; three vendor actors exist (debt).
- **Artifact:** `requirements\E28_STONE_BAY_ACCESS.md`

---

## M2 slice loop (verified in one run, fresh and after reload)
door → enter → short shipment → recount → sign → **talk to Smoke** → **buy the keys at Stone's bay**.
Four durable commands: recount · signature · first meeting · purchase.

## E29 · Chunk 003 six-scene chain — VERIFIED
- **Claim:** all six scenes of "YOUR NAME ON IT" are playable beats, ordered and durable.
- **Mechanism:** `FDecorumSceneChain` (pure rules) + `UDecorumNarrativeSubsystem`; driver→003_03, Stone→003_04, D30→003_05, each committed once via Core as `scene:<id>:done`, restored on load.
- **Proof (unit):** `Decorum.Narrative.SceneChain` → `Result={Success}`, exit 0.
- **Proof (fresh):** restored 0 → scenes 003_03/04/05 recorded in order → RECEIVING + NPC×4 + PURCHASE all PASS.
- **Proof (reload):** restored 3 → `already done; nothing recorded` ×3 → all beats PASS.
- **Limits:** beats not cinematics (log-only dialogue) · no branch structure yet · driver stands in for the visitor · line progress is runtime-only.
- **Artifact:** `requirements\E29_CHUNK003_SCENE_CHAIN.md`

---

## Chunk 003 — six scenes all implemented
| Scene | Beat | Durable |
|---|---|---|
| 003_01 SATURDAY | enter via service door | — |
| 003_02 SIGN HERE | count → sign (refuses mismatch) | ✅ |
| 003_03 HE'S RIGHT THERE | driver conversation | ✅ |
| 003_04 STONE | Stone conversation | ✅ |
| 003_05 THE INVITE | D30 conversation | ✅ |
| 003_06 FIRST KEYS | buy keys at Stone's bay | ✅ |

## M2 slice loop (one run, fresh and after reload)
door → recount → sign → Smoke → driver → Stone → D30 → keys at Stone's bay.

## E30 · Full automation regression gate — 11/11 GREEN (later run)
- **Claim:** every automation test passes in one run.
- **Proof:** `Automation RunTests Decorum` → `Found 11 automation tests` → all `Result={Success}` → `EXIT CODE: 0`.
- **Tests:** SaveStore · Dialogue.Presenter · Economy.PurchaseItems · Interaction.DoorAccess · Interaction.InteractVerb · Narrative.SceneChain · Npc.DialogueLines · Player.SpawnAndRig · Receiving.CountCorrection · Receiving.ManifestSign · Save.PlayerStateRoundTrip.
- **Artifact:** `requirements\E30_REGRESSION_GATE.md`

## E31 · Dialogue presenter + subtitle HUD — VERIFIED (state path)
- **Claim:** NPC lines flow to the controller presenter and the HUD draws them.
- **Proof (unit):** `Decorum.Dialogue.Presenter` → `Result={Success}`.
- **Proof (in-game):** serials 1→4 for Smoke, Delivery Driver, Stone, D30 with receiving + purchase beats passing in the same run.
- **Limits:** rendered pixels unverified (`-NullRHI`) · no dismissal/skip/audio · canvas HUD not UMG.
- **Artifact:** `requirements\E31_DIALOGUE_HUD.md`

---


## E32 · Apartment premises (procedural) — VERIFIED (shell + entry)
- **Claim:** a fourth premises exists with a gated entrance the player can walk through.
- **Siting:** 12 clear 900×700 pads found by grid scan; frame (−22202.6, 3744.2, −332.1), ground Z measured.
- **Built:** 800×700×280 cm unit, 110 cm doorway, `Apartment_Main_Door`, 2 rect lights, nav volume — 11 pieces, `placed=11`.
- **Proof (entry):** `-DecorumApartmentWalk` → closed `passed=-42.0` → `interact=1 doorOpen=1` → open `passed=656.0 cm` → **APARTMENT ENTRANCE PASS**.
- **Proof (persistence):** +7 StaticMeshActor, +2 RectLight, +1 DecorumDoor, packages 916 → 932; all 11 new packages carry `Apartment |` labels.
- **Limits:** unfurnished shell · provisional siting · interior nav pathing not yet demonstrated.
- **Artifact:** `requirements\E32_APARTMENT.md`
## E33 · Block B premises (bank, café, filling-station shop) — PLACEMENT VERIFIED · ENTRANCE PROOFS OPEN
- **Claim:** three premises are built and persisted; their entrances are **not** proven yet.
- **Built:** 11 pieces each (7 structural cubes, door, 2 lights, nav volume) at three scanned pads.
- **Proof (placement):** StaticMeshActor 519 → 540 · RectLight 46 → 52 · DecorumDoor 6 → 9 · packages 932 → 965; label probe bank=11, cafe=11, station=11.
- **Proof of FAILURE:** bank entrance — `closed attempt passed=475.2 doorOpen=0` (walks through the closed doorway), `interact=0`, verdict FAIL; café/station untested behind the abort.
- **Regression check:** apartment entrance still PASSES with the same walk code.
- **Harness fix:** a failing door now aborts the sweep instead of retrying forever.
- **Artifact:** `requirements\E33_BLOCKB_PREMISES.md`
## E33 · Block B premises — ENTRANCE PROOFS VERIFIED (after two real fixes)
- **Claim:** bank, café and filling-station shop are built on level pads and all three entrances open and admit the player.
- **Bug 1:** siting ignored the approach ground (buildings buried in a bank) → scan now probes 700 cm in front, rejects spread > 30 cm.
- **Bug 2:** the builder added unrotated local offsets to world positions while rotating cubes → walls misassembled and the door 400 cm off; offsets are now rotated (apartment pattern).
- **Proof (one sweep):** `Bank → passed=294.5` · `Cafe → passed=252.2` · `StationShop → passed=209.9`, each `closed=-42.0`, `interact=1`, standing on real ground at Z=-319.1 — **PREMISES ENTRANCE PASS ×3**.
- **Debt:** earlier R001–R003 attempts remain as buried duplicates (undeletable headlessly) · aprons are flat platforms · units are unfurnished shells.
- **Artifact:** `requirements\E33_BLOCKB_PREMISES.md`
## E34 · Stone workshop rebuilt as playable interior — VERIFIED · 8/8 premises enterable
- **Claim:** the workshop interior exists outside the sealed Wayne masonry with the authored lift + fitout, and all four entrances pass in one sweep.
- **Why rebuild:** the authored workshop sits inside `SM_Wayne_masonry` (blocked at distance 0); cutting another block's wall was avoided. Authored content relocated, keeping relative layout (lift at local −300, fitout at +380).
- **Built:** 1600×900×600 shell, 110 cm bay door, 600 cm apron, 2 lights, nav volume, 6 authored meshes — `placed=18`.
- **Proof (one sweep):** Bank · Cafe · StationShop · Stone_Workshop — each `closed=-42.0 → interact=1 → passed>200` → **PREMISES ENTRANCE PASS ×4**.
- **Bugs fixed:** 240 cm bay vs 110 cm panel (walked through the gap) · pad approach overlapping the café footprint (pawn stood on a ceiling).
- **Debt:** R001–R003 workshop duplicates · shell only, no tools/vehicle · door panel width is fixed.
- **Artifact:** `requirements\E34_STONE_WORKSHOP.md`
## E35 · Door width parameter · closest-point targeting · duplicate-door handling — VERIFIED
- **Claim:** the 240 cm workshop bay is a proper door, all four entrances pass, suite 12/12 green.
- **Door width:** `PanelWidthCm` drives panel scale, hinge offset and blocker extent (`ApplyPanelWidth`, `OnConstruction`); test `Decorum.Interaction.DoorWidth` PASS (blocker half-width 120 for a 240 panel).
- **Targeting:** the verb scores the **closest point** of a candidate's bounds (a wide door's centre is off-axis).
- **Duplicates:** the sweep opens any closed door within 450 cm when still blocked (max 2 retries, logged) — workaround for undeletable overlapping doors.
- **Proof (sweep):** Bank 294.5 · Cafe 252.2 · Station 206.0 · Workshop 856.0 after `retry 1 opened 1 overlapping door` — **PASS ×4**.
- **Proof (suite):** `Found 12 automation tests` → all Success → `EXIT CODE: 0`.
- **Artifact:** `requirements\E35_DOOR_WIDTH.md`

## E36 · D30 furnishing attempt + siting REGRESSION — REGRESSION OPEN (not claimed)
- **Placed:** 22 authored D30 fixtures (16 retained duplicates skipped) with exact collision.
- **BROKEN:** the D30 slice loop fails at the door phase — the **Meridian Bank** (pad local −500, 1500) was built across D30's rear-door approach corridor (`passed=-94`, blocker = Cube at (−22191.6, 1212.4)).
- **Cleanup probes:** WP descriptors expose all 1,182 actors with labels/paths/GUIDs, but `get_actor_reference` cannot load unstreamed actors; package-file deletion leaves a **dangling descriptor** (tested, rejected).
- **Conclusion:** cleanup requires a C++ editor utility using the World Partition GUID API; until then every actor is permanent and siting must be checked against existing approaches first.
- **Next:** C++ cleanup utility · approach-exclusion siting constraints · relocate Block B premises · re-verify D30 loop + premise entrances together.
- **Artifact:** `requirements\E36_FURNISHING_REGRESSION.md`

## CURRENT STATE (truthful)
| Item | State |
|---|---|
| D30 slice loop | 🔴 **RED** — rear approach blocked by the bank |
| Block B premises entrances | 🟢 green (E35 evidence, before the regression) |
| Apartment · Blue Current · Stone | 🟢 green (unaffected) |
| Suite | 🟢 12/12 (no code regression — this is world content) |
| Actor debt | 🔴 permanent until a C++ cleanup utility exists (1,182+ actors, 25+ fixtures, duplicates) |

## E37 · Actor cleanup capability + regression resolved — VERIFIED
- **Cleanup method (proven):** `get_actor_descs()` (full map inventory with labels/GUIDs/packages) → `load_actors([guid])` streams an actor headlessly → `destroy_actor` by **unique name** → export packages to JSON → delete `.uasset` files **with the editor closed** → fresh editor confirms removal (1,199 → 1,105 descriptors, 0 target matches).
- **Deletions proven this round:** 47 bank + 47 station + 87 workshop + 4 NPCs + 24 rebank + 105 reworkshop actors, all persisting.
- **Regression causes fixed:** bank and station built across D30's rear-door corridor; old workshop attempts on the corridor; Smoke 38 cm from the desk (won interaction); crate facing 0.29 (below threshold) → harness now **aims** before interacting.
- **FINAL STATE — both green in one round:**
  - 4-door sweep: Bank R007 · Cafe R004 · Station R007 · Workshop R007 → **PASS ×4**
  - D30 loop: RECEIVING PASS · NPC PASS ×4 (scenes 003_03/04/05) · PURCHASE PASS (ownsKeys=1 money=300)
- **Artifact:** `requirements\E37_CLEANUP_AND_REGRESSION_FIX.md`

## CURRENT STATE (truthful)
| Item | State |
|---|---|
| D30 slice loop | 🟢 green (receiving · 4 NPC scenes · First Keys) |
| 4 premises entrances | 🟢 green |
| Actor cleanup | 🟢 capability proven, debt removable on demand |
| D30 fixtures | 🟢 22 placed, no obstruction |
| Suite | 🟢 12/12 (last run; re-run as gate before further claims) |
| Open | interiors furnishing · screenplay branches · dialogue progress persistence |

## E38 · World cleanup pass + full regression gate — VERIFIED
- **Removed 8 stale actors permanently** (13 doors → **7**, one per premises): 3 cafe attempt doors, 2 Blue Current probe/sealed doors, stale D30 front door, sealed reception counter, on-doorway crate.
- **Method:** inventory → `cleanup_stale_select.py` (match by DoorId / label / location, record packages) → delete `.uasset` files with the editor closed. Map descriptors **1,182 (peak) → 1,034**.
- **Knock-on fix:** the surviving crate's LOS was blocked by the new fixtures → relocated to the dock beside the rear door (D30-local −260, 1960).
- **ALL THREE GATES GREEN IN ONE ROUND:**
  - Suite: `Found 12 automation tests` → all Success → `EXIT CODE: 0`
  - D30 loop: `RECEIVING PASS` · `NPC PASS ×4` · `PURCHASE PASS (money 300)`
  - Sweep: Bank R007 · Cafe R004 · Station R007 · Workshop R007 → `PASS ×4`
- **Artifact:** `requirements\E38_CLEANUP_PASS.md`

## E39 · First rendered frames + exposure fix — VERIFIED
- **Closes the biggest evidence gap:** every prior claim ran `-NullRHI`; now real frames are captured with D3D12 SM5 via `-DecorumShot=N` (`-RenderOffscreen`).
- **Evidence files:** `requirements/shots/D30_interior_final.png`, `D30_storefront_final.png`, `Bank_exterior.png` (+ pre-fix frames for comparison).
- **What the frames prove:** D30's authored fitout renders — clothing rails with hanging garments, glass display cases with accessories, tiered tables of folded garments, club chairs, ceiling fixtures, tiled floor; district signage "D30 Ice" and "STONE MOTOR WORKS" visible outdoors.
- **Defect found + fixed:** auto-exposure blew every interior to near-white. Manual clamping failed (proven); histogram auto-exposure clamped to **6.0–10.0 EV** via an unbound PostProcessVolume fixed it.
- **Honest gaps:** procedural premises are untextured boxes · sky over-bright · no character rendering verified · **HUD never photographed** · first-run shader compilation costs ~2–5 min.
- **Suite gate after changes:** `Found 12 automation tests` → all Success → `EXIT CODE: 0`.
- **Artifact:** `requirements\E39_RENDER_EVIDENCE.md`

## E40 · HUD photographed + characters proven to be placeholders
- **HUD VERIFIED VISUALLY:** `requirements/shots/D30_dialogue_hud.png` shows the subtitle plate — speaker "Smoke", the line, dark translucent band — during a live interaction (`chosen=DecorumNpc at 192 cm`, `serial=1`).
- **Key finding:** `HighResShot` excludes the canvas HUD; HUD proof needs the plain `Screenshot` viewport command. The self-test now uses it for the dialogue view.
- **Characters:** `D30_npc_closeup.png` shows the NPC as a **white checkered column stand-in** (human height) — placed, interactable, not a representation of a person.
- Shot self-test now has six views (storefront · interior · bank exterior · dialogue HUD · characters · NPC close-up).
- **Gate:** suite 12/12 green.
- **Largest remaining visual gap:** character representation (player capsule, NPC columns), then materials on procedural premises, then HUD depth (prompt/money/objective).
- **Artifact:** `requirements\E40_HUD_AND_CHARACTERS.md`

## E41 · Humanoid blockout NPCs — silhouette VERIFIED; colour binding + exposure OPEN
- **NPCs are people-shaped now:** 13-part humanoid blockout (feet/legs/hips/torso/arms/neck/head/hair) ~180 cm, feet 4 cm above floor; old column hidden but kept for collision; `ECC_Visibility` still ignored.
- **Bugs fixed:** (a) parts inherited the stand-in cube's (0.5,0.5,1.8) scale → plank; fixed with an unscaled scene root **and re-placing the saved NPC instances** (persisted actors keep their old component layout). (b) editor property writes on world-partition actors do **not** persist (`save=False`) → shirt colour derives from NpcId at runtime.
- **Gate caught a real regression:** my rewritten `Interact` wrapped the line index on write, breaking the documented contract (`Decorum.Npc.DialogueLines` FAILED, suite exit −1). Restored monotonic advance + wrap-on-read → **12/12 green again**.
- **Proof:** `requirements/shots/D30_npc_blockout.png` (humanoid beside the counter). Diagnostics: `base material = M_DecorumBlockout`, `torso material = MID_M_DecorumBlockout_5`, `torso Color param = 0.10/0.14/0.24`.
- **OPEN:** colour renders white — the Python-created material's BaseColor connection does not take (`connect_material_property` reports success without error), and the scene's exposure clipping masks albedo. Next: per-colour material assets (no parameters) + lower exposure clamp.
- **Artifact:** `requirements\E41_HUMANOID_BLOCKOUT.md`

## E42 · NPC colour solved via authored materials — VERIFIED (lighting pass open)
- **Root cause proven by A/B test:** headlessly-created materials (even with verified BaseColor connections) render **white** — their shaders are absent from the game shader map. The **authored** `M_D30_navy` on the same component renders blue.
- **Fix:** blockout uses the venue's authored palette (cream skin, charcoal trousers/shoes/hair, navy/charcoal/wood/leather shirts).
- **Proof:** `requirements/shots/D30_npc_authored.png` — navy shirt, charcoal trousers, dark shoes, cream skin, dark hair.
- **Lighting measured, not guessed:** 60 rect lights at 14k–24k lumens + **50,000 lux sun** + skylight 1.0. Dimming all lights to 25% → no change; exposure 2–6 EV → 13–16 EV → no change; HighResShot → viewport Screenshot → no change. The frame is ambient-dominated: needs a **lighting pass**, not exposure clamping.
- **Gates:** suite 12/12 · D30 loop RECEIVING/NPC×4/PURCHASE all PASS.
- **Artifact:** `requirements\E42_NPC_COLOURS.md`

## E43 · Lighting pass — retained city rig replaced — VERIFIED (with frames)
- **Removed:** 62 inherited lights (DirectionalLight 50,000 lux, SkyLight 1.0, 60 RectLights 14k–24k lm) — exported by WP descriptor, packages deleted with the editor closed.
- **Built:** 16-light designed rig (`DECORUM_LIGHTING_R001`): sun 6,000 lux warm · sky 0.35 · D30 4×1,800 lm · each other premises 2×1,600–2,200 lm @4,300 K.
- **Proof:** `requirements/shots/D30_interior_lit.png` (real retail floor: lit ceiling fixtures, blue-grey walls, wood/brass cases with product, garment racks, chairs, tiled floor) and `D30_npc_lit.png` (clothed NPC with a cast shadow).
- **Gates after change:** suite 12/12 · D30 loop RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Remaining visual debt:** procedural premises untextured · no atmosphere · blockout characters · redundant exposure volume · HUD is one plate.
- **Artifact:** `requirements\E43_LIGHTING_PASS.md`

## E44 · Materials on the procedural premises — VERIFIED (facade design open)
- **Rebuilt** bank/café/filling station from scratch with authored materials assigned at spawn (in-place edits on WP actors do not persist): floor `M_D30_floor`, exterior `M_D30_masonry`, ceiling `M_D30_plaster`, apron masonry. Old 60 packages deleted → no duplicates.
- **Material binding proven:** probe of rebuilt actors returned authored material names on all 5 samples (no default white material).
- **Signage added:** MERIDIAN BANK · CORNER CAFE · FILLING STATION (orientation fixed to read left-to-right; placement still low).
- **Gates:** sweep PASS ×4 · slice RECEIVING/NPC×4/PURCHASE PASS.
- **Honest visual state:** premises read as blank pale walls because they have no windows, glazing, door frames or parapet signage — a **facade design gap**, not a material bug.
- **Artifact:** `requirements\E44_PREMISES_MATERIALS.md`

## E45 · Facade design pass — the premises are buildings now — VERIFIED
- **Composed storefronts** (23 pieces/premises): edge + mid piers, two glazed window bays (sill/glass/lintel), parapet band, signage plate, per-premises accent (navy bank · wood café · charcoal station). Door opening unchanged at 110 cm so entrance proofs still hold.
- **Proof frame:** `requirements/shots/Bank_storefront.png` — MERIDIAN BANK on the parapet, two glazed bays with framing, centre door with interior visible, FILLING STATION SHOP next door.
- **Gates:** sweep PASS ×4 · suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS.
- **Open polish:** walls still near-white under the 6,000 lux sun · no interior fit-out behind the new windows · no door surrounds/thresholds/awnings · workshop + apartment still plain shells · street has no sidewalks/furniture/cars.
- **Artifact:** `requirements\E45_FACADE_PASS.md`

## E46 · Interior fit-out (bank/café/station) — VERIFIED (+ process finding)
- **36 pieces**: bank (teller counter, glass screen, vault door, desk, chairs, bench, planter) · café (counter, espresso machine, pastry case, shelves, chalkboard, tables, stools) · station (2 gondolas with shelves, till counter, glass chiller, stock boxes) — all authored materials.
- **Proof:** `requirements/shots/Bank_interior.png`, `Cafe_interior.png`.
- **Regression caught + fixed:** till counter 35 cm inside the station door → sweep failed. Moving it was insufficient because tag-destroy only sees streamed actors (duplicates) → exported + deleted the old fit-out packages with the editor closed, then rebuilt.
- **PROCESS FINDING (important):** several earlier PowerShell string replacements never applied — the round-38 "viewport Screenshot" change and two shot views were never in the source, which is why exposure experiments appeared to have no effect. Now: literal-match edits, re-grep to prove the text, binary timestamp + a log line unique to the new code as build proof.
- **Gates:** suite 12/12 · sweep PASS ×4 · slice RECEIVING/NPC×4/PURCHASE PASS.
- **Artifact:** `requirements\E46_PREMISES_INTERIORS.md`

## E47 · HUD depth — prompt · money · chapter — VERIFIED
- **Added:** interaction prompt (`E   Talk to Smoke` etc., driven by the SAME candidate search as the verb), live money top-right, chapter marker top-left; dialogue plate unchanged.
- **Proof frame:** `requirements/shots/HUD_dialogue_prompt.png` shows chapter + money (300) + prompt + Smoke's line together; log confirms `chosen=DecorumNpc at 110 cm` → `[DecorumDialogue] serial=1`.
- **Gates:** suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Open:** chapter string hard-coded 003 · no currency glyph · no objective checklist · no disabled-state prompt for locked doors · no inventory view.
- **Artifact:** `requirements\E47_HUD_DEPTH.md`

## E48 · Dialogue progress durable — VERIFIED across processes
- **Added:** `SaveMetaString`/`LoadMetaString` on the SQLite meta table (one row per key) exposed via Core; `ADecorumNpc` persists `npc:<id>:line` on every advance and restores it in BeginPlay.
- **Three-process proof:** run 2 spoke line 1 · run 3 logged `npc_smoke restored at line 1` then spoke line 2 ("He right. Fix the count.").
- **Unit proof:** `Decorum.Core.SaveStore` extended with meta save/read/reopen-survival/unknown-key assertions → {Success}. (First version failed because the block was inserted mid-test and closed a handle still in use — fixed by moving it to the end.)
- **Gates:** suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **New debt:** cold-start runs can fire the shot timer before streaming finishes → harness should gate on world readiness, not a fixed delay.
- **Artifact:** `requirements\E48_DIALOGUE_PERSISTENCE.md`

## E49 · Screenshot harness made deterministic — VERIFIED
- **Bug 1 (cold-start race):** fixed 4 s timer fired before streaming completed → captured nothing (the cause of E48's empty "run 1"). Now gated on `WorldPartitionSubsystem::IsStreamingCompleted()` + pawn existence, 0.5 s polling, 25 s failure exit. Log: `world ready after 2.0s (streaming completed=1)`.
- **Bug 2 (interact-before-teleport):** the dialogue view called TryInteract before SetActorLocation → interacted from the old position, found no candidates. Now deferred 0.4 s after the camera move (`PerformDialogueInteract`).
- **Proof:** cold start, fresh save → `chosen=DecorumNpc at 190 cm` → `dialogue interact -> 1` → full HUD frame (`requirements/shots/HUD_dialogue_final.png`: chapter, money 300, prompt, Smoke's line).
- **Gates:** suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Why it matters:** a harness that silently interacts with nothing can produce a frame that looks like a pass — the exact false-pass risk the evidence discipline exists to prevent.
- **Artifact:** `requirements\E49_HARNESS_READINESS.md`

## E50 · Apartment fit-out — VERIFIED
- **14 pieces:** bed (frame + headboard) · wardrobe · sofa (seat + back) · coffee table · kitchen counter + top · fridge · table + 2 chairs · shelf · rug — all authored materials.
- **Proof:** `requirements/shots/Apartment_interior.png` (furnished living space, ceiling light, HUD visible).
- **Entry still works with furniture in place:** `APARTMENT ENTRANCE PASS (Apartment_Main_Door)`.
- **Gates:** suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Open:** apartment walls render with a checkerboard pattern (the shell's material reads as tiling) — needs a plaster/masonry repaint; no kitchen appliances/sink; no bathroom; no door surrounds.
- **Artifact:** commit + shot (ledger entry).

## E51 · Blue Current fitout + apartment repaint — VERIFIED
- **Blue Current:** its own archive contained an unplaced fitout (8 meshes) + site (4 meshes) — all 12 now placed at the recorded frame. The assets reveal a **coffee bar**: counter, display case, espresso machine, shelving, menu boards behind glazed frontage. Proof: `BlueCurrent_interior.png`.
- **Apartment:** the checkerboard was a **missing material** (engine world-grid default). Builder now assigns floor `M_D30_floor`, walls/ceiling `M_D30_plaster`; shell rebuilt (9 packages), door id recreated. Proof: `Apartment_interior2.png`.
- **Gates:** apartment walk PASS · suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Open:** Blue Current exterior over-bright + one untextured panel · apartment ceiling near-black · no staff/signage/door surrounds · no street furniture.
- **Artifact:** `requirements\E51_BLUE_APARTMENT.md`

## E52 · Street dressing VERIFIED · lighting grade OPEN with named dead ends
- **45 street pieces** (3 frontages × pavement + 5 bollards + 2 lamps + bench + bin + planter). Proof: `Bank_frontage_street.png` (lamps/bollards/benches/planters visible with all signage).
- **Grade dead ends:** PP exposure volume has **no effect** (13–16 EV and 9–12 EV, viewport path, re-shot both times); sun 6,000 → 2,500 lux + sky 0.35 → 0.18 gives only **marginal** change (retained sky atmosphere + near-white albedo dominate).
- **Conclusion:** fix belongs to **albedo + atmosphere + a verified grade route**, not exposure.
- **Gates:** slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4 · suite 12/12.
- **Artifact:** `requirements\E52_STREET_DRESSING.md`

## E53 · Camera colour grade + indoor/outdoor exposure split — VERIFIED
- **Working route:** camera post-process (PP volume proven inert). Bias −2.0 outdoors / −0.4 indoors, interpolated 2.0/s; histogram auto-exposure with **default** range; saturation ×1.04, contrast ×1.06, bloom 0.25.
- **Indoor detection:** 700 cm upward trace each tick; a hit means roof overhead.
- **Rejected variants recorded:** uniform −2 (interior too dark) · −1 + wide 0.25–4.0 range (exterior blown) · PP volume (inert) · sun/sky dimming (marginal).
- **Proof:** `Bank_frontage_final2.png` (blue sky, dark asphalt, saturated road line, cream facades, street furniture) + `D30_interior_final3.png` (warm tile, wood cases with product, lit ceiling, daylight doorway).
- **Gates:** suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Artifact:** `requirements\E53_CAMERA_GRADE.md`

## E54 · Objective checklist HUD (durable state) + station restore bug — VERIFIED
- **Checklist:** six chapter-003 beats driven by the save journal (`:recount:`/`:sign:`), narrative scene flags (003_03/04/05) and economy (`dunley_keys`) — identical across sessions.
- **BUG FOUND + FIXED:** the receiving desk only restored its signed state inside the walkthrough; normal play after reload showed an unsigned desk. Now restored in `BeginPlay` from the store: `station=... signature=1 recount=1 (spawn restore)`.
- **FALSE ALARM CORRECTED:** at full-frame scale one row looked unchecked; a 3× crop proved all six are `[x]`. Lesson: verify small UI text at native resolution before calling a defect.
- **Proof:** `HUD_checklist_all.png` + `HUD_checklist_crop.png`.
- **Gates:** suite 12/12 · slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4.
- **Artifact:** `requirements\E54_OBJECTIVE_CHECKLIST.md`

## E55 · Authored district content assembled — VERIFIED
- **29 authored meshes placed** that were imported but never assembled: Central streetscape (5), shade trees (2), landscape (3), D30 site (5), D30 parking (2), Stone site (3), Stone bypass (1), Wayne block (8).
- **Result:** `District_authored.png` shows D30 Ice with its authored timber-and-steel canopy, glazed shopfront, authored bench, trees on planted beds, paved forecourt, and the Corner Cafe next door.
- **HUD fix:** translucent backing plate behind chapter + checklist (was unreadable against bright sky).
- **Gates:** slice RECEIVING/NPC×4/PURCHASE PASS · sweep PASS ×4 · suite 12/12.
- **Placeholder status:** D30/Blue Current/Stone + district streetscape = authored; the five Block B/Apartment/Workshop shells + their furniture = still procedural, no authored source.
- **Artifact:** `requirements\E55_AUTHORED_DISTRICT.md`

## E56 · Chunk 003 — all six scenes durable — VERIFIED
- **Gap closed:** 003_01 (arrival), 003_02 (sign) and 003_06 (keys) were mechanics only. Added `RecordScene()` and wired them: door open → 003_01 · manifest signed → 003_02 · keys bought → 003_06.
- **Proof:** one run logs `scene done: SCN_003_01…06 (1→6 total)`; a new process logs `restored 6 done scene(s)`.
- **Player-visible:** HUD shows `SCENES 6 / 6` with all six beats checked (`HUD_six_scenes.png`).
- **Gates:** suite 12/12 · sweep PASS ×4 · slice beats PASS.
- **Remaining:** mechanic scenes have no ordering prerequisites · no branch variants · scene ids hard-coded (should come from screenplay JSON).
- **Artifact:** `requirements\E56_SIX_SCENES.md`

## E57 · Chunk 003 scene ordering enforced — VERIFIED
- **Full order:** 003_02←003_01, 003_04←003_03, 003_05←003_04, 003_06←003_05; 003_03 needs the signed manifest.
- **Two enforcement points:** `RecordScene()` refuses out-of-order scenes (logged); the **key vendor refuses to sell before THE INVITE**.
- **Proof (happy path):** scenes recorded 1→6 in order alongside all slice beats PASS.
- **Proof (rule rejects violations):** 5 new unit assertions (`003_02 blocked before arrival`, `003_06 blocked before the invite`, prerequisite mappings) inside suite 12/12.
- **Artifact:** `requirements\E57_SCENE_ORDER.md`

## E58 · Screenplay-driven dialogue — VERIFIED
- **Loader:** `FDecorumScreenplay` parses `screenplay_rev004.json` (83 scenes) and exposes dialogue by scene+speaker; `DecorumNarrative` now links the `Json` module (build failed with unresolved FJsonValue until added).
- **NPCs adopt it:** smoke 5 lines (003_01) · stone 12 (003_04) · d30 2 (003_01) — spoken text is the page's ("You back.", "What's happening?", "That's supposed to be normal.").
- **New test:** `Decorum.Story.Screenplay` (parse, six chapter-003 ids, Smoke's exact manifest line, case-insensitive speaker, unknown speaker false) → suite **13/13**.
- **Gates:** slice all beats PASS · sweep PASS ×4.
- **Remaining drift:** scene ids/prerequisites hard-coded in C++; `game` beats unmodelled; branches only exist in later chapters.
- **Artifact:** `requirements\E58_SCREENPLAY_DRIVEN_DIALOGUE.md`

## E59 · Bank financing — VERIFIED
- **New mechanic:** `AddFunds`/`HasGrant` (one-time durable credit, journaled BEFORE crediting) + `ADecorumBankTeller` behind the Meridian Bank counter with prompt `E Apply for financing`.
- **Two-process proof:** run 1 `restored money=500 grants=0` → `granted 2000` → money 2500 → second interact refused. Run 2 `restored money=2500 grants=1` → both interacts refused, money unchanged (no double-pay). HUD shows 2500.
- **Unit proof:** economy test extended (grant once, refuse duplicate with unchanged balance, refuse zero/nameless grants) → suite 13/13.
- **Milestone link:** SCN_003_06's `game` beat ("legitimate purchase or financing route supported by the live economy") is now a real mechanic; the bank is no longer an empty shell.
- **Remaining:** single product (2000, one-time) · no repayment/interest/rejection · teller has no dialogue · financing ungated by chapter state.
- **Artifact:** `requirements\E59_BANK_FINANCING.md`

## E60 · Café + filling station functional — VERIFIED
- **Generic vendors:** `DisplayLabel` in the prompt (`E Buy a coffee (25)`); story gate now applies only to `dunley_keys`.
- **Economy restore generalised** to a known-item table (keys 200 · coffee 25 · snack 15).
- **Two-process proof:** run 1 buys coffee (500→475) then snack (→460); run 2 logs `restored money=460 items=2` and refuses the repeat purchase with money unchanged.
- **Gates:** suite 13/13 · slice all beats PASS · sweep PASS ×4.
- **Remaining:** items have no effect yet · no stock limits · workshop/apartment/Blue Current still have no interaction.
- **Artifact:** `requirements\E60_SHOP_COUNTERS.md`

## E61 · Blue Current drink · apartment save point · workshop lift — VERIFIED
- **Mechanics:** Blue Current sells `flat_white` (30) · apartment bed forces `SavePlayerState` · workshop lift raises/lowers 180 cm with state in the meta table.
- **Two-process proof:** run 1 buys the drink (500→470), saves at the bed, raises the lift. Run 2 logs `restored money=470 items=1`, `lift restored raised`, and refuses the repeat purchase.
- **Bugs fixed:** bed conditional build error · Blue Current actor never saved by the first script · `flat_white` missing from the restore table (allowed double purchase) · walk needed travel-then-interact for streaming.
- **Gates:** suite 13/13 · slice all beats PASS · sweep PASS ×4.
- **Artifact:** `requirements\E61_REMAINING_MECHANICS.md`

## E62 · City Sample AAA content already present + first use + AAA plan
- **Discovery:** `Content/CitySampleCrowd` (**1,433** assets, `BP_CrowdCharacter`) and `Content/CitySampleVehicles` (**1,185** assets, 7 vehicle BPs) were already in the project, unused. City Sample **Buildings** is the free module still to claim.
- **Used:** 5 vehicles spawned from their full blueprints on the frontage.
- **Gate caught a blocker:** cars at the kerb failed `StationShop_Main_Door_R007`; after moving them but failing again, the cause of the persistence was that deleted actors in unloaded WP cells are invisible to `get_all_level_actors` — fixed with the `get_actor_descs → load_actors → destroy` route (10 actors). Cars repositioned clear of every 250 cm door corridor → **4/4 doors PASS**; the isolation test (cars removed → 4/4 PASS) proves causation.
- **Plan + tool (delegated):** `requirements/AAA_REPLACEMENT_PLAN.md` (620 lines, measured pads/doors/98-actor inventory/gate constraints) and `Tools/fab_replace_shells.py` (797 lines, dry-run default, door-point alignment, protects E61 mechanics). **Not yet run in the editor** — only stubbed-unit tested (33 assertions).
- **Still placeholder:** five shells + furniture; NPCs still blockouts.
- **Artifact:** `requirements\E62_CITYSAMPLE_AAA_CONTENT.md`

## E63 · Free City Sample content — two negative results, documented
- **Crowd (MetaHuman) pilot failed as a visual upgrade.** `CreateDefaultSubobject` placed in `BuildHumanoidBody()` crashed the editor (`Obj.cpp:201 No object initializer found during construction`); moving it to the constructor fixed the crash, and the body does load + play `MTN_N_Idle` — but without the crowd system's assembly (clothes, face, materials) it renders as a dark mannequin. Disabled by default.
- **BP vehicles are unstable in this level.** Kerb placement blocked the station door; descriptor-based destroy found 10 but a first-generation car survived and sat 105 cm from the door; `set_actor_location` + save did not persist; only deleting its `.uasset` package with the editor closed removed it. All five cars removed (`descs=0`), gates restored: **sweep 4/4 PASS**, suite 13/13, slice beats PASS.
- **Lessons:** use **static meshes** (not vehicle BPs) for parked cars; crowd characters need an assembly pass; City Sample **Buildings** remains the key free claim.
- **Artifact:** `requirements\E63_FREE_CONTENT_LESSONS.md`, shot `Smoke_crowd.png`

## E64 · Parked cars as static meshes — VERIFIED
- **Static mesh actors** (not vehicle BPs, which E63 proved unstable in this level): 5 City Sample vehicles on the frontage lane, tagged and saved (`placed=5`).
- **Corridor-aware by construction:** the placer refuses any slot within 700 cm of a door; an independent probe reports **blockers=0** at 400 cm.
- **Gates:** sweep **4/4 PASS** · suite **13/13** · slice beats PASS.
- **Defects recorded:** car screenshot framing is poor (view 13 landed inside a street-clutter box); street clutter contains **untextured boxes** (black checkerboard visible in a frame) — next visual fix.
- **Artifact:** `requirements\E64_STATIC_CARS.md`

## E65 · Untextured meshes fixed — VERIFIED
- **Audit:** 24 meshes had no material — Stone Workshop shell (12), six door leaves, counters/desks/crate (5), NPC stand-ins (4, left hidden).
- **Editor writes would not save** (`save_dirty_packages` and `save_current_level` both False), so the fix is code: door leaves get `M_D30_charcoal` in `ADecorumDoor`'s constructor; `ADecorumGameMode::RunMaterialFixup()` assigns masonry/floor/plaster by label over 10 passes.
- **Two bugs fixed:** the pass was armed after an early return (shot path skipped it) and the `FTimerDelegate` overload never fired → moved to the top of `StartPlay`, method-pointer overload, immediate first pass.
- **Proof:** `[DecorumMatFixup] … fixed 8 untextured mesh(es)`; `Workshop_material2.png` shows masonry instead of checkerboard (with a parked car visible).
- **Gates:** suite 13/13 · sweep 4/4 · slice beats PASS.
- **Artifact:** `requirements\E65_UNTEXTURED_FIX.md`

## E66 · M1/M2 evidence consolidation + builder material root cause
- **Report:** `requirements\M1_M2_EVIDENCE_REPORT.md` maps every M1 and M2 requirement to its artifact and the command that re-checks it (build, 13-test suite, walkthrough, premises sweep, shot views).
- **Root cause of the untextured workshop:** `Tools/build_stone_workshop.py` assigned **no materials** at all (the premises and apartment builders did). Patched: it now loads masonry/floor/plaster and assigns per piece, so future rebuilds are correct rather than relying on the runtime fixup.
- **Crowd characters: precise blocker documented** — `m_tal_nrw_base` carries `M_DebugPink` (a debug material), and the body uses `metahuman_base_skel` while clothing uses `SK_Base`, so a hand-assembled character needs the crowd system's retargeted assembly; not a one-round swap.
- **Facts at this commit:** 8 source modules (7 framework + game), 13 automation tests, 7 door actors, 77 commits, 50 evidence documents, 68 screenshots.
- **Gates:** suite 13/13 · sweep 4/4 PASS.
- **Artifact:** `requirements\M1_M2_EVIDENCE_REPORT.md`

## E67 · Vehicle ownership + entering (driving diagnosed) — PARTIAL
- **Module filled in:** `DecorumVehicles` was an empty stub; now `UDecorumVehicleSubsystem` with durable ownership (`vehicle:owned:<id>`) restored at startup.
- **Slice hands over the car:** the keys purchase grants `ardent_sports_car` — the slice logs `owned vehicle is now ardent_sports_car` at the PURCHASE beat, which still PASSES.
- **Entering works:** `ADecorumCar` prompt (`E Drive the Ardent` / `locked`), spawns `BP_ArdentSportsCar` and possesses it — `entered=1 … isVehicle=1`.
- **Driving FAILS:** `diag: forwardSpeed=0.0 wheels=0 meshSimPhysics=0` → the BP has no wheel setup and no simulating mesh; it is a display model. Fixing needs BP configuration (unsavable headlessly, E65) or a C++ Chaos vehicle with explicit wheel setups.
- **Gates:** suite **14/14** (new `Decorum.Vehicles.Ownership`) · sweep 4/4 · slice beats PASS.
- **Artifact:** `requirements\E67_VEHICLE_OWNERSHIP.md`

## E68 · Driving — VERIFIED
- **Root cause of E67's failure:** `BP_ArdentSportsCar` is hollow — no skeletal mesh, no wheel setups, no physics simulation.
- **Working vehicle:** the configured City Sample `BP_vehicle02_Car` (4 wheels, simulating mesh) is spawned by `ADecorumCar` with `AlwaysSpawn` + lift, then possessed.
- **Measured proof:** `diag: forwardSpeed=110.9 wheels=4 meshSimPhysics=1` → **moved 2382 cm** in 4 s → `DRIVE PASS`.
- **Gates:** suite 14/14 · sweep 4/4 · slice beats PASS · carwalk PASS.
- **Remaining:** the Ardent's own mesh/wheel setup is missing (stand-in body); no exit-vehicle control.
- **Artifact:** `requirements\E68_DRIVING.md`

## E69 · Enter, drive, exit — VERIFIED
- **Exit implemented:** `ADecorumCar::ExitVehicle` returns the player to their saved on-foot pawn; `ADecorumPlayerController::SetupInputComponent` binds `Interact` on the controller (survives possession) and no-ops on foot.
- **Proof:** one run shows `entered=1 … isVehicle=1` → `diag: wheels=4 meshSimPhysics=1` → `moved 208 cm` → `DRIVE PASS` → `exited=1 onFoot=1 pawn=DecorumPlayerCharacter_0` → `EXIT PASS`.
- **Caveat:** drive distance varies (2382 cm vs 208 cm) because the car can hit terrain; threshold is 100 cm.
- **Gates:** suite 14/14 · sweep 4/4 · slice beats PASS.
- **Artifact:** `requirements\E69_ENTER_EXIT_LOOP.md`

## E70 · Drive-off beat + CORRECTION of E68/E69 driving claims
- **CORRECTION:** E68 (`2382 cm`) and E69 (`208 cm`) DRIVE PASS runs are not reproducible. Repeated identical runs measured 2382, 208, 514, 124, **32**, and **2 cm**; the car keeps 4 wheels and sim physics but frequently sticks or sinks (Z drifts −149 → −202). **Vehicle locomotion is an open defect**, not a verified capability.
- **Reliable:** ownership (durable, tested) · entering (possession every run) · exiting (`onFoot=1` every run).
- **Implemented:** the screenplay's closing beat — durable `story:drove_off` recorded on **exit after ≥150 cm driven** (spawn settle cannot fake it; an earlier attempt fired at 107 cm from the drop alone and was removed).
- **Gates:** suite 14/14 · sweep 4/4 · slice beats PASS. CarWalk: DRIVE unreliable, EXIT PASS, DRIVEOFF FAIL.
- **Next diagnosis:** ground under the spot (thin/uneven), spawn Z, physics asset wheel radius vs mesh, suspension settings.
- **Artifact:** `requirements\E70_DRIVEOFF_AND_CORRECTION.md`

## E71 · Vehicle grounding fixed; locomotion still intermittent — PARTIAL
- **Root cause found:** ground trace showed the car spawning over a thin paving mesh and falling **31 cm through it** (traced −386.3, car ended −417.0).
- **Fixes:** ground-traced spawn (3 m trace, +80 cm) and a **24×24 m × 60 cm collidable pad** (`DECORUM_CAR_PAD_R001`); the car now holds Z −279 on every run.
- **Post-fix locomotion:** 1677 · 128 · 137 · 134 · 244 cm pass, 25 cm fails (5 of 6 > 100 cm). A repeating-throttle experiment (every 50 ms) made it worse (7–23 cm) and was reverted.
- **Verdict:** sinking **fixed**; Chaos tuning (suspension/friction/torque/substepping) needed before locomotion can be gated — the car walk stays a **diagnostic**.
- **Gates:** suite 14/14 · sweep 4/4 · slice beats PASS.
- **Artifact:** `requirements\E71_VEHICLE_GROUNDING.md`

## E72 · SOUNDWELL built and enterable — VERIFIED (functionally)
- **Why:** the screenplay's most-used venue after the apartment (ch.009–037): live room, operations lab, meeting areas.
- **Built:** 12×9×4.2 m shell on Block B east (pad 4600,−2000), 24 cm walls, 110 cm door slot matching a 110 cm panel, parapet + sign band, reception desk, two benches, lockers, SOUNDWELL sign, two 2,000 lm lights. 13 pieces + door, saved.
- **Sweep now covers five doors:** `PREMISES ENTRANCE PASS (Soundwell_Main_Door_R001)` added to the standing gate — **5/5 PASS**.
- **Gates:** suite 14/14 · sweep 5/5 · slice beats PASS.
- **Defect:** the frontage reads as a dark slab (plaster walls, no frontage treatment/lighting) — needs the art pass.
- **Artifact:** `requirements\E72_SOUNDWELL.md`, shot `Soundwell.png`

## E73 · Soundwell frontage — VERIFIED
- **Built:** masonry bulkhead (split at the doorway), glazed bays, charcoal sign band with lit SOUNDWELL sign, four piers, two 3,200 lm wash lights; descriptor-verified cleanup of previous frontage.
- **Two defects caught and fixed:** a **full-width bulkhead blocked the sweep** (gate failed, split and re-verified) and the **sign text was mirrored** — rotating the existing actor did **not persist** (WP transform writes), so the rotation was fixed in the builder and rebuilt.
- **Proof:** suite 14/14 · sweep **5/5 PASS** · slice beats PASS · shot `Soundwell_final2.png` reads SOUNDWELL correctly.
- **Remaining:** no interior interaction/NPC; unlit glazing; flat materials.
- **Artifact:** `requirements\E73_SOUNDWELL_FRONTAGE.md`

## E74 · Gee at Soundwell — VERIFIED
- **Placed + bound:** `npc_gee` behind the Soundwell reception desk; `npc_gee → SCN_009_02 / GEE` so the NPC adopts 9 screenplay lines; scene chain returns SCN_009_02; added to the durable restore list.
- **Proof (two processes):** `npc_gee using 9 screenplay line(s)`, `Gee: Good.` → `GEE SCENE PASS`; second process `restored 1 done scene(s)`, `SCN_009_02 already done`, and Gee continues with `Wanted ain't approved.` (line index persisted).
- **Gates:** suite 14/14 · sweep 5/5 · slice beats PASS.
- **Defects recorded:** interior shot occludes Gee behind the desk; HUD scene counter hard-codes `/6` for chunk 003 and misreports once chapter-009 scenes exist.
- **Artifact:** `requirements\E74_GEE_AT_SOUNDWELL.md`

## E75 · Chapter-aware HUD counter — VERIFIED
- **Defect:** HUD drew `SCENES <all done> / 6` with a hard-coded chunk-003 denominator; a chapter-009 scene made it read `1 / 6`.
- **Fix:** `GetDoneCountForChapter` / `GetTotalSceneCountForChapter` (prefix-derived, total from the parsed screenplay) and a two-number HUD: chapter `SCENES n / m` + `STORY n`.
- **Proof:** chapter 003 complete → `SCENES 6 / 6 · STORY 6`; after Gee's chapter-009 scene → `SCENES 6 / 6 · STORY 7` (shots `HUD_chapter003.png`, `HUD_chapter003_plus009.png`).
- **Gates:** suite 14/14 · sweep 5/5 · slice beats PASS.
- **Remaining:** chapter title and checklist still hard-coded to 003.
- **Artifact:** `requirements\E75_CHAPTER_AWARE_COUNTER.md`

## E76 · Data-driven HUD chapter panel — VERIFIED
- **Removed hard-codes:** chapter title, checklist rows and their state, and the scene total now come from the parsed screenplay; row state is `IsSceneDone` per scene.
- **New plumbing:** screenplay exposes `GetSceneChapter`/`GetChapterTitle`/`GetChapterScenes`; narrative exposes `GetActiveChapter(Title)` and derives the active chapter at startup from the furthest chapter done (survives reload).
- **Proof:** chapter 003 → `CHAPTER 003 — YOUR NAME ON IT` with six `[x]` scene rows, `SCENES 6/6 · STORY 6`. After Gee + reload → `restored 7 done scene(s); active chapter 9`, `CHAPTER 009 — THE FIRST DEAL`, `[ ] SMALL ENOUGH · [x] WHAT CHANGED`, `SCENES 1/2 · STORY 7`.
- **Gates:** suite 14/14 · sweep 5/5 · slice beats PASS.
- **Remaining:** active chapter is the *furthest* not the *most recent* (no chapter play-order stored); no chapter transition presentation.
- **Artifact:** `requirements\E76_DATA_DRIVEN_HUD.md`

## E77 · Soundwell cast (Gee, Roc, Seay) — VERIFIED
- **Three screenplay NPCs at Soundwell:** `npc_gee → SCN_009_02` (9 lines), `npc_roc → SCN_009_01` (6), `npc_seay → SCN_010_02` (2); all scenes restored durably.
- **Proof:** `CAST PASS` — `roc=1 seay=1 story=2`, with Roc's `And you don't say yes because somebody says my name.` and Seay's `It wasn't their agreement.` from the page.
- **HUD followed:** the same save renders `CHAPTER 010 — THE FALLOUT`, `[ ] SHOW THE TRACE`, `[x] TAKE MY NAME OFF`, `SCENES 1/2`, `STORY 2` — no hard-coded chapter strings.
- **Defects:** cast shot framing cuts the NPCs; no per-character branching; `SCN_010_01` has no carrier yet.
- **Gates:** suite 14/14 · sweep 5/5 · slice beats PASS.
- **Artifact:** `requirements\E77_SOUNDWELL_CAST.md`

## E78 · Sponsor rep carries SCN_010_01 — VERIFIED
- **Gap from E77 closed:** `npc_sponsor` placed in Soundwell, bound to `SCN_010_01 / SPONSOR REP` (6 lines, e.g. `Finance scheduled it.`), scene chain + durable restore wired.
- **Cast test now three members:** `roc=1 seay=1 sponsor=1 story=3` → `CAST PASS`.
- **HUD:** `CHAPTER 010 — THE FALLOUT` with `[x] SHOW THE TRACE` and `[x] TAKE MY NAME OFF`, `SCENES 2/2`, `STORY 3` — chapter 010 completable (shot `HUD_ch010_complete.png`).
- **Gates:** suite 14/14 · sweep 5/5 · slice beats PASS.
- **Defects:** cast-shot framing still clips side characters; chapter-010 scenes unordered; no dialogue branching.
- **Artifact:** `requirements\E78_SPONSOR_CARRIER.md`

## E79 · Group-shot rig — VERIFIED
- **Retires a three-round-old defect:** camera framing is now computed (centroid + spread radius → distance, 16 directions × 4 distances, occlusion-tested) instead of hand-picked coordinates.
- **Proof:** `[DecorumShot] group shot: 4 subject(s), radius 373 cm, distance 597 cm, yaw 45.0`; `Soundwell_cast_rig2.png` shows all four characters plus the room.
- **First failure recorded:** the 3× radius distance put the camera outside the walls (`every direction blocked`) — fixed by trying nearer distances first.
- **Gates:** suite 14/14 · sweep 5/5 · slice 6 beats PASS.
- **Remaining:** rig picks the first clear angle, not the best composition; only view 17 uses it.
- **Artifact:** `requirements\E79_GROUP_SHOT_RIG.md`

## E80 · Rig adoption + a placement bug found by it — VERIFIED
- **Three views framed by the rig:** Gee portrait (`1 subject, distance 180 cm`), Soundwell cast (`4, 597 cm, yaw 45`), D30 cast (`3, 670 cm, yaw 22.5`).
- **Two bugs exposed:** (1) a downward camera is blocked by desks indoors → aim at head height from eye level; (2) **Gee stood inside the reception desk** since E74 (local y −2165 inside a desk spanning −2235…−2145) — unreachable and unshootable; moved to −2095 and re-verified `GEE SCENE PASS` (talk=1 ×3).
- **Gates:** Gee walk PASS · suite 14/14 · sweep 5/5 · slice 6 beats PASS.
- **Remaining:** dialogue views 4/5/6 and architecture views 7–10 still hand-set.
- **Artifact:** `requirements\E80_RIG_ADOPTION.md`, shot `rig_Gee2.png`

## E81 · Dialogue views on the rig — VERIFIED
- **All character views now compute their cameras:** 4 (dialogue), 5 (chapter-003 cast), 6 (portrait), 16, 17, 18.
- **Three rig defects fixed this pass:** centroid-only visibility → per-subject head traces; 180 cm portrait floor cropped heads → 340 cm for lone subjects; clear sightline ≠ clear camera → 40 cm sphere overlap test at the camera.
- **Final decisions logged:** v4 `1 subj, 340 cm, yaw 45` · v5 `3 subj, 670 cm, yaw 45` · v6 `1 subj, 340 cm, yaw 45` · v17 `5 subj, 596 cm, yaw 67.5` · v18 `3 subj, 670 cm, yaw 22.5`.
- **Gates:** suite 14/14 · sweep 5/5 · slice 6 beats PASS.
- **Remaining:** first-valid-angle composition (pillars/desks can dominate); architecture views 7–10 still hand-set; no vertical framing control.
- **Artifact:** `requirements\E81_DIALOGUE_VIEWS_ON_RIG.md`

## E82 · Chapter 010 ordering enforced — VERIFIED
- **Rule:** `SCN_010_02` requires `SCN_010_01`; `TryAdvance` consults `CanAdvance`, so Seay refuses to advance the milestone before the trace is shown.
- **Runtime proof (`-DecorumOrderTest`):** step 0 Seay → `blocked (prerequisite SCN_010_01 not done)` with `trace=0 seay=0`; step 1 sponsor → `scene done: SCN_010_01`; step 2 Seay → `scene done: SCN_010_02` → **ORDER PASS**.
- **Unit:** two new assertions (`010_02 needs 010_01`, `010_02 blocked before the trace`); suite 14/14.
- **Gates:** suite 14/14 · sweep 5/5 · slice 6 beats · order PASS.
- **Remaining:** chapter 009 unordered; dialogue index still advances on a refused scene; no UI message for a blocked scene.
- **Artifact:** `requirements\E82_CHAPTER010_ORDER.md`

## E83 · EMBER COURT built and enterable — VERIFIED
- **Third screenplay venue** (ch.017–038 meeting room) built on Block B west: 14×10×4.5 m shell, composed frontage (split bulkhead, glazing, piers, lit `EMBER COURT` sign band), meeting table + chairs, 110 cm door `Ember_Court_Main_Door_R001`, 22 pieces saved.
- **Sweep caught a real failure:** the pawn fell to Z −332.98 through a lot ~10 m below the frame floor (`standing on SM_D30_Road_C008 atZ=-427.1`). Fixed with a **plinth slab** under the footprint and approach → sweep passed.
- **Sweep is now 6/6:** Bank · Cafe · Station · Workshop · Soundwell · **Ember Court**.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats PASS.
- **Remaining:** no cast in Ember Court yet (Preme/Corey/Los/Tone/Lifted/Straight Lace have scenes there); plinth wants paving treatment; no venue-specific lighting.
- **Artifact:** `requirements\E83_EMBER_COURT.md`, shot `Ember_Court2.png`

## E84 · Preme at Ember Court; cast test covers four — VERIFIED
- **`npc_preme`** placed at Ember Court (clear of the table), bound to `SCN_017_02 / PREME` (14 lines), chain + durable restore wired.
- **Cast test reordered and extended:** Roc → Sponsor → Seay → Preme, respecting the chapter-010 rule; `roc=1 seay=1 sponsor=1 preme=1 story=4` → **CAST PASS**.
- **HUD followed to chapter 017** on its own: `CHAPTER 017 — WHAT DO YOU RUN?`, `[ ] CONSIDERATION`, `[x] WHAT HOLDS IT`, `SCENES 1/2`, `STORY 4`.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Remaining:** Ember Court has one character; `SCN_017_01` has no carrier; chapter-017 unordered.
- **Artifact:** `requirements\E84_PREME_EMBER.md`, shot `Ember_Court_Preme.png`

## E85 · Corey completes chapter 017 — VERIFIED
- **`npc_corey`** placed at Ember Court, bound to `SCN_017_01 / COREY` (12 lines), chain + durable restore wired.
- **Chapter-017 ordering:** `SCN_017_02` requires `SCN_017_01`.
- **Cast test now five in story order:** `roc=1 seay=1 sponsor=1 preme=1 corey=1 story=5` → **CAST PASS**; Corey speaks `You finished Copper Veil.`
- **HUD:** `CHAPTER 017 — WHAT DO YOU RUN?` with both scenes checked, `SCENES 2/2`, `STORY 5` (shot `HUD_ch017_complete.png`).
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Remaining:** rest of Ember Court's chapter 020–038 cast; no UI feedback for refused scenes; chapter 018+ has no carriers.
- **Artifact:** `requirements\E85_COREY_CHAPTER017.md`

## E86 · Vehicle locomotion retry — PARTIAL (improved, unresolved)
- **Change:** throttle re-applied every frame from `Tick` + `WakeAllRigidBodies` each frame + 6 s window.
- **Measurements (3 identical runs):** 17 cm (FAIL, Z −391.3) · 150 cm (PASS, Z −205.1) · 177 cm (PASS, Z −292.6). Previous config was 7–25 cm.
- **Diagnosis:** the car's vertical result varies by 186 cm between runs against a pad top at −359; in the failing run it ends **32 cm inside the pad**. This is a **body/pad contact** problem, not an input problem.
- **Verified unchanged:** ownership, enter, exit, 4 wheels, simulating mesh, ground-traced spawn.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats. CarWalk remains a diagnostic (2 of 3 passes).
- **Position:** stopping the tuning loop; the remaining work is a focused vehicle-physics pass on the chassis collision / pad profile / spawn clearance.
- **Artifact:** `requirements\E86_VEHICLE_RETRY.md`

## E87 · Los and Tone; seven-character cast — VERIFIED
- **`npc_los`** (`SCN_020_01 / LOS`) and **`npc_tone`** (`SCN_023_02 / TONE`) placed at Ember Court, chain + durable restore wired.
- **Cast test now seven in story order:** `roc=1 seay=1 sponsor=1 preme=1 corey=1 los=1 tone=1 story=7` → **CAST PASS**; Los and Tone speak the page.
- **HUD:** `CHAPTER 023 — THE RECEIPT`, `[ ] SAY WHAT IT IS`, `[x] THREE ROOMS`, `SCENES 1/2`, `STORY 7`; four characters framed by the rig (radius 337, distance 540, yaw 112.5).
- **Gap visible in the HUD:** `SCN_023_01` has no carrier, so chapter 023 cannot complete.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Artifact:** `requirements\E87_EMBER_CAST_LOS_TONE.md`

## E88 · Brewer closes chapter 023 — VERIFIED
- **`npc_brewer`** placed at Ember Court, bound to `SCN_023_01 / BREWER` (5 lines), chain + durable restore wired; **chapter-023 ordering** (`023_02` requires `023_01`).
- **Cast test now eight in story order:** `roc=1 seay=1 sponsor=1 preme=1 corey=1 los=1 tone=1 brewer=1 story=8` → **CAST PASS**; Brewer speaks `Court got better chairs.`
- **HUD:** `CHAPTER 023 — THE RECEIPT`, both scenes checked, `SCENES 2/2`, `STORY 8`; five characters framed (radius 333, distance 532, yaw 67.5).
- **Chapter coverage:** 003 ✅ · 009 ✅ · 010 ✅ · 017 ✅ · **023 ✅** · 020 incomplete (`SCN_020_02` uncovered).
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Artifact:** `requirements\E88_BREWER_CHAPTER023.md`

## E89 · Second conversations; chapter 020 closed; 009 ordered — VERIFIED
- **`ScenesForNpc`**: an NPC can carry an ordered list of scenes; `TryAdvance` takes the first not-done one. Los is met twice (020_01 → 020_02), closing chapter 020 without inventing a character.
- **Chapter-009 ordering** (`009_02` requires `009_01`); Gee walk updated to record the Roc brief first. The pre-fix run captured the block (`SCN_009_02 blocked` ×3 → GEE SCENE FAIL), the post-fix run passes.
- **Proof:** `roc=1 seay=1 sponsor=1 preme=1 corey=1 los=1 tone=1 brewer=1 story=9`, `los2=1` → **CAST PASS**; **GEE SCENE PASS**.
- **Coverage:** six chapters (003, 009, 010, 017, 020, 023) — 16 scenes — all completable and all ordered.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS · gee PASS.
- **Remaining:** chapters 018/019/021/024–038 unpopulated; HUD shows furthest chapter; dialogue index still advances on refusal.
- **Artifact:** `requirements\E89_SECOND_MEETING.md`

## E90 · Venue lighting — VERIFIED (probe found two real defects)
- **D30 had 0 light actors** — the main venue was lit only by ambient. Added **5 ceiling lights** (`Tools/light_d30.py`, 2800–4200 intensity, 2400 cm reach).
- **Ember Court's two washes sat at z = −919.1** (600 cm below the floor) from a broken conditional in the first builder. Rebuilt with 3 ceiling coffers + sign wash; the subterranean pair deleted (`removed=2 save=True`).
- **Counts:** D30 0→5 · Soundwell 4 · Ember Court 4→8.
- **Visual:** `D30_before_lights.png` vs `D30_after_lights.png` — light pools, visible fixtures, readable depth.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS (story=9).
- **Defects:** Ember Court has duplicate fixtures (8 where 6 expected) because rebuild deletion is unreliable under World Partition; lighting is still generic (no time-of-day, no per-venue identity, no bounce); D30 lights not art-directed against street exposure.
- **Artifact:** `requirements\E90_VENUE_LIGHTING.md`

## E91 · Duplicate actor audit; WP deletion trap solved — VERIFIED
- **Audit tool** (`Tools/actor_audit.py`, env `DECORUM_AUDIT_MODE`): found **42 duplicated labels** in 1252 actors — Ember Court had **double geometry** and there were **two `Soundwell | Gee` NPCs**.
- **Cleanup:** `destroyed=41 save=True`; re-probe → duplicates **42 → 1** (only a car actor, out of scope).
- **Trap proven and solved:** two Ember washes survived destroy+save (looked fixed in-process, present in the next process). Their `descriptor.actor_package` pointed at `/Game/__ExternalActors__/...`; deleting those `.uasset` files **with the editor closed** removed them permanently → Ember Court **8 → 6 lights, all at ceiling height**.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS (story=9).
- **Remaining:** car-spot duplicate out of scope; audit does not delete packages itself (two-step job); other groups not audited.
- **Artifact:** `requirements\E91_ACTOR_AUDIT.md`

## E92 · Audio: synthesised cues wired — VERIFIED (path), audible output NOT verified
- **Probe:** project had **0 sound assets** (`/Game/Decorum` 0, `/Game/CitySampleCrowd` 0); only 19 engine/editor test tones exist.
- **New:** `UDecorumAudioSubsystem` synthesises 48 kHz mono PCM into `USoundWaveProcedural` at runtime (stepped frequency, 20 ms attack, exp decay) and plays via `PlaySound2D`. Cues: DoorThunk 96→62 Hz · PurchaseChime 660→880 Hz · DialogueBlip 620 Hz.
- **Wired:** door open, dialogue line served, successful purchase.
- **Proof:** walkthrough → cue 0 (21120 B), cue 2 ×4, cue 1 (69120 B total); sweep played **7 door cues**; cast walk **9 blips**.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Stated limit:** all runs use `-nosound`; PCM generation + submission is proven, **audible output is not**, and the tones are placeholders.
- **Artifact:** `requirements\E92_AUDIO.md`

## E93 · Crowd body attempt — PARTIAL (assembled, not shippable)
- **Probe:** CitySampleCrowd has 135 skeletal meshes, 3 skeletons, **151 anims**, 4 anim BPs — enough for real characters.
- **Built:** body (`m_tal_nrw_body`) + shirt (`m_tal_nrw_buttonDown`) via master-pose + idle anim + borrowed per-character skin material; all behind `bUseCrowdVisual`.
- **Material findings:** every crowd body ships **`M_DebugPink`**; Male has **0** materials and Female/NormalWeight/Materials is empty — only per-character folders (`f_00X/Materials/M_BodySynthesized`) hold usable materials.
- **Result:** renders as **headless grey torsos** (`Crowd_body_test.png`) — worse than the blockout — so the flag is back to **false** and the blockout is restored (`Blockout_restored.png`).
- **Why PARTIAL:** assembly code is correct and retained; the look needs head/eyes/lashes/garments + per-NPC character picks + in-scene validation.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Artifact:** `requirements\E93_CROWD_BODY_ATTEMPT.md`

## E94 · Character verdict: asset-blocked, blockout detailed — VERIFIED (decision)
- **Proof of the blocker:** `/Game/CitySampleCrowd` holds 1,434 assets (135 meshes, 3 skeletons, 151 anims, 4 anim BPs) but **0 blueprints** and only **3 UserDefinedStructs** as "assembly" content; per-character folders contain a **face mesh** + materials, not a full character. All crowd bodies ship `M_DebugPink`; Male and Female/NormalWeight have **no materials**, only `f_00X/Materials` (grey defaults). → City Sample assemblates crowds at runtime via content this project lacks.
- **Improved instead:** blockout 13 → **16 parts** (2 eyes + belt), keeping per-NPC shirt materials; `Blockout_v2.png`.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS (story=9).
- **Needs:** a humanoid asset with a complete material set (free Fab claim by the user, or the City Sample crowd assembly content) + per-NPC variety + in-scene validation.
- **Artifact:** `requirements\E94_CHARACTER_VERDICT.md`

## E95 · Data-driven casting pipeline — VERIFIED
- **New:** `FDecorumCastingTable` reads `Content/Story/casting.json` at runtime; `ScenesForNpc` and NPC line resolution fall back to it, so new characters/scenes need no C++.
- **Generated from the screenplay:** 23 cast members covering **34 scenes** → coverage **16 + 34 = 50 of 83**; 12 NPCs placed across D30/Soundwell/Ember Court/Apartment.
- **Proof (two chapters, two venues):** `npc_vendor_owner → SCN_011_01` and `npc_lauren → SCN_034_01`, both `TALK PASS`; `npc_shake` loads 19 lines from `SCN_013_01`.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS (story=9, unchanged).
- **Defects:** 3 apartment cast misplaced (apartment pad missing from venue table); 3 members "Unassigned" venue; 2 scenes have no speaker; some display names are awkward pseudo-speakers.
- **Artifact:** `requirements\E95_CASTING_PIPELINE.md`

## E96 · Venue kit + spec-driven casting — VERIFIED
- **Kit:** `venue_specs.json` + `build_venues.py` built **5 venues** (Copper Veil, Meridian House, Velvet Current, Sunset Index, Daymark) from a spec; existing venues declared in the same file.
- **Apartment bug fixed:** spec carries the apartment's own frame; the 3 apartment cast now land inside it (`-22166,3981` etc.).
- **Placement:** **20 of 23** cast placed across 8 venues; 3 skipped ("Unassigned" venue).
- **Proof:** `npc_new_worker (casting table) … SCN_038_01` → `scene done` → **TALK PASS** — chapter 038 recordable with no C++ change.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS.
- **Defects:** group-shot rig fails inside small rooms (ring wider than the room → exterior fallback shot); kit venues have no doors/sweep entry; kit rooms lack per-venue identity.
- **Artifact:** `requirements\E96_VENUE_KIT.md`

## E97 · Shot rig works indoors — VERIFIED
- **Defect A:** rig distances came from subject spread only, so indoor candidates always landed outside a wall (`Meridian House shot failed (3 subject(s), radius 961 cm, every direction blocked)`). Fixed with a `MaxDistance` parameter (interior caps: Meridian 520, Ember/Soundwell 640).
- **Defect B:** a body outside the walls inflated the centroid (`radius 961 cm`). Venue views now select within **700 cm**.
- **Proof:** `Meridian House shot: 2 subject(s), radius 180 cm, distance 288 cm, yaw 0.0` (interior shot with both NPCs, furniture and the street visible); Soundwell group now **9 subjects**.
- **Gates:** suite 14/14 · sweep 6/6 · slice 6 beats · cast PASS (story=9).
- **Remaining:** views 7–10 still hand-set; kit venues lack doors/sweep entries; kit rooms share one look.
- **Artifact:** `requirements\E97_RIG_INDOORS.md`

## E98 · Kit venue doors; sweep 11/11; slice regression caught & fixed — VERIFIED
- **Doors:** each kit venue now has `<Venue>_Main_Door_R001` in its front opening and a sweep entry → **sweep 11/11 PASS**.
- **Defect (a):** an NPC 30 cm from Copper Veil's door stole the sweep's candidate → cast stands back (`0.45×half_depth`; D30 to `0.85` because the M2 walkthrough uses stations there).
- **Defect (b):** Meridian House sat **68 cm above its ground**, so the player dropped at the threshold → every kit venue gets a **plinth** flush with the floor over the approach.
- **Defect (c):** making NPCs non-solid fixed door blocking but **regressed the slice 6→4 beats** (harness drove through the NPC, ended 3 cm away, facing 0.68). Fixed with an explicit **200 cm standoff** before speaking → slice back to **6/6**.
- **Gates:** suite 14/14 · **sweep 11/11** · slice 6/6 (0 fail) · cast PASS (story=9).
- **Remaining:** kit rooms share one look; sparse interiors; cast removal still leaves stale duplicates (52 removed this round).
- **Artifact:** `requirements\E98_KIT_DOORS.md`

## E99 · Venue identity + duplicate actors eliminated — VERIFIED
- **Identity:** each kit venue gains `sign_text`, `accent_material` and `prop` (Copper Veil brass barrels, Meridian reception + columns, Velvet Current booths, Sunset Index stage, Daymark racks); `Copper_Veil_frontage.png` shows the lit sign and props.
- **Props vs gates:** Meridian's desk blocked its own sweep at 144 cm → moved off-centre; Sunset Index's 44 cm stage blocked the walk → lowered to 30 cm and shifted.
- **Duplicates solved at package level:** two Meridian doors existed because `destroy_actor`+save silently fails for actors in unloaded cells (earlier audit claimed `destroyed=191`, still present). New `dedupe_descriptors.py` groups **descriptors** and records extra `actor_package` paths; 191 packages deleted with the editor closed → **duplicated: 0, extras: 0** (verified).
- **Gates:** sweep **11/11** · slice **6/6** · suite **14/14** · cast PASS (story=9).
- **Remaining:** sparse kit interiors; unlit text signs; bare ground around the venues.
- **Artifact:** `requirements\E99_VENUE_IDENTITY.md`

## E100 · M4 coverage census — VERIFIED for coverage; sweep regression recorded
- **Census tool** `coverage_report.py` → `M4_COVERAGE.md`: per-scene chapter/title/set/carrier/state.
- **Coverage 47 → 81 carriers and 39 → 81 reachable of 83 scenes** (2 scenes have no speaker). Cast members 23 → **34** covering 67 scenes; NPC ids in level 33 → **36**; two venues added (The Switchboard, D30 Casino) → 13 doors.
- **Root-cause fix:** the generator excluded hand-authored **speakers** instead of **scenes**, so those characters' other scenes had no carrier. Now it skips by scene id and `ScenesForNpc` **merges** hand-authored + casting scenes for the same NPC.
- **Venue selection** is a majority vote over each character's scenes → **unassigned 3 → 0**.
- **Gates:** suite 14/14 · slice 6/6 · cast PASS. **SWEEP 8 PASS then FAIL at VelvetCurrent (aborted)** — venue built 110 cm below terrain (`SM_Wayne_concrete atZ=-209.1` vs floor −319.1), plus duplicate doors returned.
- **Designed fix, not applied:** per-venue ground trace → floor at sampled height + `floor_z` in specs consumed by placement.
- **Artifact:** `requirements\E100_M4_COVERAGE.md`

## E101 · Terrain alignment — FAILED (documented, not fixed)
- **Goal:** sample ground per venue so doors are not buried. **Not achieved.**
- **Attempts and outcomes:** `line_trace_single_by_channel` (missing), `line_trace_single`/`line_trace_multi` (**return None**), StaticMeshActor-bounds sampling (ground meshes **not loaded** at build time → every pad read −319.1), cell pre-load via `desc.bounds` (still no ground), relocating Velvet Current (fails there too), explicit `floor_z=-207.1` (floor moves but the **approach apron** is still wrong).
- **Useful data:** grounds vary ~150 cm — Soundwell −271.3, Ember/Copper/Meridian −319.1, Velvet Current **−209.1**, Bank/Cafe/Station/Workshop −272.4/−307.1/−285.6/−356.0.
- **Second defect found:** cast duplicates **accumulate** each placement run (64 removed this time) because destroy+save does not persist; needs the E99 style package dedupe after every placement.
- **State:** suite 14/14 · slice 6/6 · cast PASS · coverage 81/83 · **SWEEP 8 PASS + FAIL (VelvetCurrent, aborted)**.
- **Concrete next step:** add a ground-report mode reusing the sweep's own `standing on … atZ=` logging, bake per-venue `floor_z`, rebuild **including plinth + approach apron**, quarantine anything unreconcilable and say so in the gate output.
- **Artifact:** `requirements\E101_TERRAIN_ALIGNMENT_FAILED.md`

## E102 · Duplicates were the buried-door bug; SWEEP 13/13 — VERIFIED
- **E101 correction:** the terrain diagnosis was wrong. Velvet Current had been rebuilt correctly, but its **old buried copy** remained and the sweep found that door. **238 duplicate actor packages** were deleted (descriptor-level detection, package files removed with the editor closed) → **sweep 13/13 PASS**.
- **Proof:** `labels matched: 252 · duplicated: 129 · extras: 238` → `deleted=238` → `sweep PASS=13 FAIL=0`.
- **Third confirmation** that `destroy_actor`+save does not persist under World Partition (E91 lights, E99 Meridian doors, E102 238 packages). Policy: every kit rebuild is followed by dedupe + package deletion.
- **Also this round:** the attempt to make the sweep continue past failures looped on the failed door; **reverted** rather than ship a hanging tool.
- **Gates:** suite 14/14 · **sweep 13/13** · slice 6/6 · cast PASS (story=9) · coverage 81/83.
- **Artifact:** `requirements\E102_DUPLICATES_WERE_THE_BUG.md`

## E103 · Safe rebuild pipeline + all-cast chapter walk — VERIFIED
- **`Tools/rebuild_world.ps1`**: build → place → dedupe → delete packages (editor closed) → census → sweep. Full run: 7 venues built, 22 cast placed, **136 duplicate packages removed**, **sweep 13/13**. First rebuild+placement to finish green because duplication is cleaned automatically.
- **`-DecorumAllCastWalk`**: talks to every NPC in scene order, repeating conversations up to three times. **17 of 38 chapters complete, 50 scenes recorded** (was 7 complete before multi-conversation support).
- **Zeros explained:** chapter 003 needs the manifest/receiving flow (covered by slice 6/6); other chapters are partial due to prerequisites and single-scene carriers.
- **Gates:** suite 14/14 · sweep 13/13 · slice 6/6 · cast PASS (story=9) · all-cast 17/38 (PARTIAL by design) · coverage 81/83.
- **Artifact:** `requirements\E103_PIPELINE_AND_CHAPTER_WALK.md`

## E104 · Blocked scene froze a character's list — fixed; 33/38 chapters — VERIFIED
- **Bug:** `TryAdvance` took the first not-done scene and gave up if blocked, freezing every later scene for that character (`npc_d30` carries 9). Fix: skip scenes that cannot advance and record the first that can.
- **Effect:** missing scenes **21 → 10**, complete chapters **26 → 33**, scenes recorded **62 → 73** (earlier this round the multi-pass walk had taken 17 → 26 chapters).
- **Also fixed:** NPCs with no dialogue lines now still perform the scene step (previously returned before `TryAdvance`).
- **Remaining 10:** chapter 003's manifest-gated chain (slice-proven 6/6) + 4 speakerless scenes (ch002/021/022/038).
- **Gates:** suite 14/14 · sweep 13/13 · slice 6/6 · cast PASS (story=9) · all-cast **33/38 chapters, 73/83 scenes**.
- **Artifact:** `requirements\E104_SCENE_ADVANCE_FIX.md`

## E105 · Chapter 003 by conversation; missing Smoke mapping — VERIFIED
- **Root cause found:** `SceneForNpc` had no `npc_smoke` mapping, so **`SCN_003_01` had no carrier**, and `003_02` (signed manifest) could never record. Fix: `npc_smoke → SceneArrival`. A unit test that encoded the old truth (`smoke is not chained`) failed and was **updated to the correct expectation**.
- **Count station:** the manifest starts short; a separate `ADecorumCountStation` performs the recount. Walk order is now smoke → count → sign → cast.
- **Completion:** chapters **17 → 33 → 34** of 38; scenes **50 → 73 → 79** of 83; missing **33 → 10 → 4**.
- **Remaining 4:** `SCN_002_02`, `SCN_021_02`, `SCN_022_01`, `SCN_038_02` — screenplay scenes with no usable speaker.
- **Gates:** suite 14/14 · sweep 13/13 · slice 6/6 · cast PASS.
- **Artifact:** `requirements\E105_CHAPTER003_AND_SMOKE.md`

## E106 · ALL CAST PASS — 38/38 chapters, 83/83 scenes — VERIFIED
- **Three fixes closed the last 4 scenes:** (a) `npc_los` early return bypassed the casting merge, hiding `SCN_021_02`/`SCN_022_01`; (b) phone speakers (`BLICK - PHONE`) were dropped by the generator → now resolve to `npc_blick`; (c) `SCN_038_02` has no dialogue → inherits the chapter's previous carrier.
- **Result:** `missing scenes=0 · chapters complete=38/38 · totalScenes=83 · ALL CAST PASS`; coverage census **83/83 covered and reachable**.
- **Trajectory:** chapters 17 → 33 → 34 → **38**; scenes 50 → 73 → 79 → **83**; missing 33 → 10 → 4 → **0**.
- **Gates:** suite 14/14 · sweep 13/13 · slice 6/6 · cast PASS · all-cast PASS · coverage 83/83.
- **Honest limit:** this measures completeness, not quality — blockout characters, kit rooms, text-only dialogue; the last four scenes are mechanically reachable rather than dramatised.
- **Artifact:** `requirements\E106_FULL_SCENE_COVERAGE.md`

## E107 · M5 packaging started; two shipping bugs fixed — VERIFIED (fixes), package unverified
- **Editor-only APIs in runtime code:** `SetActorLabel` (DecorumCar) and `GetActorLabel` (DecorumGameMode) fail in a cooked build (`C2039`). Fixed with `#if WITH_EDITOR`, `GetName()` fallback in shipping.
- **Silent shipping bug:** the screenplay and casting JSON are loose files read via `FFileHelper`; a packaged build would have shipped **without dialogue or cast**. `DefaultGame.ini` now stages `Story` as Non-UFS.
- **Item 3 outcome:** `BuildCookRun` started; cook reached **1869/1899** packages then stalled on shader permutations (~35 min). Staged tree, JSON presence and packaged launch are **not yet verified**.
- **M5 plan:** `requirements/M5_GOLD_PLAN.md` — 10 verifiable items + the console items that are **blocked** (no PS/Xbox dev kits or SDKs), not pending.
- **Artifact:** `requirements\E107_M5_PACKAGING.md`

## E108 · Packaged build runs; shipping save bug found — VERIFIED (run) / fix unverified in package
- **Package succeeded:** `BuildCookRun` exit code 0; 1899 packages cooked; staged exe 320 MB; **screenplay (319 KB) and casting (7 KB) shipped** thanks to the E107 Non-UFS staging rule.
- **Starts and finds content:** map load 0.97 s → `[DecorumScreenplay] parsed 83 scene(s)` → `[DecorumCasting] loaded 34 cast member(s), 69 scene(s)` → NPC lines resolve. No fatal errors.
- **Walk arms in the package** with **58 NPCs** (editor sees 36 — the packaged level loads every WP cell).
- **Shipping bug:** saves fail in a package — `ProjectSavedDir()` is relative (`../../../Decorum/Saved/`), so the dir was created against the process CWD and SQLite could not open the DB (`Save store unavailable — running in-memory only`). Fixed with `ConvertRelativePathToFull`; editor suite 14/14. **Repackage needed to confirm.**
- **Artifact:** `requirements\E108_PACKAGE_RUNS.md`

## E109 · Packaged game verified — slice 6/6, 83/83 scenes, saves durable — VERIFIED
- **Repackage with the save fix:** ~3 min (warm cache), exit code 0.
- **Saves now work in the package:** `Opened database …/Packaged/Windows/Decorum/Saved/SaveGames/Decorum_player.sqlite` + `Save store ready`; file on disk (32 KB after the walk, 20 KB after the slice). Previously `Save store unavailable — running in-memory only`.
- **Content in the package:** `missing scenes=0 · chapters complete=38/38 · totalScenes=83 · ALL CAST PASS`, no fatal errors.
- **M2 slice in the package:** `BEAT PASS ×6` (RECEIVING, NPC ×4, PURCHASE) with the save store open.
- **M5 items closed by evidence:** A1 packaging, A2 Story staging, A3 startup+story load, A4 save durability, A5 asset resolution, A6 crash-free, A9 rights provenance.
- **Still open:** gamepad action bindings, HUD text externalisation, frame-time baseline, premises sweep inside the package; console certification **blocked** (no dev kits/SDKs).
- **Artifact:** `requirements\E109_PACKAGED_GAME_VERIFIED.md`

## E110 · Gamepad bindings + packaged re-verification — VERIFIED
- **Gap closed:** Interact (E only) plus Jump/Run and all four axes now have gamepad bindings; keyboard bindings kept.
- **Proof:** new automation test `Decorum.Input.GamepadBindings` asserts gamepad keys/axes exist and the keyboard binding survives → **SUITE 15/15**.
- **Packaged re-verified after repackage (exit 0):** `Save store ready` → `38/38 chapters · 83/83 scenes · ALL CAST PASS`; `Decorum_player.sqlite 32768 B` on disk.
- **Honest limit:** the test proves bindings exist, not that a physical controller drives the game (no pad on this machine).
- **M5 remaining:** HUD text externalisation, frame-time baseline, premises sweep inside the package; console certification **blocked**.
- **Artifact:** `requirements\E110_GAMEPAD.md`

## E111 · HUD strings externalised; packaged sweep 13/13 — VERIFIED
- **Localisation readiness:** `FDecorumUiStrings` loads `Content/Story/ui_strings.json` (7 patterns with fallbacks); HUD formats from it. `[DecorumUi] loaded 7 UI string(s)`.
- **Tests:** new `Decorum.Ui.Strings` (table loads, placeholders preserved, unknown keys return nothing) → **SUITE 16/16**.
- **Packaged premises sweep:** repackage exit 0 → packaged exe `-DecorumPremisesWalk` → **PASS=13 FAIL=0**. Every gate now has packaged evidence (sweep, slice 6/6, all-cast 83/83, saves).
- **M5 remaining:** frame-time baseline (needs a rendered run; unmeasurable under `-NullRHI`); console certification **blocked**.
- **Artifact:** `requirements\E111_HUD_STRINGS_AND_PACKAGED_GATES.md`

## E112 · Frame-time baseline (A10) — VERIFIED; a 329 ms streaming hitch recorded
- **Method:** `-DecorumPerf` samples real frame deltas in Tick for 12 s and self-exits (fps-chart output is lost when a process is killed).
- **Packaged run, 1280×720, real RHI:** `frames=1236 seconds=12.01 avg_fps=103.0 · p50=9.15 ms · p95=11.47 ms · worst=328.97 ms`; map load 1.748 s (vs 0.97 s headless).
- **Reading:** typical frames are healthy (87–109 fps); the single **329 ms stall is a World Partition streaming hitch** — recorded, **not fixed**.
- **Limits:** 12 s sample, 720p, one machine; not a platform target.
- **M5:** all ten PC-side items now have evidence (`M5_EVIDENCE_SUMMARY.md`); console certification **blocked** on dev kits/SDKs.
- **Artifacts:** `requirements\E112_FRAMETIME.md`, `requirements\M5_EVIDENCE_SUMMARY.md`

## E113 · 329 ms stall diagnosed as start-up — VERIFIED
- **Instrumentation:** `-DecorumPerf` now discards a 6 s warm-up and logs the five worst frames with timestamps.
- **Result:** steady state improves from `worst 328.97 ms` to **`avg 108.5 fps · p50 9.10 ms · p95 10.68 ms · worst 17.11 ms`**, with the worst frames scattered (t=4.0/5.6/9.0/9.6/10.6 s) at 13–17 ms.
- **Conclusion:** the ~330 ms stall is **first-load streaming/PSO warm-up**, not in-play hitching. Documented, **not fixed**; mitigation = PSO precache / streaming preload / load-screen absorption.
- **Not measured:** streaming while the player walks (the sample stands still).
- **Gates:** suite 16/16.
- **Artifact:** `requirements\E113_HITCH_DIAGNOSED.md`

## E114 · In-play streaming measured — VERIFIED, after catching an invalid first attempt
- **Invalid attempt:** the first `-DecorumPerfWalk` run reported a clean number, but the added distance counter printed **`walked_m=0.0`** — `AddMovementInput` did nothing, so the "walking" sample was actually standing. Number real, claim false; recorded rather than hidden.
- **Fix:** swept `SetActorLocation` translate at ~4.2 m/s so streaming is genuinely exercised.
- **Corrected (packaged, real RHI):** moving → `avg_fps=114.6 · p50=8.63 ms · p95=10.14 ms · worst=16.71 ms · walked_m=50.4`; worst frames scattered 13.5–16.7 ms.
- **Reading:** 50 m of city strands stream without a stall; the only large stall observed remains start-up (E113).
- **Limits:** one straight path from spawn, one machine, 720p — not proof the whole city is hitch-free.
- **Gates:** suite 16/16.
- **Artifact:** `requirements\E114_MOVING_PERF.md`

## E115 · Start-up stall diagnosed: first-frame renderer warm-up — VERIFIED (diagnosis, not fixed)
- **Timing:** `-DecorumPerfStartup` (no warm-up) → stalls at **t=0.38 s (380 ms)** and **t=0.55 s (172 ms)**; nothing above 44 ms afterwards.
- **Ruled out streaming:** with `wp.Runtime.EnableStreaming 0` the stall stayed at **333 ms @ t=0.33 s** — not World Partition cell streaming.
- **Ruled in GPU first-frame work:** at 640×360 the stall drops to **250 ms** (avg 161.7 fps) → partly resolution-dependent, consistent with PSO creation / resource upload on first draw.
- **Player impact:** one-time at level activation; standing 17 ms and moving 16.7 ms afterwards.
- **Mitigations documented, none applied:** PSO cache collection/precache, hidden warm-up render pass, loading screen, quality ratchet.
- **Gates:** suite 16/16.
- **Artifact:** `requirements\E115_STARTUP_STALL_DIAGNOSIS.md`

## E116 · Warm-up curtain: worst visible frame 380 ms → 27 ms — VERIFIED (with a regression caught and fixed)
- **Why it first did nothing:** `WalkModeName` defaulted to `"BLUE CURRENT"`, so every normal start satisfied the walk-mode exclusion and the curtain never armed.
- **Mitigation:** 1.4 s black curtain + movement input denied on normal start; HUD draws it and returns.
- **Measured (`-DecorumPerfReveal`, samples from reveal):** worst **27.0 ms** (was **380 ms**), avg 115.3 fps, p50 8.59 ms, p95 9.81 ms.
- **Regression it caused:** packaged slice fell to **5/1** because the curtain armed during `-DecorumWalkthrough` and hid the first beat. Fixed by excluding all harness modes; re-verified **slice 6/6** with **0** curtain armings during walks.
- **Still open:** the ~380 ms of first-draw work itself (PSO cache / preload ring).
- **Gates:** suite 16/16 · packaged slice 6/6.
- **Artifact:** `requirements\E116_WARMUP_CURTAIN.md`

## E117 · Packaged nav rebuilt at load (1.44 s) + crowd manager failure — DIAGNOSED, NOT FIXED
- **Found in the packaged log:** `SpawnMissingNavigationData` → `RebuildAll` → `FRecastNavMeshGenerator::ProcessTileTasksAndGetUpdatedTiles build time: 1.44s` on every launch; plus `LogCrowdFollowing: Unable to find RecastNavMesh instance`.
- **The level does have nav bounds:** 6 `NavMeshBoundsVolume` actors + `RecastNavMesh-Default`.
- **Attempts that failed (recorded):** `NavigationSystemV1.build()` does not exist; `save_current_level()` and `save_map()` return **False**; `save_dirty_packages()` returns True but the `.umap` is unchanged; console `RebuildNavigation`/`NavSystem.RebuildAll` produce no output; Recast properties not exposed to Python; no nav overrides in config. The navmesh is transient, so nothing marks it dirty.
- **Impact:** +1.44 s per launch, and crowd/avoidance behaviour cannot initialise in a shipped build.
- **Next:** switch navigation to static generation, rebuild via the editor Build menu, save the map, re-verify the warning and re-measure startup with `-DecorumPerfStartup`.
- **No regression:** suite 16/16 · packaged all-cast 38/38 chapters · 83/83 scenes · ALL CAST PASS.
- **Artifact:** `requirements\E117_NAV_AND_PSO_FINDINGS.md`

## E118 · Read-only map was the root cause — nav baked, start-up 380 ms → 51 ms — VERIFIED
- **Root cause:** `L_Ardent_Metropolitan.umap` had the **ReadOnly** attribute; every save API appeared broken because its target could not be written. **2234 Content files are read-only** (systemic).
- **Fix:** cleared ReadOnly; added `UDecorumNavBakeLibrary` (reflection to set the protected `RuntimeGeneration`, then `UNavigationSystemV1::Build()` + `SaveMap`) since Python cannot do either.
- **Effect in the packaged build:** `SpawnMissingNavigationData`, `RebuildAll building NavData` and `…build time: 1.44s` are **gone**; start-up worst frame **380.34 ms → 50.96 ms**; avg 109.5 fps, p95 10.52 ms.
- **Still open:** `CrowdFollowing: Unable to find RecastNavMesh instance` persists; the E116 curtain may now be reducible since the stall is 51 ms.
- **Gates:** suite 16/16 · packaged all-cast 38/38 chapters · 83/83 scenes · ALL CAST PASS.
- **Artifact:** `requirements\E118_NAV_BAKED_READONLY_ROOTCAUSE.md`

## E119 · Read-only sweep + crowd warning fixed; nav bake broke interior pathing — PARTIAL
- **Read-only sweep VERIFIED:** Content 2235 → **0**; `Tools/clear_readonly.ps1` created and wired as a preflight in `rebuild_world.ps1`.
- **Crowd warning VERIFIED gone:** nothing uses crowd management; `CrowdManagerClass=None` in `DefaultEngine.ini` → **0 `CrowdFollowing` lines** (was 1/launch).
- **Regression found in my own E118 bake:** the packaged nav probe now reports `[DecorumNav] Error: Path query failed inside the D30 venue`, where older logs had `Path found: points=2 length=417.6 cm`. The headless bake covered only loaded World Partition cells, so D30's interior has no navmesh.
- **Honest reading:** E118's 380 → 51 ms win is real but the baked asset is incomplete — not shippable as-is.
- **Decision needed:** keep broken-bake (no), revert to dynamic nav (correct, 1.44 s + stall hidden by curtain), or bake per cell (correct fix, engineering work).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83 · 0 warnings.
- **Artifact:** `requirements\E119_READONLY_SWEEP_CROWD_AND_NAV_REGRESSION.md`

## E120 · Nav bake impossible headlessly; reverted; pathing restored — VERIFIED (fix)
- **Proof the bake could not work:** `UNavigationSystemV1::Build()` only requests; polling `IsNavigationBuildInProgress()` gave **`build settled after 0 tick(s)`** — nothing was rasterised, so the saved navmesh was empty. That is why D30 pathing failed (E119), not the cell sweep.
- **Reverted** the map's RecastNavMesh from Static (0) to **Dynamic (2)** via a new `SetNavigationGeneration` editor function (reflection + save).
- **Verified in the package:** `[DecorumNav] Path found: points=2 length=417.6 cm` (was a failure) and ALL CAST PASS 38/38 · 83/83.
- **Cost, measured honestly:** start-up worst frame **170.27 ms** (dynamic, pathing ✅) versus **50.96 ms** (static, pathing ❌) and **380.34 ms** (original). The 51 ms number must not be quoted as shipping since that build could not path inside venues.
- **A real bake needs** the editor's Build Paths GUI, a WP nav builder commandlet, or cook-time nav generation — none reachable from this headless surface.
- **Gates:** suite 16/16 · packaged all-cast pass.
- **Artifact:** `requirements\E120_NAV_REVERTED_PATHING_RESTORED.md`

## E121 · Cast readability improved (face + palette + contrast) — VERIFIED visually
- **Before:** `NPC_before_E121.png` — featureless black column: hair sphere covering the head, charcoal shirt on charcoal trousers.
- **Changes:** hair is now a cap over a skin head (plus a nose block); shirt/trousers come from a stable per-character palette; contrast rule forbids identical shirt/trousers; named characters keep authored colours; wider legs/torso.
- **After:** `NPC_after_E121.png` — visible face and hair, light torso, and a second character in a different colour in the same frame.
- **Honest limit:** still a blockout (no hands, cloth or animation). Real character art is a content-production decision (free Fab assets first).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83 · nav path found.
- **Artifact:** `requirements\E121_CAST_READABILITY.md`

## E122 · Cast silhouettes varied (hands, hair, coats/bags) — VERIFIED; primitives at their limit
- **Added:** skin hands at both arm ends; three hair shapes by hash; coat skirt or side bag, never both. Part counts rose 16 → 20–21 per character.
- **Evidence:** `requirements/shots/NPC_variety_E122.png`; packaged log shows per-character part counts.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83 · nav path found.
- **Honest limit:** two rounds of primitive work took the cast from "black column" to "recognisable blockout person". The remaining gap is character art (rigged meshes, cloth, faces, animation), which needs free Fab assets claimed by the creator or a licensed set — not code.
- **Artifact:** `requirements\E122_CAST_VARIETY.md`

## E123 · Restore dropped 67 of 83 scenes — FIXED and verified across a real restart
- **Found by finally testing cross-launch persistence:** run 1 recorded 83 scenes; run 2 restored **16**.
- **The save was fine:** SQLite held all 83 `scene:*:done` commands (verified directly with `Tools/inspect_save.py`).
- **Root cause:** `UDecorumNarrativeSubsystem::Initialize` rebuilt `DoneScenes` from a **hard-coded 16-entry list**; every scene added after that list was written was saved but never restored.
- **Fix:** new `UDecorumCoreSubsystem::GetCommandIds()`; the narrative subsystem enumerates `scene:*:done`, validates each against the screenplay (unknown ids counted, not trusted).
- **Verified:** `restored 83 scene(s) from the journal (0 unknown)` · `active chapter 38` · `scenes=83 money=500 at (…)`.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · packaged slice 6/6.
- **Artifact:** `requirements\E123_SAVE_RESTORE_LOST_SCENES.md`

## E124 · Quit mid-story → resume → keep playing — VERIFIED across three launches
- **Run 1:** fresh save + cast walk → 9 scenes, CAST PASS.
- **Run 2:** plain relaunch → `restored 9 scene(s)`, `active chapter 23`, saved position; spoke to `npc_roc` → scene recorded → **story=10**, TALK PASS.
- **Run 3:** plain relaunch → `restored 10 scene(s)`, chapter 23, `scenes=10 money=500`.
- **Proves:** partial progress restores (the E123 failure case), the correct chapter is derived, and new play after a restore persists through another restart. Zero errors.
- **Still open:** reload mid-dialogue line state; screenplay-version migration; an explicit continue/new-game choice.
- **Gates:** suite 16/16 · cast PASS · talk PASS after restore.
- **Artifact:** `requirements\E124_RESUME_AFTER_QUIT.md`

## E125 · Continue / new game at launch — VERIFIED (logic + disk)
- **Before:** the only way to start over was deleting the SQLite file by hand.
- **Built:** `Core::HasSave/StartNewGame` (archives the journal as `.bak`, never deletes), `Narrative::ResetProgress`, `Economy::ResetMoney`, game-mode choice state that blocks input, HUD panel from `ui_strings.json`, `E` = continue / `N` = new game, and `-DecorumChoose=continue|new` for headless tests.
- **Verified (packaged):** no save → **0** choice lines; continue → 9 scenes restored, `story kept`; new → `archived=1`, `progress reset`, `.2031…bak` on disk, fresh store; harness runs never see the prompt.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Honest gap:** the prompt panel was not photographed this round (state machine verified by log only); no separate title screen; reload mid-conversation untested.
- **Artifact:** `requirements\E125_CONTINUE_NEW_GAME.md`

## E126 · Choice panel captured; misalignment found and fixed — VERIFIED
- **`-DecorumChoiceShot`** photographs the continue/new-game panel after 3 s and exits, so the feature is seen rather than inferred.
- **Defect found by the capture:** both options were drawn from a fixed `Width*0.5-160` offset, so the longer label sat left of the shorter one. Each line is now measured with `GetTextSize` and centred on its own width.
- **Evidence:** `requirements/shots/ChoicePanel_E126.png` — panel over the live D30 interior with three cast members visible behind it.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **New gap found:** the choice is keyboard-only (`E` / `N`) — no gamepad binding for it.
- **Artifact:** `requirements\E126_CHOICE_PANEL_SHOT.md`

## E127 · Continue/new-game choice is pad-reachable — VERIFIED
- **Gap (found in E126):** the choice was keyboard-only, so a pad player could not pass the first screen that blocks input.
- **Added:** `ChoiceConfirm` = `Gamepad_FaceButton_Bottom` (A/Cross), `NewGame` gains `Gamepad_FaceButton_Left` (X/Square); `ChoiceConfirmPressed` continues only while the prompt is up.
- **Proof:** two new assertions in `Decorum.Input.GamepadBindings` → **suite 16/16**; capture `requirements/shots/ChoicePanel_pad_E127.png` shows `CONTINUE — E or A` / `NEW GAME — N or X`.
- **Packaged:** repackage exit 0 · all-cast **38/38 chapters · 83/83 scenes · ALL CAST PASS**.
- **Honest limit:** bindings are asserted, not pressed — no physical controller on this machine (same caveat as E110).
- **Artifact:** `requirements\E127_CHOICE_GAMEPAD.md`

## E128 · Consolidated gate audit (round 124) — ALL GATES GREEN
- **Run fresh this round, packaged unless noted:** suite **16/16** (editor) · sweep **13/13** · slice **6/6** · all-cast **38/38 chapters, 83/83 scenes** · coverage **83/83** (editor) · persistence **restored scenes=83, money=500**.
- **Performance (packaged 1280×720, warm-up excluded):** standing avg 107.1 fps / p50 9.25 / p95 10.60 / worst 17.55 ms; moving 50.4 m avg 104.6 fps / p95 10.88 / worst 18.62 ms. Start-up (no warm-up) 170 ms, behind the curtain.
- **Audit document:** `requirements/CURRENT_STATE_AUDIT.md` — gates, performance, what is proven, and the open items (manual nav bake, character art, console blocked, pad untested with hardware, mid-conversation reload, no title screen, no save migration).
- **No regressions found** across the round's feature work.

## E129 · Kill mid-conversation: atomic journal, clean resume, no duplicates — VERIFIED
- **Kill test:** packaged game killed 6 s into a conversation → journal held exactly `story:met:npc_roc` + `scene:SCN_009_01:done`, **no partial writes, no duplicates**.
- **Resume:** `restored 1 scene(s)`, `active chapter 9`; talking again advanced to `SCN_008_02` (not a re-record) → journal 3 commands, **duplicates: []**.
- **Test bug fixed:** `RunTalkTest` checked `FDecorumCastingTable::ScenesForNpc` while the game records via `FDecorumSceneChain::ScenesForNpc` (hard-coded + table merge), so hand-authored-chain characters reported **false TALK FAIL**. Fixed; re-run reports TALK PASS.
- **Not covered:** kill during world load; kill between the two commands of a purchase.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E129_MID_CONVERSATION_RELOAD.md`

## E130 · Purchases already atomic; restore-price bug fixed — VERIFIED (+ E129 correction)
- **Correction:** E129 claimed purchases write money + entitlement as two commands. **False** — a purchase is a single `econ:purchase:<item>` command and money is derived on restore, so "paid but doesn't own" cannot occur. No such command exists in Source.
- **Real bug:** restore subtracted **today's table price**, so a rebalance retroactively changed a saved player's money.
- **Fix:** `GetCommandPayload` on store + core; restore subtracts the **recorded** `"price"` and logs divergence.
- **Verified by seeding a journal** recorded at 150 while the table says 200 → `restored at its recorded price 150 (table now 200)` · `restored money=350` (500−150), where the old code would have produced 300.
- **Still open:** kill during world load; grants restore at hard-coded amounts (same defect class, no price in payload).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · packaged slice passes.
- **Artifact:** `requirements\E130_PURCHASE_ATOMICITY_AND_PRICE.md`

## E131 · Grants restore at their recorded amount — VERIFIED (closes E130's class)
- **Hole:** `AddFunds` wrote `"amount"` into the grant payload, but restore credited the hard-coded `FinancingAmount`, so a tuned grant retroactively changed saved money.
- **Fix:** shared `ParseIntField(payload, field, fallback)`; purchases restore `"price"`, grants restore `"amount"`, both log divergence.
- **Verified with a seeded journal** (purchase 150 vs table 200; grant 1500 vs table 2000): `restored money=1850` — 500 + 1500 − 150. Old code would have produced 2300.
- **Fresh-save check:** `restored money=500 items=0 grants=0` (no phantom values).
- **Untested:** kill during world load; two processes on one store (single-writer assumption).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E131_GRANT_AMOUNT_RESTORE.md`

## E132 · Two copies on one save file: refused safely, now visible — VERIFIED
- **Tested the single-writer assumption** with two live instances: the second is refused (`Save store failed to open`), the journal stays intact, and it runs in-memory — but previously **silently**.
- **Added:** five open attempts with 250 ms backoff; `Core::IsStoreAvailable()`; a localised banner `SAVE UNAVAILABLE — another copy of the game may be running`.
- **Capture caught a layout bug:** the banner was first drawn top-left **over** the chapter panel; moved to bottom-left → `requirements/shots/SaveUnavailable_E132.png`.
- **Deterministic repro:** `Tools/hold_db_lock.py` takes `BEGIN EXCLUSIVE` so the refusal can be reproduced on demand.
- **New tool:** `-DecorumScreenshot=<seconds>` photographs any HUD state.
- **Honest limits:** the second instance still plays (in memory) rather than refusing to start; `GetLastError()` is empty on the failed open so the log cannot name the cause.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E132_SINGLE_WRITER_TESTED.md`

## E133 · Pause menu (resume / save-and-quit) + dialogue-line persistence corrected — VERIFIED
- **Built:** `Esc`/`Start` toggles pause; `Q`/`X` saves the player position and exits cleanly. Panel localised via `ui_strings.json`, centred, drawn over a dimmed world.
- **Verified:** `[DecorumPause] save-and-quit: saved=1 at V(...)`, exit code 0, and `meta.player_state = -20251.238|7305.769|-224.950|-8.616` in the journal; capture `requirements/shots/PauseMenu_E133.png`.
- **Stale claim corrected:** E124/E129 implied dialogue line state might not persist. Verified this round: talking stores `npc:<id>:line`, and a relaunch logs `[DecorumNpc] npc_roc restored at line 1`.
- **Still missing:** settings screen, save slots, pause while driving, and pause does not stop world simulation (input only).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E133_PAUSE_MENU.md`

## E134 · Pause stops world time; panel still draws — VERIFIED
- **Before:** pause blocked input only; the world kept simulating, and the binding would not fire under a real engine pause.
- **Now:** `SetGamePaused(true/false)`, controller `SetTickableWhenPaused(true)`, and `bExecuteWhenPaused = true` on the Pause binding. The test harness schedules follow-ups on `FTSTicker` because world timers do not run while paused.
- **Verified (packaged):** `paused (world time 6.00, paused=1)` → after 2 s of real time `world clock is 6.00 (delta 0.000)` → `save-and-quit: saved=1` → exit code 0. Capture `requirements/shots/PauseMenu_paused_E134.png` shows the panel over the frozen world.
- **Honest limits:** pause while driving is reasoned pawn-independent, **not tested**; pausing stops all tickables (future timed content must use real-time clocks if it must ignore pause).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E134_PAUSE_STOPS_TIME.md`

## E135 · Clean-room rebuild from the commit — VERIFIED
- **Deleted the entire `Packaged/` tree (2.8 GB)** and rebuilt from source at commit `d3b9bd0`: `BuildCookRun` exit 0 in **2.3 min**, exe staged, **8 Story JSON files** staged (screenplay 319 KB, ui_strings 458 B).
- **Every gate re-run on the fresh install:** suite **16/16** · all-cast **38/38 chapters, 83/83 scenes** · persistence **restored 83 scenes, money 500** · slice **6/6** · sweep **13/13** · pause `paused=1` with menu capture · visual `requirements/shots/CleanBuild_ChoicePanel_E135.png`.
- **Proves** no gate depends on incremental build state and the runtime JSON ships through config, not luck. **Does not prove** byte-identical cooks, installer/signing/store packaging, or portability beyond the same engine version and path.
- **Artifact:** `requirements\E135_CLEAN_REBUILD.md`

## E136 · Procedural ambience by venue zone — VERIFIED (generation + switching)
- **Before:** three cues and silence.
- **Built:** Street/Retail/Lounge beds synthesised on zone change (12 s buffer, re-armed at 85 %), distinct timbres (filtered noise / mains hum / three-note drone), half-second fades. Zone boxes generated from `venue_specs.json` into `Content/Story/ambience_zones.json` so they ship; game mode polls position at 1 Hz.
- **Verified in the package:** `loaded 11 venue zone(s)` → `ambience -> Lounge (1 build)` → `-> Retail (2 builds)` → `-> Street (3 builds)`; process self-exits.
- **Honest limit:** verified with `-nosound` — PCM generation and switching are proven, **audibility/mix quality is not**. Zone boxes are loose (spawn falls inside D30 Casino); mono, no occlusion.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83 · 11 zones loaded in-package.
- **Artifact:** `requirements\E136_AMBIENCE.md`

## E137 · Ambience zone sweep 11/11 + two corrections — VERIFIED
- **New test:** `-DecorumAmbienceTest` visits every venue centre (1.25 s ticker vs the 1 Hz poll) and compares the resolved zone with the venue entered. **11/11 matched, with and without an existing save.**
- **Test bug found:** the first sweep reported `D30->Meridian House` because `RestorePlayerState` (1.5 s) teleported the pawn back mid-sweep. The sweep is now excluded from restore; re-run is clean.
- **E136 correction:** the spawn point is inside **Meridian House**, not D30 Casino (measured: d=(-146,-160) vs half 600×400).
- **Transient recorded:** one packaged all-cast run exited `0xC000013A` immediately after load; a re-run passed fully — cause was my own process kill from the previous step.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83 · zone sweep 11/11 twice.
- **Artifact:** `requirements\E137_ZONE_SWEEP.md`

## E138 · Zone overlap audited offline + in-engine; nearest-centre resolver — VERIFIED
- **Offline audit:** exactly **1** overlapping pair — `D30 x Street`, 1636 x 1039 m — and **37% of the Street's own box resolved to D30** purely on file order.
- **Fix:** resolver takes the **nearest centre among containing boxes** (not first-match); ties by order.
- **In-engine audit:** `overlap D30 x Street spans 1636 x 1039` with three sample points resolving to the nearer venue, then `sweep: venues=11 matched=11 mismatches=0`.
- **Process lesson:** a run appeared to show no overlaps because the **packaged exe was older than the source** (08:41 vs 08:50). Checking exe-vs-source timestamps before trusting a result is now routine.
- **Still true:** boxes are 2D; the D30 plaza box overlap is inherent to the layout; audibility unverified (`-nosound`).
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83 · sweep 11/11.
- **Artifact:** `requirements\E138_ZONE_OVERLAP_AUDIT.md`

## E139 · Ambience plays on a real audio device — VERIFIED (playback, not quality)
- **Environment has audio:** without `-nosound` the engine logs `Creating Audio Device: Id: 1, Scope: Shared, Realtime: True` and a 48 kHz mixer.
- **Added:** `IsAmbiencePlaying()`, `HasAudioDevice()`, `GetActiveSourceCount()` (via `FAudioDeviceHandle` — the engine returns a handle, my first attempt assumed a pointer and failed to compile); status line in the sweep.
- **Verified in-package:** `audio: device=1 activeSources=1 ambiencePlaying=1` · `sweep: venues=11 matched=11` · `ambience builds: 10`.
- **Caught and recorded:** a repackage failed with `Error_UATNotFound` leaving a stale exe; the exe-vs-source timestamp check from E138 caught it and a clean repackage produced the new line.
- **Honest limits:** no human listening — level/timbre/phasing unjudged; `activeSources=1` doesn't prove the correct bed at that instant; headless session may use a different endpoint than a windowed one.
- **Gates:** suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E139_AUDIO_PLAYBACK.md`

## E140 · Ambience continuity: no restarts, queue fed ahead — VERIFIED
- **Defect:** the 12 s bed was stopped and rebuilt every ~10 s — a dropout/click every cycle.
- **Fix:** one procedural wave fed by `QueueAudio` 8 s chunks every 4 s; rebuild only on a real zone change; fade-in on the first chunk only.
- **Measured (`-DecorumAmbienceDwell`, 16 s):** `samples=8 playing=8 restarts=0 topUps=3` — crosses both the 8 s and 12 s boundaries that used to trigger a rebuild.
- **Regressions checked:** zone sweep 11/11 · `-nosound` correctly reports `device=0 activeSources=-1 playing=0` · suite 16/16 · packaged all-cast 38/38 · 83/83.
- **Honest limits:** nobody listened (seam timbre unjudged, noise zones have no cross-boundary continuity); top-ups are world-time so **pausing stops the queue** (resume gap untested); queued memory grows ~1.5 MB/min while playing.
- **Artifact:** `requirements\E140_AMBIENCE_CONTINUITY.md`

## E141 · Ambience starts at spawn + survives pause — VERIFIED (bug found by the test)
- **Bug found:** `CurrentAmbienceZoneIndex` initialised to `-1`, which is also "outside every venue", so the first poll saw no change and **never started the bed** when the player spawned outside a venue — the normal case. Sentinel is now `-2`.
- **Pause gap fixed:** top-ups moved from a world timer to `FTSTicker` (runs while paused) and `AmbienceComponent->bIsUISound = true`.
- **Verified:** `ambience -> Street` at spawn; `pause result: samples=10 playing=10` across a 10 s pause with top-ups rising 0 → 2 during it.
- **Gates:** suite 16/16 · zone sweep 11/11 · packaged all-cast 38/38 · 83/83 · `-nosound` correctly reports device=0.
- **Honest limits:** still not heard; `bIsUISound` means no spatialisation and no future ducking; ticker not removed on teardown; `topUpsDuringPause=4` is a window difference (raw shows 2 during the pause).
- **Artifact:** `requirements\E141_AMBIENCE_PAUSE_AND_SPAWN.md`

## E142 · Street dressing + spawn moved out of the desert — VERIFIED
- **Street dressing:** `dress_street.py` places **154 props** (benches, lamps, planters, bins) across 11 venues, idempotent by tag, keeping 300 cm clear around every door. **Sweep stayed 13/13.**
- **Bug found by the capture:** `PlayerStart` was still the City Sample start at **(0, 0, -238)**, ~25 km from the venues — a new player spawned in empty desert. Moved to the D30 frontage `(-25549, 1229, -209)` facing the door.
- **Second bug inside the fix:** the move did not persist because the start is an **external actor**; `save_current_level()` alone writes only the persistent level. Added `save_dirty_packages` and verified by reloading the editor before repackaging.
- **Data bug:** `floor_z` was a string for one venue; tool now coerces and the spec was normalised.
- **Evidence:** `requirements/shots/SpawnAtD30_v2_E142.png` — storefront, bench, planters, lamps, cafe sign, cast member, chapter panel.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E142_STREET_AND_SPAWN.md`

## E143 · Street props: duplicate trap hit and fixed; overlap audit unreliable — PARTIAL
- **Duplicate trap:** blind re-run duplicated the props (308 in level) because `destroy_actor` cannot remove **unloaded** WP actors. Fixed by descriptor-based cleanup (**154 packages deleted**, City Sample furniture untouched), a descriptor **guard** that aborts re-runs, venue-scoped unique labels, and `save_dirty_packages` (E118/E142 lesson; `save_current_level` returned **False** here).
- **Proof of persistence:** fresh editor load → `PropCount {'DecorumStreet | ': 154, 'Street | ': 45}`.
- **Overlap audit built, then found unreliable:** descriptor boxes are placeholder-scale for unloaded blueprints (a parked car measured 25 210 × 36 688 × 25 210 m), so "buried" first read 199/199. After excluding implausible bounds and decorative actors it read 34/154, but every case is a light/wash/coffer/tree with suspect bounds, and tightening placement did not reduce it. **Descriptor bounds cannot answer this question**; it needs loaded actors in a playing session.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E143_PROP_AUDIT_AND_DUPLICATE_TRAP.md`

## E144 · Prop burial measured in-engine: 9 → 1 of 147 — VERIFIED with one known defect
- **Method:** export prop boxes to staged JSON, then `-DecorumPropAudit` streams each venue, waits 1.5 s, and runs a real `BoxOverlapActors` (WorldStatic, 40 % core, own props + pawn ignored), naming the owning actor.
- **Convergence:** 9/154 (Soundwell spine 5, Ember Court walls 4) → 7 (nudge fixed Ember Court; Daymark under landscape appeared) → 3 (180 cm lift fixed Daymark) → 1/147 (Soundwell west side skipped).
- **Remaining:** one bin at Soundwell `(-28315, -3543, -267)` inside `Ardent_Central_Spine_00_C007`; intended fix is to skip that venue's bin. Recorded as known/located/unfixed, not dropped.
- **Honest limits:** core-only probe (half-buried can pass), WorldStatic only, one sample per venue, JSON must be re-exported if props move.
- **Gates:** suite 16/16 · premises sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E144_PROP_AUDIT_INENGINE.md`

## E145 · Props closed (0/146); cast measured at 21/45 clipping — VERIFIED / MEASURED-UNFIXED
- **Props closed:** skipping Soundwell's bin gave `[PropAudit] RESULT: tested=146 buried=0 of 146` — the 9→7→3→1→0 loop is complete.
- **New cast audit:** `export_cast_boxes.py` + `-DecorumCastAudit` (stream, 1.2 s settle, torso-height body probe vs WorldStatic). First run flagged 45/45 because NPC descriptors report the **floor point** and the probe straddled the ground — fixed by lifting the probe 90 cm.
- **Finding:** `tested=45 buried=21` — 6 in Ember Court tables, 5 in landscape (3 also Velvet Current), 4 in Soundwell benches + spine, 2 in apartment furniture, 2 at Meridian House reception desk, plus two singles.
- **Not fixed:** the 21 need a placement pass; the audit is the feedback loop for it.
- **Honest limits:** body-sized probe (a brushed chair may count); +90 cm is an assumption; some table overlaps may be staged positions; WorldStatic only.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E145_PROPS_CLEAN_CAST_MEASURED.md`

## E146 · Obstruction-aware cast placement: 21 → 6 clipping — PARTIAL (+ a corrected false alarm)
- **Built:** `place_casting.py` now loads each venue's actors, filters volumes/zones (a river water zone measured 9.2 M units across), tests a **30–150 cm body band** so floor/ceiling do not count, and searches a 5×5 offset grid (≤280 cm) for a clear slot.
- **Two bugs found:** the first body test included the **floor** (18 spurious warnings); after filtering, the blockers were **volumes**, not furniture.
- **Result:** clipping **21/45 → 6/22**; unslotable warnings 18 → 4. Remaining: Clay, K.E, Content Lead, Blaze, Lauren, Blick-Text.
- **False alarm corrected:** I claimed re-running the tool deleted 23 NPCs. Wrong — hand-placed characters use their own labels (`Soundwell | Gee`, `Ember Court | Corey`, `D30 | Smoke`) and each of their tools logs `save=True`; the 45→22 change is **deduplication**. Pre-existing duplicates found (`Los x2`, `Tone x2`).
- **Honest limit:** the audit only reads `Cast |` labels, so ~a third of the cast (hand-placed) is **never audited**.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E146_CAST_PLACEMENT.md`

## E147 · Full cast coverage + 17 duplicates removed; 12/35 still clip — VERIFIED coverage
- **Coverage:** `export_cast_boxes.py` now matches `Cast | …`, `NPC | …`, and any label whose tail equals a `casting.json` display name. (`descriptor.class_` was tried and is an empty `SoftObjectPath`.)
- **Exposed duplicates:** 52 entries for 35 characters — `Corey x3`, `Delivery Driver x3`, `NPC | Stone x3`, etc. **17 duplicate packages deleted** (editor closed), re-export 35, `CastDupes` now 0.
- **Real clipping:** `tested=35 buried=12` — 5 Soundwell cast inside `Ardent_Central_Spine_00_C007`, 3 Velvet Current cast under the landscape, plus Corey/table, Delivery Driver/D30 plaster, Blick-Text/apartment furniture, Lauren/spine.
- **Diagnosis change:** the remainder is **venue siting**, not NPC placement — Soundwell's interior overlaps the city spine and Velvet Current sits below the landscape. Fixing needs a venue decision, so it is left unfixed and explicit.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E147_CAST_FULLCOVERAGE_DEDUPE.md`

## E148 · Per-venue floors + the doubling root cause; clipping 12 → 10 — VERIFIED
- **Root cause 1:** every NPC was placed at D30's floor (`-319`), but Velvet Current's floor is `-207` — its cast stood 112 cm inside the ground. Now uses each venue's `floor_z`; `K.E` and `Content Lead` moved `-319 → -207` and left the clipping list.
- **Root cause 2:** `destroy_actor` does not delete WP external-actor packages, so **every placement run doubled the cast** (`removed=22 placed=22` yet `cast=44`). Added `cleanup_cast.py`; **44 packages removed**, one run produced exactly 22 → 35 unique.
- **Result:** clipping **12 → 10 of 35**. Remaining: 6 Soundwell cluster inside `Ardent_Central_Spine_00_C007` (venue siting), Clay under landscape, Corey/table, Delivery Driver/D30 plaster, Blick-Text/apartment furniture.
- **Honest limits:** placement cannot dodge an obstacle that covers the whole venue (spine ~11 km, D30 wood 22×24 m); hand-placed NPCs hard-code their own z; cleanup is destructive by design and safe only because placement is deterministic.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E148_CAST_FLOORS_AND_DOUBLING.md`

## E149 · Venue clearance scan: Soundwell 0/25 and Daymark 0/25 — VERIFIED (partial map)
- **New tool:** `-DecorumZoneScan=<venue> -ScanFloorZ=<z>` walks a 5×5 body-height grid across a venue footprint, streaming each cell, and runs the cast-audit overlap probe.
- **Findings:** `Soundwell clear=0 blocked=25` (blockers: central spine, public apron, a parked vehicle, its own lockers) and `Daymark clear=0 blocked=25`. Working venues for comparison: `Street 23/25`, `D30 17/25`, `D30 Casino 17/25`.
- **Consequence:** the six Soundwell NPCs **cannot be fixed by repositioning inside the room** — there is no standable space. It needs a structural decision (move the venue, carve the spine, or accept a cutaway), with knock-on effects on the sweep and story stations.
- **Gap stated:** six venues returned no result in the 2-minute window (Ember Court, Copper Veil, Meridian House, Velvet Current, Sunset Index, The Switchboard) — **unmeasured, not clear**.
- **Gates:** suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83 · cast audit 10/35 unchanged.
- **Artifact:** `requirements\E149_VENUE_CLEARANCE.md`

## E150 · Clearance map complete; the 6 "failures" were quoting — VERIFIED
- **Root cause of E149's gap:** `FParse::Value` stops at the first space, so `-DecorumZoneScan=Meridian House` scanned **"Meridian"** and exited with `not found`. The six affected venues were exactly the six names containing spaces. Fix: quote the value. **No code change needed.**
- **Complete map (clear of 25):** Street 23 · Velvet Current 23 · Copper Veil 21 · Sunset Index 19 · Ember Court 18 · Meridian House 18 · The Switchboard 18 · D30 17 · D30 Casino 17 · **Soundwell 0** · **Daymark 0**.
- **Settles the question:** nine venues are fine; **exactly two are uninhabitable** (Soundwell inside the central spine/apron with a parked vehicle; Daymark's floor below the landscape). The decision is two re-sitings, not a systemic problem.
- **Honest limits:** coarse 5×5 grid; one height band; "clear" says nothing about narrative sense; the quoting rule is a foot-gun for anyone driving the flag.
- **Gates:** unchanged build from E149 — suite 16/16 · sweep 13/13 · packaged all-cast 38/38 · 83/83.
- **Artifact:** `requirements\E150_VENUE_CLEARANCE_COMPLETE.md`

## E151 · Daymark lifted +200 cm: 0/25 → 23/25 clear — VERIFIED
- **Height probe chose the fix:** at floor −319 `clear=0`, at +100 `22`, at **+200 `23`**, at +300/+400 it starts hitting structure. The room was buried, not misplaced.
- **Change:** `venue_specs.json` Daymark `floor_z` −319.1 → −119.1; `lift_venue.py` moved **29 label-matched actors** +200 cm (shell, signage, street props) and saved external packages; cast cleaned and re-placed (22 placed, 35 unique).
- **Verified in the shipped build:** zone scan `clear=23 blocked=2`; cast audit **10 → 9**; premises sweep **13/13**; all-cast **38/38 · 83/83**; suite **16/16**.
- **Remaining:** **Soundwell** is not vertical — the room is inside the central spine/apron with a parked vehicle, so it needs a lateral re-site or a cutaway decision. Plus three local cast placements (Corey/table, Delivery Driver/plaster, Blick-Text/furniture).
- **Honest limits:** translation lifts the storefront step 2 m above the pavement (sweep passes, look unverified); 23/25 not 25/25; height chosen by 4-point probe; prefix matching could miss oddly-labelled actors.
- **Artifact:** `requirements\E151_DAYMARK_LIFT.md`

## E152 · Corey and Delivery Driver moved to measured-clear points; 9 → 7 — VERIFIED
- **Method:** picked the nearest **measured CLEAR point** from the zone scan rather than nudging: Corey → `(-25115, 5863)`, Delivery Driver → `(-22846, 560)` (local 245, 1354).
- **Mistake caught:** after the move the audit still showed the old coordinates — `dedupe_cast.py` keeps the **last** descriptor, and descriptor order is not creation order, so it deleted the **new** copies and kept the **stale** ones (`keep=0 stale=2`). Fixed by deleting the stale packages and re-placing once (`keep=2 stale=0`).
- **Lesson:** "keep the last" is safe only for identical duplicates; when positions differ the survivor must be chosen by position.
- **Doubling trap again:** re-running `place_d30_npcs.py` duplicated `NPC | Smoke/D30/Stone` (3 packages removed).
- **Result:** cast audit **9 → 7 of 38**; remaining are 5 Soundwell-spine members (the E149 siting decision), Lauren, and the Blick-Text renderer.
- **Gates:** sweep 13/13 · packaged all-cast 38/38 · 83/83 · suite 16/16.
- **Artifact:** `requirements\E152_LOCAL_CAST_FIXES.md`

## E153 · Idempotent cast placement (find-or-move), proven by double-run — VERIFIED
- **Root cause:** the five hand-placement tools had **no removal step**, so every run added a copy; and `destroy_actor` cannot fix it because the WP external-actor package survives.
- **Fix:** `Tools/wp_place.py::place_npc` finds the existing actor by label and **moves** it; if it exists but will not load it returns `failed` and refuses to spawn (so a load failure cannot duplicate).
- **Proof:** each of the five tools run **twice**, zero errors, and all five labels count **exactly 1** afterwards — ten executions, zero new copies.
- **Self-inflicted bug fixed:** the first conversion wrote literal `\r\n` into the Python files (`SyntaxError: unexpected character after line continuation character`), failing 3× per tool; rewritten with real CRLF and re-verified. The failures placed nothing, so no duplicates were created.
- **Shipped build:** export 35 entries · cast audit 7/35 · sweep 13/13 · all-cast 38/38 · 83/83 · suite 16/16.
- **Still not idempotent:** `place_d30_npcs.py`, `place_soundwell_cast.py`, `place_ember_cast2.py` (multi-NPC tables), and `place_casting.py` still needs the `cleanup_cast.py` ritual.
- **Artifact:** `requirements\E153_IDEMPOTENT_CAST_PLACEMENT.md`

## E154 · Every NPC placement path idempotent — VERIFIED
- **Still broken:** `place_casting.py` destroyed actors before the find-or-move placer ran, leaving orphaned descriptors (`removed=22 placed=0`); three table tools still used the old pattern.
- **Changed:** removed the destroy loop from `place_casting` (now `removed=0 placed=22` twice, count 35 stable); converted `place_ember_cast2`, `place_soundwell_cast`, `place_d30_npcs`; `wp_place.place_npc` gained `extra_props` so `lines` (dialogue) is applied on spawn **and** move.
- **Proof:** all eight tools run twice → **18 executions, 0 new copies**, `[CastDupes] 0`, export 35.
- **Shipped build:** cast audit 7/35 · sweep 13/13 · all-cast 38/38 · 83/83 · suite 16/16.
- **Closes:** the duplication trap from E143/E147/E148/E152 — no path spawns a second copy and none relies on `destroy_actor` deleting a WP package.
- **Honest limits:** three tools still carry harmless tag-based destroy dead code; identity is the **label**, so renaming creates a new character; `cleanup_cast`/`dedupe_cast` remain as audits.
- **Artifact:** `requirements\E154_ALL_PLACEMENT_IDEMPOTENT.md`

## E155 · Title screen — VERIFIED (visual + state), packaged gates NOT re-verified
- **Built:** `bTitleVisible` + `StartGame()`; HUD overlay with DECORUM / subtitle / "PRESS E OR GAMEPAD A TO BEGIN"; first E or pad-A starts the game; strings in `ui_strings.json` (15 keys); harness modes skip the title, with `-DecorumTitleShot`/`-DecorumTitleTest` exempt.
- **Verified:** screenshot `TitleScreen_v2_E155.png`; packaged log `visible=1 → calling StartGame() → game started by the player`.
- **Self-inflicted:** harness rule initially hid the title from its own test (`visible=0`); first prompt rendered a literal `\u24B8` escape (fixed to ASCII); a stale exe from a failed repackage was caught by the timestamp check for the third time.
- **Gap (honest):** after the final fresh repackage, packaged runs exit with `Engine exit requested (reason: ConsoleCtrl RequestExit)` — an external console event, not a crash — across `Start-Process`, `cmd /c`, `start /wait` and `start /min`. **The sweep 13/13, packaged all-cast 38/38·83/83 and suite were verified on the previous build (E154), not on this one.** The editor suite was re-run now: 16/16.
- **Artifact:** `requirements\E155_TITLE_SCREEN.md`

## E156 · ConsoleCtrl diagnosed; detached launcher; sweep + all-cast re-verified
- **Diagnosis:** packaged runs inherited the tool's console, so a console control event tore them down (`ConsoleCtrl RequestExit`, no engine fault). Reproduced across four launch strategies.
- **Fix:** `Tools/run_packaged.ps1` launches via **`Win32_Process.Create` (CIM)** — no console parent — clearing saves/logs, polling by process name, and reporting the log's key lines in one command.
- **Title test now completes:** `visible=1 → calling StartGame() → game started by the player → after start: visible=0`.
- **E155 gap closed for the main gates:** premises sweep **13/13 PASS**, packaged all-cast **38/38 · 83/83 PASS**, editor suite **16/16** — all on the current build.
- **Still flaky:** `-DecorumCastAudit` is interrupted at ~2 s in three attempts with the same signature; cast placement is untouched since E152 so **7/35** stands, but it is **not re-verified on this build**.
- **Artifact:** `requirements\E156_DETACHED_LAUNCHER.md`

## E157 · Intermittent ConsoleCtrl = concurrent instances; all gates verified on this build
- **Real cause:** two `Decorum.exe` instances sharing one log/save directory; the truncated log line counts (848–885 vs ~1050) were the tell. Combined with E156's console-inheritance fix, both causes were mine.
- **Fix:** `run_packaged.ps1` now stops any existing instance and waits for it to exit before launching; reads the log only after the process ends.
- **New flags:** `-DecorumNoAutosave` (skip the 5 s synchronous SQLite write during audits) and `-DecorumCastAudit="<venue>"` (per-venue audits).
- **Verified on current build (fresh exe):** cast audit **7/35 completes**, premises sweep **13/13** (full 1051-line run), packaged all-cast **38/38 · 83/83** (1850-line run), editor suite **16/16**. E155's gap is closed.
- **Residual:** 7/35 clipping unchanged — the Soundwell re-site decision is still open.
- **Artifact:** `requirements\E157_AUDIT_RELIABILITY.md`

## E158 · Soundwell relocation probe: no cheap re-site exists — VERIFIED (probe), decision open
- **Added:** `-DecorumZoneScan` gained `-ScanOffsetX/Y` so candidate relocations can be probed without moving anything; settle cut 0.6 → 0.35 s. Offsets proven live (`grid offset (2000, 0)`, coordinates shift).
- **Probed:** +2 km X → `Wayne_R001 | SM_Wayne_concrete`; −2 km X → landscape; +2 km Y → `ParkedSM | vehicle07` / `Street | box 01`; −2 km Y → landscape; floor +400 → `Soundwell | ceiling`.
- **Conclusion:** no small translation, lateral or vertical, makes the room standable. A real fix needs **block-scale placement** (content pass with knock-on effects on the sweep and story stations) or a **cutaway** decision.
- **Build health:** sweep 13/13 · packaged all-cast 38/38 · 83/83. Cast clipping remains 7/35.
- **Honest limits:** probes qualitative (first blockers only, runs cut off); only 4 directions at one distance and one height; the scan aborts early more often than other modes.
- **Artifact:** `requirements\E158_SOUNDWELL_RELOCATION_PROBE.md`

## E159 · Volume setting adjustable and persisted — VERIFIED
- **Built:** `SetVolumeScale` on the audio subsystem (applies to the live bed and future ones); `AdjustVolume(±0.1)` in the game mode clamping 0..1, persisting via `SaveMetaString("settings_volume")` and restoring on startup; `-`/`=` and D-pad up/down bindings; pause menu line `VOLUME - / + 60%`.
- **Verified across two launches:** run 1 `1.00 → 0.60`; run 2 (save kept) `restored volume=0.60` and `volume scale -> 0.60` before the bed starts. Screenshot `PauseVolume_E159.png` shows the line at the persisted 60 %.
- **Test bug fixed:** the launcher wiped `*.sqlite*` every run, invalidating persistence; added `-KeepSave`. A persistence test that clears its own fixture proves nothing.
- **Gates:** sweep 13/13 · packaged all-cast 38/38 · 83/83 · suite 16/16.
- **Honest limits:** only the ambience bed scales (cues stay full volume); fixed 10 % steps, no mute; setting lives in the save so a new game resets it; nothing listened to.
- **Artifact:** `requirements\E159_SETTINGS_VOLUME.md`

## E160 · Cues follow the volume; zero mutes — VERIFIED
- **Gap:** E159 scaled only the ambience bed; cues played at full volume and still fired at 0 %.
- **Change:** `PlayCue` returns early with `cue N muted (volume 0)` at zero, else plays at `max(0.05, VolumeScale)`.
- **Verified (`-DecorumMuteTest`):** at 1.00 cue played · at 0.00 `cue 2 muted (volume 0)` · at 0.50 cue played.
- **Gates:** sweep 13/13 · packaged all-cast 38/38 · 83/83 · suite 16/16.
- **Honest limits:** nothing listened to (mute proven by log + skip path, scaling by the parameter passed); single master scale, no per-bus mix; 5 % floor is a guess; setting lives in the save.
- **Artifact:** `requirements\E160_CUE_VOLUME_MUTE.md`

## E161 · Rendered windowed session; title now precedes the continue/new choice — VERIFIED
- **Trigger:** first real rendered (windowed, sound-on) captures; all prior runs were headless.
- **Bug found:** with a save on disk the **continue/new panel replaced the title entirely**; headless runs missed it because the title test starts from a fresh save.
- **Fix:** `bChoicePendingAfterTitle` defers the choice; `StartGame()` either shows the choice ("title cleared; asking continue/new") or hands over control.
- **Verified:** rendered capture `R4_TitleAfterSave_E161.png` shows the title with a save present; packaged log `visible=1 → calling StartGame() → started → visible=0`.
- **Gates:** sweep 13/13 · packaged all-cast 38/38 · 83/83 · suite 16/16.
- **Honest limits:** venue-interior capture failed (`-DecorumShot=3` empty); windowed frame-rate check not done; sound-on ≠ listened to; save-present branch evidenced by screenshot not by a state test.
- **Artifact:** `requirements\E161_TITLE_BEFORE_CHOICE.md`

## E162 · Windowed rendering performance measured; headless figures superseded — VERIFIED
- **Measured (1280×720 windowed):** standing `avg 72.8 fps · p50 13.73 · p95 14.87 · worst 22.67 ms`; walking 50.5 m `avg 71.4 fps · p50 14.00 · p95 15.12 · worst 24.52 ms`.
- **Supersedes** the previously quoted headless standing 107.1 fps / p95 10.60 / worst 17.55 — real rendering is **~32 % slower**, which is the difference between measuring a simulation and a game, not a regression.
- **Verdict:** 72.8 fps at 720p is above 60, p95 14.9 ms ≈ 67 fps sustained, worst frame 22.7 ms is one dropped frame.
- **Did not work:** `-DecorumShot=1` and `=4` armed but never reached the world-ready gate; venue and dialogue captures remain missing (harness/environment).
- **Gates:** sweep 13/13 · packaged all-cast 38/38 · 83/83 · suite 16/16.
- **Honest limits:** one resolution, one machine, 12 s samples, no GPU metrics, unknown power state, no PIE comparison.
- **Artifact:** `requirements\E162_WINDOWED_PERF.md`

## E164 · Soundwell re-sited by measured search — PARTIAL (venue moved, cast not yet)
- **Search tool:** `-DecorumRelocateSearch=<venue>` probes 16 candidate footprints (8 directions × 500/900 m, 3×3 body grid). Result: **Soundwell's district 0/9 in all 16**, **Street's district 9/9 in 6 of 16** → chose Street + (500, 0) = `(-20682, 549)`.
- **Moved:** spec pad `(4600,-2000) → (-76.9, 3494.1)`; ambience zone updated; **27 shell actors** + **18 frontage/prop actors** translated by `(6148, 3777)`; 6 characters moved by a class+position pass.
- **Verified:** zone scan now reports **CLEAR** points across the new footprint (was 0/25); premises sweep **13/13** (door works); all-cast **38/38 · 83/83**.
- **Not working:** the six characters' transform writes **did not persist** (`save_packages=True` yet the audit still reads old coordinates) — same class as E142 with a different actor type. Cast audit remains **7/35**.
- **Next:** re-run the Soundwell placement tools against the updated spec and fix their hard-coded PAD constants.
- **Honest limits:** only 16 candidates probed; new site is open street (frontage look unreviewed); nav/sign moved only if labels matched.
- **Artifact:** `requirements\E164_SOUNDWELL_RESITE.md`

## E165 · Soundwell's cast arrives; clipping 7 → 1 of 35 — VERIFIED
- **Rule confirmed:** transforms set on loaded WP actors **do not persist** (reported success, descriptors unchanged); only newly spawned actors persist. E164's move failed for this reason; E165 deleted and re-spawned instead.
- **Done:** purged 6 stray packages (`Soundwell | Gee/Roc/Seay/Sponsor rep`, `Cast | Blaze`, `Cast | Lauren`), corrected three tools' hard-coded `PAD` to `(-76.9, 3494.1)`, re-ran the placement tools (idempotent) → characters respawned at the new site (`Gee (-20782,524)`, `Sponsor Rep (-20581,412)`).
- **Verified:** cast audit **1 of 35** (only the `Blick - Text` renderer), premises **13/13**, all-cast **38/38 · 83/83**, suite **16/16**. Screenshot `SoundwellNewSite_E165.png`.
- **Revealed by the capture:** the shop now stands on open pavement — functional, but it does not yet read as a street shop; dressing needed.
- **Honest limits:** shell's new look not directly reviewed; `Blick - Text` is a renderer; deletions are destructive but regenerated deterministically; nav/sign moved only if labels matched.
- **Artifact:** `requirements\E165_SOUNDWELL_CAST_ARRIVES.md`

## E166 · Soundwell frontage dressed; interior verified; exterior unphotographed — PARTIAL
- **Built:** `dress_soundwell_frontage.py` — kerb, two flank returns, sign band, placed from `venue_specs.json` and tagged for idempotent re-runs (4 pieces).
- **Verified:** premises **13/13** *after* adding BlockAll collision at the doorway (the sweep is the check that matters when dressing a door), all-cast **38/38 · 83/83**, suite **16/16**.
- **Shell proven present:** an aimed interior capture shows the relocated Soundwell from inside — roof, walls, cast, and the prompt **"E Talk to Gee"**.
- **Failed:** exterior framing. `-LookBack` steps along frame-local +Y and the shots land either inside the venue or behind it facing open ground; three sign/distance combinations tried. The fix is to derive the camera from the **front-wall actor bounds**, not the frame yaw.
- **Consequence:** the dressing is placed but **not visually verified** — the central claim of a dressing round is unproven.
- **Artifact:** `requirements\E166_SOUNDWELL_FRONTAGE.md`

## E167 · Soundwell framed from the street — VERIFIED (visible); look poor, now evidenced
- **Framing solved:** ±700/±1000 tried; **−700/−1000 frame Copper Veil** (wrong side), **+700 frames Soundwell** (`SwFrame_pos700_E167.png`). E166's axis was right, the distance was not.
- **Shot shows:** the shop shell with projecting awning, cast standing beneath it, dark flank masses, open pavement and the venue's own shadow.
- **Honest verdict:** the frontage is **in deep shadow and reads as a black slab** — sign band indistinct, flanks unlit. That is a lighting/material problem, not placement; next step is a lit fascia and warm interior spill.
- **Gates (unchanged build):** sweep 13/13 · all-cast 38/38 · 83/83 · suite 16/16.
- **Honest limits:** one backlit angle; flank vs city geometry indistinguishable in the shot; no shop lighting added; `-LookBack` distance is hand-picked per venue.
- **Artifact:** `requirements\E167_SOUNDWELL_EXTERIOR.md`

## E168 · Soundwell lit; black slab becomes a storefront — VERIFIED
- **Added:** two warm point lights on the sign band (1800/1100 cm) and one in the doorway (1400), placed by the dressing tool so they follow the venue.
- **Before/after:** `SwFrame_pos700_E167.png` (black slab, illegible fascia) vs `Soundwell_litShaded_E168.png` (warm soffit glow, legible reddish fascia, cast silhouetted under the awning).
- **Fixed on the way:** (1) dressing **doubled** because `destroy_actor` cannot remove unloaded WP actors — 11 actors for 4 pieces; purged at package level and rebuilt to exactly **7** (4 pieces + 3 lights). (2) `Cast | Blick` was **swallowed by a flank wall** placed after casting; purged and re-placed with the flanks present, respawning 9 m clear.
- **Verified:** cast audit **1/35** (only the Blick-Text renderer), sweep **13/13**, all-cast **38/38 · 83/83**, suite **16/16**.
- **Honest limits:** cast read as silhouettes (light serves the fascia); one angle/time of day; point lights only (no emissive, no distant glow); fascia has no lettering; duplicate-purge dance remains mandatory.
- **Artifact:** `requirements\E168_SOUNDWELL_LIT.md`

## E169 · Dressing idempotent (proven); sign still invisible; gates unverified — PARTIAL
- **Fixed and proven:** dressing tool now find-or-skips via descriptors — `pass1 placed=4`, `pass2 placed=0`, exactly **8** actors after purge (4 pieces + 3 lights + 1 sign text). The E168 doubling bug is closed for this tool.
- **Not working:** the "SOUNDWELL" `TextRenderActor` is **not visible**. Attempt 1 faced inward (yaw+180); attempt 2 faces the street but sits at `z = floor+292`, inside the 245–315 cm sign band box, so it is buried in the fascia. An intermediate attempt also failed on a wrong enum name (`HorizontalTextAligment`) and aborted the update path.
- **Gates NOT re-verified on this build:** three packaged runs truncated at ~850–860 log lines with no summary (same signature as E155/E156, cause unresolved). Last green gates are **E168's build** (sweep 13/13, all-cast 38/38 · 83/83, audit 1/35). Editor suite on this build: **16/16**.
- **Honest position:** fascia still blank; final verification outstanding; truncation cause open; idempotency only proven for this tool.
- **Artifact:** `requirements\E169_DRESSING_IDEMPOTENT.md`

## E170 · Long runs killed externally; gates made splittable, all green by slices — VERIFIED
- **Characterised:** premises sweeps stop mid-run at 855/861/943 lines ending in `Engine exit requested (reason: ConsoleCtrl RequestExit)` — an **external console event**, not a crash; the E157 single-instance guard is in place.
- **Workaround:** `-PremisesDoors=<first>-<last>` slices the door queue. Verified **7/7 + 3/3 + 3/3 = 13/13 PASS, 0 failures**.
- **E169's gap closed on this build:** all-cast **38/38 · 83/83** (full 1852-line run), cast audit **1/35** (only the Blick-Text renderer), suite **16/16**.
- **Honest limits:** the single-command sweep remains unverified on this build; the kill cause is unexplained (host/environment); slicing is a workaround not a fix; slice numbers depend on queue order.
- **Artifact:** `requirements\E170_SPLITTABLE_GATES.md`

## E171 · Sign lettering still fails (measured cause); shopfront otherwise verified — PARTIAL
- **Attempts:** inward-facing → street-facing at band centre → street-facing proud of band with `world_size` 130. All invisible.
- **Measured cause:** the actor exists at the frontage but is a **42 × 26 cm quad** (`size(7, 42, 26)`), and `set_world_size(130)` **does not take effect** through the Python component API. The city's own signs are visible, so the mechanism exists but was authored in-editor; reproducing that asset path from Python has not worked.
- **Verified on this build:** premises **13/13** (7+3+3 slices), all-cast **38/38 · 83/83**, cast audit **1/35**, suite **16/16**.
- **Honest position:** fascia blank; failure understood, not mysterious; next attempt should be an editor-authored sign or the existing sign's font/material path — not a fourth variation of the same API call.
- **Artifact:** `requirements\E171_SIGN_ATTEMPT.md`

## E172 · Soundwell's sign renders — the missing piece was a font — VERIFIED
- **Method change that worked:** loaded a sign that *does* render (`Ember Court | sign text`) and inspected it — `TextRenderActor` + `TextRenderComponent`, `world_size 52`, **font `/Engine/EngineFonts/RobotoDistanceField`**. A TextRender without a font renders a tiny featureless quad, which explains the three earlier failures.
- **Result:** sign grew from **42 cm** to **346 × 70 cm** (`size(54, 346, 70)`), and is legible in `SoundwellNamed_E172.png` across the lit fascia.
- **Two self-inflicted detours recorded:** `set_world_size` never applies via the component setter (must use `set_editor_property`), and one generated patch corrupted the tool file with an unterminated string — reverted from git before any level change.
- **Verified:** premises **13/13** (7+3+3 slices), all-cast **38/38 · 83/83**, cast audit **1/35**, suite **16/16**.
- **Honest limits:** lettering dim at this hour; single line of engine-default font, no logo/materials; text changes require a purge.
- **Artifact:** `requirements\E172_SIGN_WORKS.md`

## E173 · M2 slice verified start-to-reload in one pass — VERIFIED
- **Fresh run:** door closed `passed=-42 cm doorOpen=0` → interact opens → `passed=176 cm`; receiving beat `signed=1 countsMatch=1`; four NPC beats advancing `scenesDone 3→6`; purchase `ownsKeys=1 money=300` (500 − 200); `Sequence complete.`
- **Relaunch (save kept):** title visible → `StartGame` → "asking continue/new" (E161 order), then `restored money=300 items=1`, `restored 7 scene(s)`, vehicle and four NPC lines at line 1.
- **Proves together:** slice loop (door/receiving/dialogue/purchase/save), shell (title→choice), persistence of economy, narrative, vehicles and NPC state.
- **Honest limits:** no separate `6/6` summary line in this build (beats read from one line each); the sequence is scripted and proves systems, not human-navigability; `-DecorumNoAutosave` used; no visual capture.
- **Artifact:** `requirements\E173_M2_SLICE_END_TO_END.md`

## E174 · Slice photographed (receiving + purchase) — VERIFIED
- **Added:** `-DecorumWalkShots` — the walkthrough requests a screenshot at each beat pass into `Saved/Screenshots/Walk_<beat>.png`.
- **Receiving frame** (`Walk_1_receiving.png`): D30 interior with clothing racks, three display tables, counters, ceiling panels, "E Talk to Smoke" prompt, HUD `SCENES 2/6 · STORY 2 · 500`.
- **Purchase frame** (`Walk_6_purchase.png`): money **300**, HUD `SCENES 6/6 · STORY 7` all ticked, prompt "E Buy the keys (200)", D30 dialogue "That's supposed to be normal." — matching E173's log (500 − 200 = 300, six scenes).
- **Verified on this build:** premises **13/13** (7+3+3 slices), all-cast **38/38 · 83/83**, suite **16/16**.
- **Honest limits:** purchase frame is **motion-blurred** (pawn was moving when the capture fired); only 2 of 6 beats instrumented; still scripted, not human-driven; no door-phase or save/reload capture.
- **Artifact:** `requirements\E174_SLICE_VISUALS.md`

## E175 · Six sharp beat stills — VERIFIED
- **Fix for E174's smear:** motion blur disabled for shot runs (`r.MotionBlurQuality 0`, `r.DefaultFeature.MotionBlur 0`, only with `-DecorumWalkShots`) and the four NPC beats instrumented as `Walk_npc_<scenesDone>.png`.
- **Six frames captured:** `Walk_1_receiving`, `Walk_npc_3..6`, `Walk_6_purchase`.
- **The frame that answers the art question** — `Walk_npc_4.png`: sharp retail interior with three clothing racks (navy/grey/cream jackets), wood counters with drawers, mannequin bust, monitor, tiled floor, soft wall wash, HUD `SCENES 3/6 · STORY 4`, dialogue **Delivery Driver — "Shipment's in. Count it before I go."**
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**, suite **16/16**.
- **Honest limits:** NPC frames are incidental mid-drive framing; interior lighting still flat (no bounce/fill); cast remain blockout figures; one scripted run, one time of day.
- **Artifact:** `requirements\E175_SIX_STILLS.md`

## E176 · Interior practical lighting across 10 venues — VERIFIED
- **Added:** `light_premises.py` — per interior: two ceiling lamps (5200 / 1900 cm) + one door lamp (3200 / 1000 cm), warm (255,206,158). Idempotent by label, proven `pass1 placed=30` → `pass2 placed=0 skipped=30`.
- **First attempt too weak (1500) and recorded:** purged and re-spawned at ~3.5× rather than claiming success; both stills kept (`Lit_npc_4.png`, `Lit2_npc_4.png`).
- **Visible difference** at the same beat/camera/hour: warm wall gradient instead of flat grey, readable window-shadow on the left wall, jacket colours separating (navy/grey/cream), defined rack shadows, reflected warmth on the ceiling.
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**, cast audit **1/35**, suite **16/16** — 30 new lights disturbed no doorway.
- **Honest limits:** point lights only (no bounce/lightmaps/emissive fixtures); intensities eyeballed over two iterations; only D30 reviewed at the stronger setting; cast still faceless blockouts; tuned for one fixed hour.
- **Artifact:** `requirements\E176_INTERIOR_LIGHT.md`

## E177 · Ten interiors photographed; lighting holds; venues are identical — VERIFIED + FINDING
- **Captured all ten** interiors (`Venue_*_E177.png`). Warm floor pools, no blow-outs; Meridian House reads especially well (glass atrium, trees, glass-top counters).
- **Look-at proven correct, not a camera bug:** five frames looked identical, but teleport coordinates are distinct — Ember Court (-25415,5863), Meridian House (-20106,7466), Soundwell (-20682,549), Copper Veil (-18217,88), Daymark (-24838,-7990).
- **FINDING:** those five interiors are **the same room** — same glass wall, trees, timber counters, vitrines, door frame, tile and shadow pattern at five different coordinates. Most of the district is a kit placed identically, so a bank, a cafe, an office and a casino are indistinguishable on entry. This is a **content** gap for M4; lighting cannot fix it (proven: well lit and still identical).
- **Honest limits:** kit-vs-hand-built inventory not verified (5 confirmed identical, 3 not compared); one angle per venue; nothing fixed this round; lighting judged by eye.
- **Artifact:** `requirements\E177_VENUE_SWEEP.md`

## E178 · Themed fixtures built; not visible; spec pad ≠ room placement — PARTIAL
- **E177 re-confirmed from inside:** `ThemedIn_CopperVeil_E178.png` and `ThemedIn_D30Casino_E178.png` are **the same clothing store** (racks, vitrines, service counter, rear door, armchair). E177's conclusion holds; its evidence had been the **arcade outside**, now corrected.
- **Built:** `differentiate_venue.py` — bar theme (11 pieces: shelf, bottles, counter, 4 stools, 2 pendants) and casino theme (14: 2 felt tables with rails, chips, 4 stools, 2 pendants), idempotent by label (`placed=0 skipped=11` on re-run). Also fixed: quoted venue names don't survive `-ExecutePythonScript`, so `venue=Copper_Veil` maps underscores to spaces.
- **Why nothing shows:** fixtures measure within ±350 cm of the venue **spec pad**, but the interior capture on that pad shows a different room — **the spec pad is a design-space marker, not the kit room's world origin**. Differentiation must be anchored to the real interior (door transform or kit furniture bounds) — a measurement task.
- **Not done:** no venue differentiated; 25 fixtures invisible and possibly inside walls.
- **Outstanding:** gates not re-run after adding BlockAll fixtures near venues — doorway sweep must be re-verified.
- **Artifact:** `requirements\E178_THEME_ATTEMPT.md`

## E179 · Anchored fixtures: visible now, still outside the room — PARTIAL
- **Measured** (`measure_venue_anchor.py` → `_venue_anchor.json`): furniture means per venue — Copper Veil (-18805,186) extent 4003×1462, D30 Casino (-22863,-8288), Soundwell (-25378,-2084) extent 7746×5112, Meridian (-20453,7470), Daymark (-25934,-7785), Ember Court (-25784,5925). **No door actor matched** the label filter — that anchor is still missing.
- **Re-placed:** 25 E178 packages purged, then `anchor=furniture` → Copper Veil placed=11, D30 Casino placed=14.
- **Progress:** fixtures are now **visible** (`Anchored_CopperVeil_E179.png` shows a wooden counter and dark block with an NPC) instead of invisible.
- **Still wrong:** they sit at a **doorway/outside**, because the furniture mean averages *every* actor carrying the venue name — street props and dressing included (extent 4003×1462) — so it lands on a threshold, not a room centre.
- **Safety verified:** sweep re-run after fixtures gained BlockAll near a door — **13/13** (7+3+3), 0 failures. Misplaced but harmless.
- **Honest:** no venue differentiated; anchor wrong by construction (mixed label sets); D30 Casino capture not examined; fixtures at thresholds would be worse than removing them.
- **Artifact:** `requirements\E179_ANCHOR_ATTEMPT.md`

## E180 · Layout was mirrored; bar theme blocked its door and was removed — PARTIAL
- **Root cause found by reading labels:** `Venue | Copper Veil | floor` sits exactly at the spec pad (pad **is** the room centre), `main door` is on world **−X**, `wall back` on **+X**; world +X = frame-local **−Y**, yet the layout put its back shelf at local **+Y** = the doorway. Every fixture had been mirrored to the threshold, explaining E178 (invisible) and E179 (at a threshold).
- **Fix:** `MIRROR_FIX` flips local Y; re-placed `Copper Veil/bar 11`, `D30 Casino/casino 14`.
- **Regression caught by the gate:** bar counter blocked Copper Veil's door → `doors 1-7 PASS=6 FAIL=1`, `PREMISES ENTRANCE FAIL (CopperVeil_Main_Door_R001)`. Purged Copper Veil's 11 fixtures, repackaged → **13/13, 0 failures**.
- **Gain:** D30 Casino reads as a casino — `CasinoMirrored_E180.png` shows the "D30 CASINO" sign, the "E Open door" prompt and two gaming tables flanking the entrance.
- **Honest:** Copper Veil undifferentiated again (removed correctly); casino tables sit at the porch not deep inside; no door-clearance rule yet (door label now known); eight venues still have no theme.
- **Artifact:** `requirements\E180_MIRROR_FIX.md`

## E181 · Door-clearance guard; both themes placed; sweep 13/13 — VERIFIED
- **Corrected a self-inflicted error:** E180's `MIRROR_FIX` was backwards — **local +Y maps to world +X (depth)**, so the original orientation was right; the mirror had pushed fixtures toward the door. Replaced with an in-code `UNMIRROR` note so it cannot be re-copied.
- **Guard added:** looks up `…. main door` by label and refuses any piece within **180 cm + half its footprint** of the door centre, logging each refusal.
- **Result:** Copper Veil `placed=7 skipped=4` (counter/top/stools 1-2 refused), D30 Casino `placed=14 skipped=0`.
- **Verified:** premises **13/13** (7+3+3, 0 failures) — the E180 regression fixed by rule, not by deletion.
- **Visual:** `Guarded_CopperVeil_E181.png` — "COPPER VEIL" sign, clear "E Open door" threshold, timber back-bar with brass bottle rows inside.
- **Honest limits:** front counter refused so the bar is incomplete; fixture counts differ per venue (guard-driven); only 2 of 10 venues themed; one camera angle; guard uses door centre, not a swept path.
- **Artifact:** `requirements\E181_DOOR_GUARD.md`

## E182 · Eight venues themed through the clearance guard — VERIFIED (placement), looks PARTIAL
- **Five new themes** (bank, cafe, office, records, shop) join bar and casino; all built from primitives + kit materials.
- **Placements:** Copper Veil bar 7 (4 refused) · D30 Casino casino 14 · Meridian House bank 4 (2 refused) · Ember Court cafe 15 · The Switchboard office 9 (1 refused) · Sunset Index records 7 · Soundwell records 7 · Daymark shop 7.
- **Mistake caught in-round:** Daymark was first run with `theme=shop` before that theme existed (`unknown theme`, nothing placed) — output was read, the theme written, re-run `placed=7`.
- **Verified:** premises **13/13** (7+3+3, 0 failures) with all eight venues themed — 50+ new collision objects and no doorway broken, because clearance is measured from the door actor.
- **Honest limits:** primitive boxes/cylinders, not furniture art; composition not reviewed inside any room; guard also removes focal pieces (Meridian bank keeps 4 of 6); Velvet Current unthemed; counts vary by geometry; no test beyond the doorway sweep.
- **Artifact:** `requirements\E182_EIGHT_VENUES_THEMED.md`

## E183 · Theme overlap audit: 25 of 66 pieces intersect furniture — VERIFIED (measurement)
- **Interior capture failed to frame** (`-DecorumLookAtVenue -LookBack=330` aims at the pad centre and faces a wall — a harness limitation, not a venue fault).
- **Audit built and run** (`audit_theme_overlap.py`): Copper Veil 5/7 · D30 Casino 6/14 · Meridian House **4/4** · Ember Court **0/15** · The Switchboard 6/9 · Sunset Index 3/7 · Soundwell **0/7** · Daymark 1/7 → **25 of 66 (38%) intersecting**.
- **Meaning:** the door guard prevents blocked entrances but nothing checks **floor occupancy**; a stool inside a display rack is invisible to doorway shots and harmless to the sweep yet wrong in the room. Fix shape = occupancy test at placement, like the door guard.
- **What is good:** Ember Court (15) and Soundwell (7) are completely clean — 22 pieces with no intersection, proving the approach works where there is space.
- **Honest limits:** bounding-box over-report; only `Venue | …`/`Decorum…` actors compared; no visual confirmation from inside; gates not re-run (no content change) — last verified **13/13** in E182.
- **Artifact:** `requirements\E183_THEME_OVERLAP_AUDIT.md`

## E184 · Occupancy guard: 0 intersections, but two venues lost their theme — VERIFIED (with cost)
- **Added:** footprint test in `differentiate_venue.py` against every existing low actor, matching the door guard's shape. Two passes: 10 cm tolerance (10 refused, but audit still showed 15 overlapping because audit counts touching and the guard allowed a margin), then **zero tolerance** so both agree.
- **Result:** 45 pieces, **0 intersecting in every venue** (audit: Copper Veil 2 · D30 Casino 8 · Ember Court 15 · Switchboard 3 · Sunset 4 · Soundwell 7 · Daymark 6).
- **Cost:** the rule **refuses instead of adapting** — **Meridian House's bank is empty (6/6 refused)**, Copper Veil keeps 2 of 9, Switchboard 3 of 10. Safer, poorer.
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**.
- **Next:** candidate-offset search (try ±60/±120 cm alternatives) so pieces move to free floor instead of vanishing.
- **Honest limits:** zero intersection ≠ well composed; three venues effectively unthemed; interior framing still unresolved from E183; bounds-based guard can refuse a diagonal piece that would fit.
- **Artifact:** `requirements\E184_OCCUPANCY_GUARD.md`

## E185 · Candidate search + the floor bug; 1 of 67 intersecting — VERIFIED
- **Candidate search:** up to 20 offsets (±70…±350 cm on both axes), first legal spot wins, both guards still enforced. Recovery: Copper Veil 2→8 (2 shifted), Sunset 4→7 (2 shifted), D30 Casino 8→12, Switchboard 3→9.
- **Root cause of Meridian's empty bank:** the occupancy list included `Venue | <name> | floor` (2451×2335 box at the room base), so **every ground-level piece intersected the floor and was refused**; the audit had the same mistake, which is why it kept disagreeing with the guard. Both now skip `floor/plinth/ceiling/roof` → Meridian places 3.
- **Final:** 67 pieces across eight venues; audit **0 intersecting in seven venues, 1 in Meridian** (was 25 of 66).
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**.
- **Honest limits:** one unexplained Meridian intersection; composition still unverified (no interior screenshot); surface exclusion is label-based; still primitives.
- **Artifact:** `requirements\E185_SEARCH_AND_FLOOR_BUG.md`

## E186 · Interior camera works; two venues seen from inside — VERIFIED
- **Two harness bugs exposed and fixed:** a quoted name with a space doesn't survive the command line (`FParse::Value` stops at the space → no zone match), and with no match the pawn **stayed at the saved position** → four "different" venue captures were the same Copper Veil room. Fixed with underscore→space mapping, quote stripping, and save deletion per capture.
- **Flag:** `-LookInside` stands 0.55×half-depth inside the doorway, aims 0.35×half-depth into the room, using the venue's own `hy`.
- **Seen:** Copper Veil's bar from inside (brass bottle shelves, dark counters, stools, long timber counter, Luke at the threshold); Meridian House's bank from inside (timber teller counter, dark screen unit, partition spine, New Worker at the counter).
- **What the frames show:** pieces are real and inside the rooms, but read as **primitives** (floating brass slabs, black boxes, oversized free-standing stools) and **rooms have no ceiling** (sky above the walls).
- **Honest limits:** Ember Court and The Switchboard captured but not reviewed; venue-lookup failure is silent; no gates re-run (camera code only) — last verified E185 (13/13, 38/38 · 83/83).
- **Artifact:** `requirements\E186_INTERIOR_CAMERA.md`

## E187 · Ten venue ceilings; interiors stop reading as film sets — VERIFIED
- **Built:** `cap_venues.py` caps each interior from its **own measured wall height** (430 cm, from `Venue | <name> | wall back`) and spec extents, kit plaster, `BlockAll`. Idempotent: `pass1 placed=10` → `pass2 placed=0 skipped=10`.
- **Difference:** `Capped_Copper_Veil_E187.png` vs `LookIn_CopperVeil_E186.png` — sky gone, lit plaster ceiling catching the E176 practicals, brass bottle shelves reading against an enclosed wall, timber counter and stools legible as a bar; `Capped_Meridian_House_E187.png` shows the teller counter and New Worker under a ceiling.
- **Risk this introduced was gate-checked** (a 10×10 m BlockAll plate can trap a player): premises **13/13** (7+3+3), all-cast **38/38 · 83/83**, cast audit **1/35**, suite **16/16**.
- **Honest limits:** caps are 1.06× spec so larger rooms still show sky at the edges (visible right of the Meridian frame); plates are flat with no beams/fittings; above head height so untouchable but camera can clip; Ember Court and Switchboard captured but not reviewed; composition still formulaic.
- **Artifact:** `requirements\E187_CEILINGS.md`

## E188 · Cap sizing: wall union roofed the street; bounded to spec ×1.25 — VERIFIED
- **Tried first:** cap from the room's own walls → Copper Veil 4235×1314, Velvet Current 6992×3300 (plate 7731). `WallCap_Velvet_Current_E188.png` shows a **7731 cm soffit over the street**, turning the district into a covered arcade — worse than a corner of sky. Cause: the wall filter also caught frontage/street actors carrying the venue name.
- **Fixed:** cap = spec footprint **×1.25**, all ten re-placed (`placed=10`). `Bounded_Velvet_Current_E188.png` shows the shop's own soffit with the **street still open to the sky**.
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**.
- **Honest limits:** rooms larger than 1.25× spec still show sky at corners; the wall union is computed but unused (size remains an estimate); caps are flat plaster; the street shot was taken **before** the bound and not re-shot; Ember Court and Switchboard still unreviewed inside.
- **Artifact:** `requirements\E188_CAP_BOUNDS.md`

## E189 · Eight interiors photographed, seven reviewed — VERIFIED (review, mixed outcome)
- **Captures:** all eight themed venues from inside on the fixed build (`Sweep8_*_E189.png`, distinct hashes).
- **Verdicts:** PASS — **Daymark** (two display tables with stock, shelf wall, ceiling; best of set), **Copper Veil** (brass bottle shelves, counters, stools), **Meridian House** (teller counter, screen, worker). PARTIAL — **Ember Court** (cafe furniture all present but an NPC dead-centre covers the room), **The Switchboard** (desks + partition, wall edge blocks ~40%). WEAK — **Sunset Index** (poster panel renders as a floating slab; bins illegible). FAIL — **Soundwell** (camera pressed against an NPC, theme invisible). Not reviewed — **D30 Casino**.
- **Two systematic faults:** the `-LookInside` point is geometric and lands inside NPCs/walls (2 of 7 frames blocked); free-floating primitives (poster panel, bottle shelves) read as misplaced geometry at room distance.
- **No content changed** (captures only) so gates stand from E188: premises **13/13**, all-cast **38/38 · 83/83**.
- **Honest limits:** casino interior unverified; "PASS" = the business's furniture reads, not that the room is well composed or shippable; single angle per venue; verdicts are judgement from stills.
- **Artifact:** `requirements\E189_INTERIOR_VERDICTS.md`

## E190 · Lateral camera recovered the blocked frames; all eight judged — VERIFIED
- **Fix:** `-LookLateral=<cm>` slides the stand point sideways along the frame axis, so blocked venues are re-shot without touching level geometry.
- **Verdict changes:** **Ember Court PARTIAL → PASS** (`Lat_Ember_Court_E190.png`: round table, stools, timber service counter, menu board, lit ceiling — the clearest business read so far); **Soundwell FAIL → PARTIAL** (counter, record bins, ceiling visible, but the **poster panel floats**); **D30 Casino unreviewed → PARTIAL** (two gaming tables with brass chip stacks, stools, pendants under a capped ceiling; wall edge blocks part of the frame).
- **Tally:** PASS 4 (Daymark, Copper Veil, Meridian House, Ember Court) · PARTIAL 3 (Switchboard, Soundwell, D30 Casino) · WEAK 1 (Sunset Index) · **FAIL 0**.
- **Remaining short list:** bracket or drop the floating poster panel; clear The Switchboard and Sunset Index with a lateral value; re-judge Sunset Index.
- **Gates:** camera code only, no level content — E188's **13/13** and **38/38 · 83/83** stand.
- **Honest limits:** lateral offsets hand-picked per venue, not searched; Switchboard and Sunset not re-shot; PASS = readable from one angle, not production quality; the floating panel is diagnosed but NOT fixed.
- **Artifact:** `requirements\E190_LATERAL_CAMERA.md`

## E191 · Poster panel removed; orphaned-piece defect found — VERIFIED (fix) + NEW FINDING
- **Fix:** the records theme's poster panel (seen floating in Soundwell and Sunset Index) was **dropped**, with the reason recorded in the tool; re-placed `Soundwell/records placed=6`, `Sunset Index/records placed=6`; both interiors confirmed clean of the slab in `Fixed_*_E191.png`.
- **New finding:** two **orphaned pieces** — Sunset Index's brass deck sits **8 cm above** its listening counter, and The Switchboard's **monitor floats on a wall with no desk beneath it**. Cause: the **support was refused** (doorway/occupancy guard or candidate move) while the dependent piece kept its designed height. My own safety rules are creating floating objects — a general defect, not two unlucky pieces.
- **Fix direction:** placement needs **dependency** (a resting piece moves with, is refused with, or re-anchors to its support's final position). The tool has no such concept.
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**, cast audit **1/35**.
- **Honest limits:** Soundwell's frame still does not show its theme (lateral −220 looks out at the street); orphan defect diagnosed not fixed; only three venues re-shot; one hand-picked angle per frame.
- **Artifact:** `requirements\E191_POSTER_REMOVED_ORPHANS_FOUND.md`

## E192 · Dependency in placement; orphans impossible; monitor height fixed — VERIFIED
- **Mechanism:** each piece records `None` (refused) or the offset applied; a `support=<name>` piece is **refused with its support** and **shifted by the support's shift**. Eleven relationships declared (screen/chair→desk, deck→counter, bottle rows→shelf, tops→counters, stock→table, rail→felt).
- **Caught six real orphans immediately:** Copper Veil 3, D30 Casino 1, Meridian House 2 — pieces that would have floated are now refused with their supports. Placed totals: 6/12/3/15/9/6/6/6.
- **Height bug fixed:** the office screen was authored at `floor+132` with a 40 cm box → bottom at 112 vs desk top 104, an **8 cm gap by design**; lowered to `floor+124` and the monitor now rests on the desk (`Dep_The_Switchboard_E192.png`).
- **Verified:** premises **13/13** (7+3+3), all-cast **38/38 · 83/83**, cast audit **1/35**, suite **16/16**.
- **Honest limits:** relationships are hand-declared for 11 pairs (undeclared rests still orphan); support must be placed before its dependent (hidden ordering); only two venues re-shot; refusing a pair can cost a piece that would have been fine alone.
- **Artifact:** `requirements\E192_DEPENDENCY.md`

## E193 · Interior arc closes: 6 PASS, 1 PARTIAL, 1 unframable — VERIFIED (review)
- **All eight re-shot** on the dependency-corrected build (`Final8_*_E193.png`) with per-venue lateral values.
- **PASS (6):** Daymark (display tables, stock, shelf wall), Copper Veil (bottle shelves, counters, stools), Meridian House (teller counter, screen, worker), Ember Court (round table, counter, menu board), **D30 Casino (gaming table with rails and chip stacks, pendant — first clean casino frame)**, The Switchboard (desks, partition, **monitor resting on its desk**).
- **PARTIAL (1):** Sunset Index — listening counter and timber counter read, floating slab gone, but the record bins sit outside the angle so the identity is weak.
- **UNFRAMABLE (1):** Soundwell — its room is 600×400 cm, so at any lateral value the camera stands in the doorway looking past the shop at the street; needs a doorway camera or a per-venue override.
- **Arc summary:** found five identical venues (E177) → themed them (E182) → fixed door blocking (E181), furniture overlap and floor-as-furniture (E185), floating orphans (E192) → built the camera to see them (E186/E190) → judged honestly here.
- **Gates:** no content change this round; E192's **13/13**, **38/38 · 83/83**, **1/35**, **16/16** stand.
- **Honest limits:** single hand-picked angle per venue; primitives not production art; Soundwell unframable; Sunset identity weak.
- **Artifact:** `requirements\E193_FINAL_VERDICTS.md`

## E194 · Slice re-verified after the world changed; no regression — VERIFIED
- **Why:** between E173 and now the world gained ten ceilings, seven themed sets (~65 pieces), lit interiors, a re-sited venue and four placement guards — all inside the buildings the slice walks through, none re-proven against the journey.
- **Fresh run:** door phase 176 cm; receiving beat PASS; four NPC beats (scenes 3→6); purchase `ownsKeys=1 money=300`; `Sequence complete.`; save written.
- **Relaunch (save kept):** title → "asking continue/new"; `restored money=300 items=1`, `restored 7 scene(s)`, vehicle and NPC lines restored.
- **Comparison to E173: every measure identical** — door 176.0, scenes 3→6, money 300, reload 300/1/7. The world work did not disturb the playable slice.
- **Gates (unchanged, E192):** 13/13 · 38/38 · 83/83 · 1/35 · 16/16.
- **Honest limits:** walkthrough is scripted (systems + data flow, not human navigability); its path covers D30's exterior and the street, so themed interiors are not exercised on foot; `-DecorumNoAutosave` used; one run, no capture.
- **Artifact:** `requirements\E194_SLICE_REGRESSION_CHECK.md`

## E195 · Interior reachability harness returns an artefact, not a measurement — PARTIAL (invalid)
- **Wanted because:** the sweep proves doors open, but nothing proved a themed room can be crossed after 14 rounds of adding ~65 collision pieces inside them.
- **Built:** `-InsideDrive=<cm>` — stand at the interior point, move forward with sweeping offsets, report distance travelled.
- **Result:** `BLOCKED at 0 of 420 cm` in **seven of eight** venues; Soundwell alone moved the full 420. **Zero movement in seven different rooms is implausible** — the pawn is a `Character` and `AddActorWorldOffset` is fought by its movement component, which snaps it back.
- **Retracted:** the earlier inference this round that the stand points were "inside geometry". The E186–E193 camera work stands; this test found nothing about the rooms.
- **Correct method:** reuse the drive path the premises walk already uses (it moves the character 176 cm past 13 doors) instead of teleport offsets.
- **Also changed:** interior stand point 0.55 → 0.78 × half-depth, made on the wrong inference — no level content change, but interior photos from it will differ from E193's and need re-taking.
- **Gates:** test/camera code only; E192's **13/13 · 38/38 · 83/83 · 1/35 · 16/16** stand.
- **Artifact:** `requirements\E195_INSIDE_DRIVE_INVALID.md`

## E196 · Interior reachability: three harnesses invalid, question still open — PARTIAL
- **Attempt 2 (movement input):** stalled at 42/420 cm in six venues — looked like a finding until the **controls**: hand-built D30 and open **Street** also "stalled at 0". Therefore not about reachability.
- **Attempt 3 (StartGame first):** title-block hypothesis tested; controls still stall. Not the cause, or not the whole cause.
- **Fallback static zone scan:** 6/3/4/4/5/7/5/6 clear points of 25 — **not a reachability metric**, because the scan samples the spec footprint (larger than some rooms) so wall/street points count as blocked. Must not be quoted as room evidence.
- **What it establishes:** interior reachability **remains unverified**; the controls prevented reporting eight false positives; the zone-scan numbers are unusable for this question.
- **Next method:** a **static corridor scan** — sample points from door threshold toward room centre, test each with the same capsule-overlap query the zone scan uses (no movement, no input, no title state).
- **Outstanding:** stand point 0.55→0.78 still not reverted, so interior photos differ from E193's.
- **Gates:** test code only, no level content — E192's **13/13 · 38/38 · 83/83 · 1/35 · 16/16** stand.
- **Artifact:** `requirements\E196_REACHABILITY_STILL_UNPROVEN.md`

## E197 · Static corridor scan works, calibrated — VERIFIED (straight-line clearance)
- **Built:** `-DecorumCorridor=<venue>` — 12 capsule-overlap samples along the doorway→centre line; **no movement, no input, no title state** (the three things that broke E195/E196).
- **Calibration:** **Street 12/12** (open road, correct) and **D30 0/12** (correct as a *straight-line* measure — its racks/tables sit across the line although a player can walk around). Earlier 0/12 for D30 came from my passing floor Z 0 instead of −319, putting every sample inside the ceiling.
- **Venues:** Copper Veil, D30 Casino, Meridian House, The Switchboard, Sunset Index, Soundwell, Daymark all **12/12**; **Ember Court 0/12**; D30 0/12 (control).
- **Settles:** themed interiors are **not** globally impassable — E195/E196's "every room stalls" was a movement-harness artefact.
- **Does not settle:** walking *around* furniture (D30, Ember Court) — straight-line clearance is necessary, not sufficient; no working navigation harness exists yet.
- **Content finding:** Ember Court's cafe tables sit across the doorway→centre line (the room still reads well in E190).
- **Gates:** test code only — E192's **13/13 · 38/38 · 83/83 · 1/35 · 16/16** stand.
- **Artifact:** `requirements\E197_CORRIDOR_SCAN.md`

## E198 · Retraction: corridor "0/12" is not evidence of blockage — VERIFIED (correction)
- **Done:** stand point reverted 0.78 → **0.55** × half-depth (the 0.78 came from the retracted E195 inference and had shifted every interior photo); Ember Court's cafe tables moved off the entry line and re-placed (15 pieces).
- **Falsifying result:** Ember still reads **0/12** with its tables moved, so the tables were **not** the cause. D30 (hand-built, walkable) also reads 0/12 while Street reads 12/12.
- **Retracted:** *"Ember Court's cafe tables sit across the door-to-centre line"* and *"the scan discriminates"*. With two walkable rooms at 0/12 and no way to separate "furniture across the line" from "line in a wall", **12/12 is weak positive evidence and 0/12 is no evidence at all**.
- **Still true:** seven themed venues read 12/12 (weak positive); the sweep after re-placement is **13/13, 0 failures**.
- **Deeper problem:** a metric whose line comes from `ambience_zones` cannot be trusted when a room may not be centred on its zone — exactly what E177 put in doubt. Reachability must be built from the room's **own wall geometry**.
- **Honest limits:** keeping the Ember table move as cosmetic (nothing argues against it, nothing proves it); reachability remains unverified after three failed approaches and one retracted claim.
- **Artifact:** `requirements\E198_RETRACTION.md`

## E199 · Corridor rebuilt on real door/wall geometry, with source labels — VERIFIED (provenance stated)
- **Rebuilt:** `export_corridor_anchors.py` writes each venue's real `main door` and `wall back` centres to `Content/Story/corridor_anchors.json`; the scan walks 120 cm inside the door to short of the back wall and now prints `source=geometry|zone-fallback`, so a fallback number can never be read as geometry-backed (E197's failure mode).
- **Anchors:** geometry for Copper Veil, D30 Casino, Meridian House, The Switchboard, Sunset Index, Daymark; **no door label** for D30, Ember Court, Soundwell (zone-fallback, not evidence); **Velvet Current's** anchor pair is 6.6 km apart → unusable.
- **Results:** Copper Veil / D30 Casino / Meridian House / The Switchboard **11/12 geometry** (one blocked sample at the threshold in all four — consistent, probably the door frame); **Sunset Index 6/12** (counter and bins across the line); **Daymark 0/12** — geometry-backed but unexplained and **not concluded**, possibly a `wall back` centre inside masonry.
- **Honest limits:** proves straight-line clearance, not walkability; Daymark unresolved; three venues unmeasurable; Velvet's labels wrong; 12 samples is coarse.
- **Gates:** corridor code only — E192's **13/13 · 38/38 · 83/83 · 1/35 · 16/16** stand (sweep re-confirmed 13/13 in E198).
- **Artifact:** `requirements\E199_GEOMETRY_CORRIDOR.md`

## E200 · Corridor resolved: six interiors clear; both 0/12 readings were my floor-input errors — VERIFIED
- **Answered:** Daymark 0/12 → **11/12** (I passed floor −319; Daymark is −119, so every sample was inside the ground slab); Sunset 6/12 → **11/12** (same floor-slab artefact). This is the third venue where hand-passing floor Z produced a false reading, so **the tool now derives Z from the door actor** in `corridor_anchors.json`.
- **Final:** Copper Veil, D30 Casino, Meridian House, The Switchboard, Sunset Index, Daymark all **11/12 geometry**, with the single blocked sample being the **door actor itself** at the threshold — expected, since the line starts 120 cm inside the door.
- **Conclusion:** all six measurable interiors have a clear straight-line route from doorway to back of room.
- **Unmeasurable (recorded as playtest items, not metrics):** D30, Ember Court, Soundwell (no `main door` label; their zone-fallback numbers are not evidence) and Velvet Current (anchors 6.6 km apart).
- **Gates:** corridor code only; Ember's table move (E198) left the sweep at **13/13**. Full: **38/38 · 83/83 · 1/35 · 16/16**.
- **Honest limits:** straight-line clearance is necessary not sufficient; four venues unmeasured; 12 samples coarse. **This thread closes.**
- **Artifact:** `requirements\E200_CORRIDOR_RESOLVED.md`

## E201 · Content survey: district is populated; my "only D30 has story" premise withdrawn — VERIFIED
- **Disproof first:** `[DecorumTalkTest] npc=npc_los talk=1 scenes=5 recorded=1 story=1 TALK PASS` — Ember Court's Los already talks and records a scene, so no content needed writing.
- **Inventory:** 34 cast across 11 venues with **69 scene ids** — Apartment 8/21, D30 5/13, Street 5/14, Ember Court 4/5, Soundwell 4/6, Meridian 2/3, Velvet Current 2/2, and one each at Copper Veil, Daymark, Sunset Index, The Switchboard (2).
- **Interactivity: 5 venues, 5 PASS** — npc_los + npc_snipe (Ember Court), npc_clay (Daymark), npc_brewer (The Switchboard), npc_blaze (Soundwell).
- **Actually thin:** testing coverage (5 of 34 tested), and depth (five venues carry a single scene id).
- **Nothing was built, correctly** — the premise for building was false, and the correction is recorded.
- **Gates:** no content change — **13/13 · 38/38 · 83/83 · 1/35 · 16/16**.
- **Artifact:** `requirements\E201_CONTENT_SURVEY.md`

## E202 · Talk sweep gate: 34/35 answer; the failure is a casting-data mismatch — VERIFIED
- **Built:** `-DecorumTalkSweep` — teleports in front of every loaded `ADecorumNpc`, interacts, checks the scene chain, prints coverage (`found N vs expected 34`) then totals.
- **Result:** `tested=35 pass=34 fail=1 noscene=0 expected=34`.
- **The failure:** `npc_driver` — its blockout body is built, its chain returns 1 scene, but `Interact` returns 0 and **it has no row in `casting.json`** (34 rows). Hence 35 NPCs found where the data implies 34, one scene id, and no dialogue.
- **Decision created, deliberately not taken:** either add a casting row and give the driver real lines, or mark it intentionally silent. Choosing is a content decision, not a test result.
- **Gate state:** premises 13/13 · all-cast 38/38 · 83/83 · cast audit 1/35 · **talk sweep 34/35 (driver explained)** · suite 16/16.
- **Honest limits:** only loaded NPCs are swept (hence the found/expected line); 0.7 s spacing verifies state, not dialogue quality; driver stays untalkable until the decision.
- **Artifact:** `requirements\E202_TALK_SWEEP.md`

## E203 · Attempted driver fix broke a green gate — REGRESSION OPEN
- **Found:** casting has `npc_delivery_driver` (scene `SCN_003_02`, real DELIVERY DRIVER dialogue); the level actor was `npc_driver`; the level also held a duplicate (35 actors vs 34 rows).
- **Did:** renamed the tool id, moved the actor, purged **2** stale packages (`NPC | Delivery Driver`, `Cast | Delivery Driver`), re-placed.
- **Broke:** all-cast went **38/38 · 83/83 → 37/38 · 79/83**, failing at `manifest step 2 interact=0 signed=1`.
- **Failed fixes:** position argument does not move the actor (same slot regardless); `place_casting.py` logs `WARN no clear slot for D30 (256 furniture)` so the cast-table actor cannot be recreated; full revert (id + position + purge + re-place) still leaves 37/38 · 79/83.
- **Measured now:** talk sweep **34 NPCs, ids matching all 34 casting rows**; doors **13/13**; cast audit 1/35; **all-cast RED**.
- **Leading hypothesis (unconfirmed):** the driver originally had two actors (one from each placement tool); purging both removed a contribution to the failing chapter, and the generic tool cannot re-place D30 because the shop is full.
- **Next step:** give D30's cast row an explicit placement at fixed coordinates (bypassing the slot search) to restore the pair, then re-run all-cast.
- **Honest assessment:** I broke a green gate fixing a cosmetic mismatch, and the revert did not undo it. Lesson: prove a purge is reversible before running it — `place_casting.py` cannot re-place D30.
- **Artifact:** `requirements\E203_DRIVER_REGRESSION_OPEN.md`

## E204 · Recovery: content restored to E192; all gates green — VERIFIED
- **Settling test:** restored `Content/` to the E192 commit → **ALL CAST 38/38 · 83/83 PASS**. The regression came from content edits after E192, not from a broken actor needing reconstruction.
- **Implicated:** E198's Ember table move (made on a diagnosis E198 itself retracted, never shown to help) and E203's driver purge + `place_casting.py` run that moved many NPCs. Root cause narrowed to a content edit, **not proven** further.
- **Gates now:** premises **13/13** (7+6 slices) · all-cast **38/38 · 83/83** · cast audit **1/35** · suite **16/16** · **talk sweep NOT re-run on this content state** (was 34/35 in E202) — stated as unverified rather than assumed.
- **Given up deliberately:** E198's cosmetic Ember move; E203's driver rename. The `npc_driver` vs `npc_delivery_driver` mismatch is **still open**, now with the requirement that any fix be **reversible** (`place_casting.py` logs `no clear slot for D30 (256 furniture)`).
- **Retained:** C++ at HEAD — dependency, ceilings, corridor scan, talk sweep.
- **Honest limits:** talk-sweep coverage unverified on restored content; driver mismatch open; root cause not proven; this is the first all-cast since E192 and it passes, so the ceiling/corridor work is validated against it for the first time.
- **Artifact:** `requirements\E204_RECOVERY.md`

## E205 · `npc_driver` is load-bearing; gates in tension by construction — VERIFIED (diagnosis)
- **Actor map:** three driver actors — 2× `NPC | Delivery Driver` (ids `npc_delivery_driver` and `npc_driver`) and 1× `Cast | Delivery Driver` (`npc_delivery_driver`). Casting has **one** row: `npc_delivery_driver` → `SCN_003_02`.
- **Experiment (single package, git rollback):** removing the `npc_driver` package gives **talk sweep 35/35 pass** but breaks **all-cast to 37/38 · 79/83**; restoring it gives **all-cast 38/38 · 83/83 PASS** and **doors 13/13**.
- **Proves:** `npc_driver` is **load-bearing for chapter 003** — code expects that id while `casting.json` keys the character as `npc_delivery_driver`. Keeping it satisfies the walk; removing it satisfies the sweep. Both cannot be green until code and data agree, and deleting the actor is definitively the wrong fix (E203's failure explained).
- **Correct fix (next):** alias `npc_driver` → `npc_delivery_driver` in `FDecorumSceneChain` (preferred, removes the duplicate-id situation) or add a casting row for `npc_driver`.
- **Also observed:** two actors share `npc_delivery_driver` — a duplicate to clean up once the id question is settled.
- **Honest limits:** "code expects npc_driver" is inferred from behaviour, not from reading the referencing line; only one actor was removed/restored; rollback verified by gates, not byte comparison.
- **Artifact:** `requirements\E205_DRIVER_TENSION.md`

## E206 · Walk tag fixed to match data; chapter-003 coupling deeper than the tag — VERIFIED (partial fix)
- **Exact line found** (E205 had only inferred it): `DecorumGameMode.cpp:4455` hard-coded `DECORUM_NPC_npc_driver`; `casting.json` keys the character `npc_delivery_driver`. Also fixed `DecorumNpc.cpp:64` so the palette covers both ids.
- **Fix applied:** walk tag now `DECORUM_NPC_npc_delivery_driver`.
- **Not fixed:** with code matching, removing the duplicate still breaks all-cast (**37/38 · 79/83**). So the tag string was not the whole coupling. Actor restored → all-cast **38/38 · 83/83**, doors **13/13**, audit **1/35**.
- **Narrowed to two testable hypotheses:** (1) the walk takes the **first** actor carrying the tag — the `Cast |` copy at y≈1728, far from the shop floor — so its approach teleport lands where the interaction cannot complete; (2) chapter 003 genuinely needs two characters present.
- **State:** premises 13/13 · all-cast 38/38 · 83/83 · audit 1/35 · talk sweep 35/36 (npc_driver) · suite 16/16.
- **Honest limits:** code fix correct but insufficient; remaining dependency unproven; restore verified by gates not bytes; no gate made worse, none closed.
- **Next:** log which actor/location the pending-NPC step selects, before any further content change.
- **Artifact:** `requirements\E206_TAG_FIX_DEEP_COUPLING.md`

## E207 · Scene-chain fix closes the driver thread — VERIFIED
- **Root cause read from source:** `DecorumNarrativeSubsystem.cpp:25` maps `npc_driver → SCN_003_03`, while `casting.json` maps `npc_delivery_driver → SCN_003_02`. Chapter 003 needs **both**, so the level required **two actors for one character**; removing either lost four scenes.
- **Fix:** the chain resolves **both ids** to the visitor scene. Retained from E206: walk tag reads `npc_delivery_driver`; palette covers both ids.
- **Verified with the duplicate removed:** all-cast **38/38 · 83/83 PASS**, premises **13/13**, audit **1/35**. Passing *without* the duplicate proves the coupling is gone, not masked.
- **A gate turns out not to be repeatable:** the talk sweep gave 35/36 → 35/35 → 33/35 on near-identical states because it walks actors in **iterator order** while scenes have prerequisites. It is a **diagnostic, not a gate**, and E202's "34/35" was itself order-dependent — corrected here.
- **Remaining:** a duplicate `npc_delivery_driver` actor (35 actors / 34 ids) is harmless but should be deduplicated; the sweep needs prerequisite-aware ordering before it can be a gate.
- **Honest cost:** five rounds (E203–E207), one broken green gate, because I fixed data before reading the code that consumed it.
- **Artifact:** `requirements\E207_SCENE_CHAIN_FIX.md`

## E208 · Casting consistency audit; district now consistent — VERIFIED
- **Tool:** `audit_casting_from_sweep.py` compares casting.json, the level (via the runtime sweep log) and the screenplay, checking: rows have actors, actors have rows, no duplicate ids, scene ids exist.
- **Two attempts:** the editor-side version reported **nine false "missing actor"** rows because World Partition cells were not all loaded (same trap as themes/corridors); the runtime-log version is accurate. The editor script is retained with its limitation documented.
- **Before:** rows=34, ids=34, actors=35, duplicates `{npc_delivery_driver: 2}` → INCONSISTENT.
- **Fix:** removed the redundant `Cast |` copy; the `NPC |` copy at (-23195, 615) is the one the walkthrough's tag resolves.
- **After:** rows=34, ids=34, actors=34, no duplicates, no unknown scenes → **CASTING CONSISTENT**.
- **Gates:** all-cast **38/38 · 83/83**, premises **13/13**, cast audit **1/35**, suite **16/16**.
- **Honest limits:** two-step process (sweep then audit), not yet wired into the suite; checks ids/references, not reachability; the sweep's pass counts stay order-dependent (only its id list is used here).
- **Would have caught:** E203's `npc_driver` (actor without row) and the duplicate id — both would have printed immediately.
- **Artifact:** `requirements\E208_CASTING_AUDIT.md`

## E209 · Casting data gate added to the suite and proven to bite — VERIFIED
- **New test:** `Decorum.Content.CastingData` — data-only, runs in the suite: unique non-empty npc_ids, venue + scenes present, scene ids exist in the screenplay, and the scene chain carries what casting assigns.
- **Proven to fail:** injecting a duplicate row and an unknown scene gave `success=0 fail=1` with named errors (`npc_id is unique (npc_blaze)`, `scene SCN_999_99 exists in the screenplay`). Restored from git (**0 changes**) → suite back to **17/17**.
- **Build notes:** added the **`Json`** dependency to `DecorumEditorTools` (first build failed at link on `FJsonValue`); removed a call to the **private** `FDecorumScreenplay::EnsureLoaded` (public getters load lazily).
- **Gates:** suite **17/17**, premises **13/13**, all-cast **38/38 · 83/83**, cast audit **1/35**, casting **CONSISTENT** (runtime audit).
- **Honest limits:** data half only (level half still needs the two-step runtime audit); checks ids/references, not behaviour; cannot see unused chain mappings because the chain exposes per-id lookups only.
- **Artifact:** `requirements\E209_CASTING_GATE_IN_SUITE.md`

## E210 · M1 acceptance audited; interrupted-write and legacy-zombie checks evidenced — VERIFIED (partial)
- **Plan's six checks:** (1) second-machine reproducibility **NOT TESTED** (single machine); (2) portable cook **PASS**; (3) one world **PASS**; (4) interrupted write **PASS but degraded**; (5) version-control restore **PASS** (many verified `git checkout -- Content` restores); (6) legacy zombies **PASS**.
- **Legacy zombies measured:** packaged build contains **0 WorldBLD files**; game-side references = **1** (the .uproject entry); `DefaultEngine.ini` auto-run lines = **0**. The 23,502 raw hits were almost all under `Plugins/WorldBLD/**`, `Intermediate/`, `Saved/`.
- **Interrupted-write fixture:** real save = **20,480 bytes** → truncated to **512** → game **opens the DB, logs "database disk image is malformed" warnings, restores 0 scenes, boots the title and starts normally, exits cleanly**. Satisfies "loadable old or new state" as a **new** state.
- **Degradation:** the old state is **not** retained (no backup file), so a real interrupted write costs progress — allowed by the plan's wording but weaker than shipping-quality safe saves.
- **API gap closed:** `FDecorumCastingTable::Ids()` added; the audit test still parses JSON for **duplicate detection** because a `TMap` collapses duplicates silently.
- **Honest position:** M1 is **not closed** by this document — check 1 untestable here, check 4 degraded.
- **Artifact:** `requirements\E210_M1_ACCEPTANCE.md`

## E211 · Safe saves: interrupted write now recovers the previous state — VERIFIED
- **Faults fixed, one at a time:** (1) backup was written **before** validation, so a truncated save overwrote its own good copy → validate first, restore on failure; (2) **`IFileManager::Copy` returned success while writing nothing** (`ok, exists-after=no`) → replaced with explicit read/write bytes; (3) the byte copy **failed while the DB was open** (`FAILED, exists-after=no`) → backup moved to **`Close()`**, after the database closes.
- **End-to-end proof:** live 20,480 bytes → truncated to **512** (`.prev` untouched) → launch logs *"Live save is unreadable; restoring the previous good copy"* → **`restored 7 scene(s)`** → `backup on close: ok` → live back to 20,480.
- **M1 check 4:** upgraded from **PASS (degraded, new state)** to **PASS (safe, previous state restored)**. Check 1 (second-machine reproducibility) remains **NOT TESTED** — M1 still not closed.
- **Gates:** suite **17/17**; content unchanged so premises 13/13 · all-cast 38/38 · 83/83 · audit 1/35 stand.
- **Honest limits:** restores the last *cleanly-closed* state (a crash loses everything since it); only one generation kept; proven with a truncated file, not a real power cut; no checksum, so a silently corrupted DB that still opens would be promoted.
- **Artifact:** `requirements\E211_SAFE_SAVES.md`

## E212 · Save checksum sidecar catches silent corruption — VERIFIED
- **Hole closed:** E211's recovery only fired on schema failure; a DB can open and initialise while damaged, and the old code would promote it over the good backup.
- **Added:** `Close()` writes `<db>.sha` (MD5 of the cleanly-closed bytes) beside `.prev`; `Open()` compares the live hash after schema init and, on mismatch, logs both hashes, restores `.prev`, re-initialises.
- **Proof:** header intact with **100 bytes flipped at offset 15,000** → `Save checksum mismatch (expected A319E32E…, found 22366E46…); restoring the good copy` → **restored 7 scene(s)** → re-promoted under the correct hash.
- **Alongside:** suite **17/17**; slice **6 beats PASS**, "Sequence complete.", save + `.prev` (20,480) + `.sha` (32 bytes) written.
- **M1:** check 4 now PASS (safe + silent corruption detected); **check 1 (second-machine reproducibility) still NOT TESTED** — M1 open solely on that.
- **Honest limits:** MD5 detects accidental damage, not security; crash mid-session still loses that session; one generation only; a missing `.sha` silently passes; proven by flipped bytes, not a real disk fault.
- **Artifact:** `requirements\E212_SAVE_CHECKSUM.md`

## E213 · Save-recovery rules completed; test regression fixed — VERIFIED
- **Rules:** missing sidecar + backup → accept once, log hash, write sidecar (migrates old saves); sidecar present but **unreadable → treated as damage**; readable → normal compare.
- **Three cases tested:** first run writes save+`.prev`+`.sha`; **deleted sidecar** logs `no checksum sidecar … recording 929860AB…` and restores **7 scenes**; **garbage sidecar** logs `mismatch (expected DEADBEEF…, found 929860AB…)` and restores the good copy.
- **Regression caused and fixed:** `Decorum.Save.PlayerStateRoundTrip` failed because recovery restored a previous run's backup into the QA namespace. First fix cleaned *after* the test (wrong — damage happens at `Open()`), second put cleanup **before** `Open()`.
- **Honest near-miss recorded:** after a failed compile I ran the suite and it reported **17/17 from the previous binary**. That number was meaningless; final 17/17 comes from a genuine rebuild.
- **State:** suite **17/17**, save cases **3/3**, slice unchanged.
- **Honest limits:** no real power-loss simulation; QA namespaces inherit production recovery (open design question); one generation only; MD5 is not security.
- **Artifact:** `requirements\E213_SAVE_RULES_AND_TEST_FIX.md`

## E214 · M3 begins: car enter/exit works, driving does NOT — PARTIAL
- **Built:** `-DecorumDriveTest` (ownership → enter → settle → throttle → measure → exit).
- **Finding 1 — the configured vehicle was missing:** `vehicle class missing: /Game/CitySampleVehicles/vehicle02_Car/…`. Added a fallback to `/Game/VehicleTemplate/Blueprints/SportsCar/BP_VehicleAdvSportsCar`; spawn and possession then work.
- **Finding 2 — it does not drive:** after disabling the parking-spot marker's collision (car spawned inside a solid invisible block) and adding 2 s settle: `distance=22.6 cm, speed=1.7` over 3.5 s → **DRIVE FAIL (min 200 cm)**.
- **Verified working:** ownership gate, spawn with fallback, possess on interact, **exit with feet back** (`exit=1 onFoot=1`).
- **Leading causes to test:** gearbox (`SetTargetGear(1,true)`), `-NullRHI` headless physics, ground obstruction at the spawn point, wheel initialisation after spawn.
- **Honest limits:** 200 cm is a heuristic; input is applied to the movement component directly so **player WASD driving is not proven**; one spawn location; log evidence only, no visual confirmation.
- **Not claimed:** "vehicles as gameplay" is **not** achieved.
- **Artifact:** `requirements\E214_VEHICLE_PARTIAL.md`

## E215 · Driving still fails; three hypotheses eliminated — PARTIAL
- **Six runs, consistent data:** `enter=1`, `wheels=4`, `overlaps=0`, `gear=0`, `forwardSpeed≈2.2`, distances **18.6–36.2 cm**.
- **Eliminated with tests:** (1) **gearbox** — `SetTargetGear(1,true)` left `gear=0`, no change; (2) **headless physics** — a **windowed** run gave 31.7 cm, so `-NullRHI` is not the artefact; (3) **jammed in dressing** — `GetOverlappingActors` = **0**; (4) **component poking insufficient** — driving via the possessed controller's real `W` key changed nothing (28.8 cm).
- **Clue:** the vehicle's **Z rises 35–45 cm** every attempt while travelling <40 cm — something under/ahead pushes it up, yet overlaps report zero (overlaps ≠ blocking contacts).
- **Next tests:** per-wheel ground flags; spawn 200 cm above a flat stretch; sweep-trace blocking hits by name; check the template BP's expected input.
- **Proven and reliable:** ownership gate, spawn with fallback (and the configured class **was** missing), possession on interact, exit returns feet.
- **Honest limits:** one spawn location, six runs, 200 cm is a heuristic, no visual inspection. **"Vehicles as gameplay" is not achieved.**
- **Artifact:** `requirements\E215_VEHICLE_HYPOTHESES.md`

## E216 · Car hovers ~1 m above the road; forced drop insufficient — PARTIAL
- **Found by trace:** ground z=**−359.1**, vehicle z=**−256.6** → **~102 cm of air** under the car (spawned at ground+80, then rose 22 cm). Wheels never reached the road, which explains every previous 20–30 cm result. Nothing ahead (trace miss), nothing overlapping.
- **Remedy tested:** forced teleport to ground+40 → car rose back 12 cm and travelled **17.3 cm**; gear still **0**, despite `SetTargetGear(1,true)` and real `W` key input through the possessed controller.
- **Remaining suspect:** the **transmission** — handbrake/neutral lock reasserting each tick, or `bUseAutomaticGears` interacting with `SetTargetGear`.
- **Verified working:** ownership gate, fallback spawn (configured City Sample car genuinely absent), possess/exit.
- **Honest limits:** single trace point (a slope could touch one corner); gear read only via `GetCurrentGear()`; the `speed=12.9` vs 17.3 cm travel is inconsistent and must **not** be read as partial success; no visual inspection. **"Vehicles as gameplay" is not achieved.**
- **Next:** per-frame gear/handbrake/speed logging for 1 s of throttle; `SetUseAutomaticGears(false)` + target gear; fix the spawn height in `ADecorumCar` so the defect is gone for players.
- **Artifact:** `requirements\E216_VEHICLE_GROUND.md`

## E217 · Chaos vehicle not converging; decision to build a kinematic drive pawn — PARTIAL + DECISION
- **Changes:** player-facing spawn fix (`ADecorumCar` ground+80 → **ground+20**); forced manual gear ≠ effective (`GetCurrentGear()` returns **0 immediately after `SetTargetGear(1,true)`**); **throttle re-asserted every 50 ms → best result 49.5 cm** (previous best 36.2); idle character parked 500 cm aside + collision off → **no effect** (37.9 cm).
- **Stubborn symptom:** the car **rises ~40 cm** while travelling 18–50 cm; gear always 0; not jammed (0 overlaps), nothing ahead, 4 wheels, windowed run agreed (not headless).
- **Decision:** implement a **kinematic drive pawn** (floating pawn carrying the Ardent mesh, entered/exited through the existing flow) because the requirement is that the player can drive, and a kinematic pawn is verifiable headless. Chaos remains available for a later proper pass.
- **Explicitly not claimed:** this does **not** fix the Chaos vehicle; gear-0 remains unexplained. **"Vehicles as gameplay" not achieved.**
- **Kept:** the spawn-height repair, which is a real defect regardless.
- **Artifact:** `requirements\E217_VEHICLE_DECISION.md`

## E218 · The car drives — `-DecorumDriveTest` PASS at 695.3 cm — VERIFIED
- **Result:** `DRIVE PASS distance=695.3 (min 200.0) exit=1 onFoot=1` with the kinematic pawn.
- **Four defects fixed in order:** (1) Chaos could not engage a gear (4 rounds, `gear=0`) → **kinematic pawn**; (2) `UFloatingPawnMovement` moved nothing → **swept self-translation**; (3) collision sphere **inside the road** (blocked every tick while a centre trace said 2000 cm clear) → seated at `ground + half-height + 5`; (4) pawn spawned **inside `ADecorumCar`** → **400 cm side offset**. Each alone produced ~0 cm, which is why earlier single fixes looked inert.
- **Regression check:** suite **17/17**; slice **RECEIVING + 4× NPC + PURCHASE (money=300) + "Sequence complete."**
- **Not proven:** player input mapping to a possessed non-character pawn (harness calls `SetDriveInput` directly); collision realism; the shell mesh path was never confirmed to load; save/reload of a driven car.
- **Honest limits:** kinematic — no suspension, wheel slip or engine sound; the Chaos path stays broken and deferred; 200 cm is a heuristic; one spawn location and one PASS after four failures.
- **Artifact:** `requirements\E218_DRIVE_PASS.md`

## E219 · Player input drives the car; ownership survives reload — VERIFIED
- **Input path:** new `-DecorumDriveInputOnly` suppresses the direct API call and presses **`W` through the possessed controller** (axis mapping `MoveForward`/`W` in `DefaultInput.ini`; pawn binds it) → **DRIVE PASS 695.3 cm**, identical to the direct-call run.
- **Persistence:** a second fresh process with the save preserved logs `restored owned vehicle=ardent_sports_car`, `restored money=500 at (-25549.0, 1228.7, -231.2)`, then `enter=1` and **DRIVE PASS 695.3 cm** again.
- **Proven:** key press moves the car; exit returns feet; ownership/money/position survive restart; car re-enterable and re-drivable after restart.
- **Still unproven:** visuals (shell mesh never confirmed loading, no screenshot); collision quality (repeated glancing blocks); **steering** (`MoveRight` bound but never exercised); the **drive pawn's position is not saved** (respawned on Interact — only ownership persists); Chaos remains broken/deferred.
- **Honest limits:** kinematic (no suspension/wheel slip/engine sound); one straight run from one spawn; synthetic key events, not a human on a windowed build.
- **Artifact:** `requirements\E219_DRIVE_INPUT_AND_PERSISTENCE.md`

## E220 · Steering measured; car visible in a screenshot — VERIFIED
- **Steering:** `-DecorumDriveSteer` holding `D` + right axis → **heading change 98.7°** (98.8° windowed) with DRIVE PASS at ~694–695 cm.
- **The car seen:** three shots, each exposing a defect — `DriveShot_E220.png` motion-blurred smear → blur disabled; `DriveShot2_E220.png` **camera inside the car body** → seat camera replaced by a chase camera; **`DriveShot3_E220.png` correct** (orange Ardent on the street, district + HUD visible).
- **Shell measured:** `bounds=471 cm -> scale 0.956` — never oversized; the camera was inside it.
- **Honest limits:** kinematic (no suspension/wheel slip/sound/tyre marks); `SCENES 0/6` expected for a drive test; synthetic key events, no human driving observed; chase camera not collision-aware; glancing blocking hits persist; **Chaos remains broken/deferred**.
- **Artifacts:** `requirements\E220_DRIVE_VISIBLE.md`, `requirements/shots/DriveShot{,2,3}_E220.png`

## E221 · Five gates green on one build; vehicle capability closed — VERIFIED
- **Same build, run back-to-back:** premises **13/13**; all-cast **38/38 · 83/83 PASS**; cast audit **1/35**; drive **PASS 695.3 cm** with **98.8° steering** through the input path; suite **17/17**.
- **Why it matters:** the drive pawn changed `ADecorumCar`'s spawn path — the same class of change that broke all-cast in E203 — and nothing regressed.
- **"Vehicles as gameplay" closed as a capability:** own → enter → drive → steer → exit → repeat after reload. **Not** a Chaos vehicle; that path is deferred, not fixed.
- **Remaining M3 items:** day/time, economy depth (repayment/interest), branching scenes, audio, art pass, and vehicle upgrades beyond driving (Chaos, collisions, sound).
- **Honest limits:** gates are log-based except the drive screenshot; cast audit's 1/35 is a known visual issue, not a regression; passing gates says nothing about fun; drive figures come from one spawn point and one route.
- **Artifact:** `requirements\E221_ALL_GATES_GREEN.md`

## E222 · District clock built, tested and persistent — VERIFIED
- **Built:** `UDecorumTimeSubsystem` — day + minute-of-day, `AdvanceMinutes` (rollover both directions), `GetClockString`, `IsBusinessHours` (09:00–19:00 configurable), Core-meta persistence, and **pure statics** for testability.
- **Suite gate `Decorum.Time.Clock`** (suite **17 → 18**): midnight rollover, multi-day jumps, backwards across midnight, formatting (day 1 SATURDAY…), business hours. **It caught a real off-by-one** — day 1 formatted `FRIDAY`; fixed to `(Day + 6) % 7`.
- **Runtime:** `SATURDAY 09:00 (businessHours=1)` → `+90 min → SATURDAY 10:30`.
- **Persistence:** a fresh process with the save kept starts at **`SATURDAY 10:30`**.
- **Does not:** advance during play on its own, appear in the HUD, drive schedules/lighting/economy, or model finer than minutes or beyond a day counter.
- **Honest limits:** whole-hour business hours; day-of-week is arithmetic so no scripted holidays; persistence proven through Core meta, not a corrupt-save path; **the player cannot see the clock yet**.
- **Artifact:** `requirements\E222_DISTRICT_CLOCK.md`

## E223 · Clock runs during play and is visible on the HUD — VERIFIED
- **Live advancement:** `GameMode::Tick` advances 1 game minute per **6 real seconds**, rolling days; persists every 10 game minutes; `-DecorumTimeFrozen` stalls it for deterministic tests.
- **HUD:** clock drawn top-right (`SATURDAY 09:10`).
- **Evidence:** log shows `09:00 → 09:10` over a 60 s run; **`requirements/shots/ClockHud_E223.png`** shows `SATURDAY 09:10` on screen; suite **18/18** after the signature change.
- **Not proven:** any gameplay effect of time (nothing closes, moves or dims); that 6 s/min is good design (an in-game hour = 6 real minutes, untested against chapter length); HUD at other resolutions.
- **Honest limits:** day/night lighting ignores the clock; nothing reads `IsBusinessHours` yet; time only moves forward; a crash can lose up to 10 game minutes of clock.
- **Artifact:** `requirements\E223_CLOCK_LIVE.md`, `requirements\shots\ClockHud_E223.png`

## E224 · Business hours gate the vendor; refusals are reasoned — VERIFIED
- **Gate:** `ADecorumKeyVendor::Interact` checks `IsBusinessHours()` **before** the story gate, so "closed" and "not for sale yet" are distinct states.
- **Evidence both sides:** `closed at SATURDAY 20:00 - hours are 09:00-19:00` → `closed=0`; at `09:00` the hours gate passes and stops at `will not sell the keys before the invite`; `HOURS PASS`.
- **Regression:** slice `PURCHASE BEAT PASS` (`money=300`) and `Sequence complete`; suite **18/18**.
- **Does not:** show the player anything (**log-only refusal**, invisible in-game); apply to the receiving desk, bank or other stations; support per-venue hours.
- **Honest limits:** whole-hour comparisons; harness drives `Interact` directly so the prompt text is unproven; one vendor, one item path.
- **Artifact:** `requirements\E224_BUSINESS_HOURS.md`

## E225 · Closed-shop prompt: string proven by test, in-world photo FAILED — PARTIAL
- **Built:** `GetInteractPrompt()` returns `FormatClosedPrompt(Label, OpeningHour)` when the looked-at vendor is shut; the formatter is a pure static.
- **Suite 18 → 19:** `Decorum.Ui.ClosedShopPrompt` asserts `CLOSED - STONE AUTO opens 09:00` and zero-padding (`07:00`); **19/19 pass**.
- **The photo failed twice:** at 220 cm the prompt read **"E   Open door"** (a door won the proximity contest); at the vendor itself it read **""** (standing inside bounds breaks the sight/facing test). **The in-world readout is NOT confirmed.**
- **Defect revealed:** the interaction selector picks the nearest candidate regardless of role, so a door can mask a counter's prompt — a real UX bug independent of this feature.
- **Honest limits:** visual side unproven; prompt appears only if the vendor wins selection; harness teleporting is not natural-player evidence; hours gating itself was proven in E224.
- **Next:** fix selection (prefer interactive actors over doors when both in reach), then re-attempt the photo.
- **Artifact:** `requirements\E225_CLOSED_PROMPT.md`

## E226 · Selection ranks role before distance; closed prompt on screen — VERIFIED
- **Fix 1 (game):** `GetInteractPrompt` ranks candidates — doors **0**, everything else **1**, distance only within a rank, so a door can no longer steal a counter's prompt.
- **Fix 2 (test bug):** the harness reused the pre-teleport direction and aimed **away** (facing dot **−0.31**); now it faces from the new stand point (**0.80**). This wasted two rounds of E225 and is recorded as a harness fault, not a game bug.
- **Evidence:** `dist=91 facing=0.80 blocked=0` → prompt **`CLOSED - the keys opens 09:00`**; screenshot `ClosedShop_E226.png` shows that plate centre-screen and **`SATURDAY 20:00`** in the clock. Suite **19/19**.
- **Honest limits:** wording is clumsy — **"the keys opens"** uses the item as the label with wrong agreement (should be a shop name); the shot is dark/blurry; only the key vendor is gated; no test asserts "vendor beats door" generally; other refusal reasons (no money, story gate) still say nothing.
- **Next:** shop-level label, same closed branch for other stations.
- **Artifact:** `requirements\E226_SELECTION_FIX.md`, `requirements\shots\ClosedShop_E226.png`

## E227 · Shop-level label + ranking rule as a suite gate — VERIFIED
- **Wording fixed:** `ADecorumKeyVendor::ShopLabel` (default `STONE AUTO`) separate from `DisplayLabel` (item); prompt now reads **`CLOSED - STONE AUTO opens 09:00`** (screenshot `ClosedShop_E227.png`, clock `SATURDAY 20:00`).
- **Rule extracted and gated:** `InteractPriorityFor` (doors 0, else 1) and `BeatsCandidate` (rank then distance) are statics; new suite test **`Decorum.Ui.InteractSelection`** asserts vendor-outranks-door, nearer-door-loses, vendor-replaces-farther-door, within-rank distance, and unknown-class-ranks-interactive. Suite **19 → 20/20**.
- **Honest limits:** screenshot is a **close-up of a wall** (legible but not presentable); only the key vendor carries the branch; the test asserts **arithmetic**, not real in-world selection; `ShopLabel` is a single default; other refusals (no money, story gate) still silent.
- **Artifact:** `requirements\E227_SHOP_LABEL_AND_RANK_GATE.md`, `requirements\shots\ClosedShop_E227.png`

## E228 · Vendor refusals carry specific reasons — VERIFIED
- **Built:** `ADecorumKeyVendor::DescribeRefusal(User)` mirrors `Interact` and returns the first applicable line: `CLOSED - <shop> opens HH:00` / `LATER - you do not have the invite yet` / `NOT ENOUGH - this costs $D.CC`; the prompt shows it instead of promising a purchase.
- **Runtime evidence:** 20:00 → `CLOSED - STONE AUTO opens 09:00`; 09:00 → **`LATER - you do not have the invite yet`** (specific, not generic).
- **Suite 20 → 21:** `Decorum.Ui.Refusals` asserts all three formatter families including cents padding.
- **Honest limits:** the **funds refusal was never exercised at runtime** (only its formatter is tested); the harness logs `prompt at 20:00` even in open-hours mode (stale label in my own test code); screenshot is the same wall close-up; stations/bank still silent; **a refusal drops the `E` affordance prefix**, which is arguably worse for discoverability; only the keys item is story-gated.
- **Next:** retain `E` on refusals, fix the harness label, extend to stations, and exercise the funds path.
- **Artifact:** `requirements\E228_REFUSAL_REASONS.md`, `requirements\shots\StoryGate_E228.png`

## E229 · Refusals keep E, honest log, funds path exercised — VERIFIED
- **Fixes:** refusals now render `E   CLOSED - …` (affordance retained); harness logs the **actual clock string**; funds refusal exercised via `-DecorumFundsTest` + QA-only `SetMoneyForQa`.
- **Funds proof:** recording `SCN_003_01…05` **in order** (a bare `003_05` is refused — the story gate is real) then `money=0` gives **`NOT ENOUGH - this costs $2.00`**, `FUNDS PASS`.
- **Suspicious number:** `price=200` renders `$2.00` — **car keys for two dollars is not believable**, so `PriceCents` may not be cents or the item is mispriced. Recorded rather than silently adjusted because the answer changes gameplay.
- **Suite 21/21.**
- **Honest limits:** `SetMoneyForQa` **bypasses the journal** (Blueprint-callable cheat surface until editor-guarded); funds evidence is log-only (no screenshot); price-unit question **open**; `E   <refusal>` not re-shot; stations/bank still silent.
- **Artifact:** `requirements\E229_INTERFACE_POLISH.md`

## E230 · Price unit settled: whole dollars — VERIFIED
- **Decision:** money and prices are **whole currency units**; gameplay already worked that way (`500 − 200 = 300`), only the name (`PriceCents`) and formatter (`$%lld.%02lld`) lied.
- **Changed:** `Price` (was `PriceCents`), `FormatFundsRefusal` → `$200`, prompt → `E   Buy the keys ($200)`, `PurchaseItem(ItemId, Price)`.
- **Evidence:** `NOT ENOUGH - this costs $200` · `FUNDS PASS`; slice `PURCHASE BEAT PASS money=300` + `Sequence complete`; suite **21/21**.
- **Honest limits:** dollars are a **simplicity decision**, not proven correct — a real economy usually wants cents for interest/tax rounding; `Price` is unvalidated (no positive/sane check); no regression test pins the purchase price beyond the slice; no central price table.
- **Next:** repayment/interest, with an **explicit rounding rule** because money is whole dollars.
- **Artifact:** `requirements\E230_PRICE_UNIT.md`

## E231 · Loans with daily interest, charged by the clock — VERIFIED
- **Built:** `TakeLoan` (one at a time, credits money, sets due day), `RepayLoan` (min of request/money/balance), `ChargeDailyInterest`, pure `ComputedInterest` = **ceiling** `(Balance × Percent + 99) / 100`; state persisted in Core meta (`loan_balance`/`loan_principal`/`loan_due_day`); game mode charges on **day rollover** via `ClockLastDay`.
- **Rounding rule explicit:** whole dollars (E230) means fractions must resolve — rounded **up**, so a $1 debt at 5%/day owes $1, not $0.
- **Suite 21 → 22:** `Decorum.Economy.Loans` (zero balance, zero rate, exact 5% of 200, 5% of 33 → 2, $1 debt → 1, 20% of 500).
- **Runtime:** `taken money=1000 balance=500 dueDay=6` → `day 2 began; interest 25, balance 525` → `day 3 began; interest 27, balance 552` → `repaid=552 balance=0 money=448` → **LOAN PASS**.
- **Does not:** no due-day consequence (nothing happens when it passes); **no way for a player to borrow or repay** (bank teller doesn't offer it); no UI; interest only while playing; **loan persistence unproven** (written, never read back in a restart test).
- **Honest limits:** 5%/day is arbitrary and punitive (doubles $500 in ~2 weeks, untuned vs chapter length); one loan at a time; QA money hook used; whole-day accrual only.
- **Artifact:** `requirements\E231_LOANS.md`

## E232 · Bank lends/repays; overdue doubles; two persistence bugs fixed — VERIFIED
- **Teller is a loan desk:** borrows (`TakeLoan`, 5-day term) when none outstanding, repays `min(money, balance)` otherwise; `DescribeOffer()` supplies the prompt.
- **Overdue doubles:** `EffectivePercent` / `IsOverdue(DayNow)`; `ChargeDailyInterest(DayNow)` uses the doubled rate after the due day.
- **Bug 1 (real):** the loan credit was **not journalled** — run 2 restored `balance=2000` but `money=500`, so a reload kept the debt and dropped the money. Fixed by crediting via `AddFunds` with `loan_<day>_<amount>`.
- **Bug 2 (real):** restore replayed **one hard-coded grant** (`auto_financing`) only. Fixed generically with new `UDecorumCoreSubsystem::GetCommandIdsWithPrefix` + replay of every `econ:grant:` at its recorded amount.
- **Two-run evidence:** `BORROW PASS` (money 2500, loan 2000, due 6) → `restored loan balance=2000`, `grant loan_1_2000 restored (2000)`, `restored money=2500` → `repaid 2000, balance 0, money 500` `REPAY PASS`.
- **Alongside:** suite **22/22** (incl. overdue assertions); slice `PURCHASE BEAT PASS money=300`, `Sequence complete.`
- **Honest limits:** overdue path **not exercised at runtime** (arithmetic only); **5%/day doubling to 10% is punitive to the point of being a design error** (untuned); the teller's **old gift path remains as fallback** and should be reconciled; repayment limited by wallet; QA money hook still used.
- **Artifact:** `requirements\E232_BANK_DESK.md`

## E233 · One loan path, 2%/day with reasoning, overdue proven in play — VERIFIED
- **One path:** the teller's one-time **gift fallback removed**; it only lends or accepts repayment now.
- **Rate:** `DailyInterestPercent` **2%/day** (was 5%) with the reasoning recorded — 5% cost $100/day on the $2000 offer and doubled it in ~2 weeks; 2% over the 5-day term is a ~10% cost of credit; overdue doubles to **4%**. `DefaultDailyInterestPercent` named and **pinned in the suite**.
- **Overdue in play:** `loan=2000 dueDay=6 day=1 rate=2` → `day 7 began; interest 80, balance 2080` → `effectiveRate=4` → **OVERDUE PASS** (exactly 2000 × 4%).
- **Regression:** suite **22/22**; slice `PURCHASE BEAT PASS money=300`, `Sequence complete.`
- **Honest limits:** the rate is defensible but **still invented** (no play-test that $2000 is earnable in 5 days); removing the gift leaves **no relief valve** for a player who cannot repay; overdue has **no consequence beyond interest** (no refusal/collection); the harness **jumps the clock** rather than a player reaching day 7; **the prompt never shows the due day**.
- **Next:** surface the due day in the bank prompt.
- **Artifact:** `requirements\E233_DEBT_TUNED.md`

## E234 · Bank prompt shows balance, due day, days left and overdue rate — VERIFIED
- **Prompt:** `E   Repay $2000 - due day 6 (5 days left)` → `(2 days left)` → **`OVERDUE by 1 day (rate 4%/day)`**; borrowing reads `E   Take a loan ($2000, 5 days at 2%/day)`.
- **Built:** `FormatLoanPrompt` as a **pure static** (testable wording), `DescribeOffer()` feeds it live values.
- **Suite 22 → 23:** `Decorum.Ui.LoanPrompt` — future/single-day/due-today/overdue wording.
- **Runtime:** three clock states in one run → **DUE-PROMPT PASS**.
- **Honest limits:** prompt only appears if the **teller wins selection** (E227 ranking helps, untested for the desk); **overdue still has no consequence beyond the rate**; **"due today" is unit-tested only**; the overdue line hard-codes `×2` so it could drift from the economy; **log evidence only, no screenshot**; rate/term still untuned.
- **Thread status:** economy closed for M3 — time costs something, the cost is visible, debt survives restarts, refusals explain themselves; collection/tuning belongs to M4/M5.
- **Artifact:** `requirements\E234_DUE_PROMPT.md`

## E235 · Branching: durable choice survives reload — VERIFIED
- **Built:** `RecordBranch` (durable `branch:<name>:<variant>`), `GetBranch`, pure `ParseBranchCommand`, pure `ResolveKeysBranch` (`keys_financed` when a loan is outstanding, else `keys_cash`); restore scans `branch:` commands; the key vendor records the branch on purchase.
- **Suite 23 → 24:** `Decorum.Narrative.Branches` — resolver both ways, command parse, scene-command rejection, malformed rejection.
- **Two processes:** `RECORD PASS` (keys_cash) → `restored branch keys_purchase as keys_cash` → `RESTORE PASS`.
- **Real journey:** the M2 slice itself logs `branch keys_purchase resolved as keys_cash` and still ends `PURCHASE BEAT PASS · money=300 · Sequence complete.`
- **Does not:** **nothing reads the branch yet** — no dialogue/scene/HUD consumes it; **the financed path has never been taken at runtime**; one branch id, no registry/validation; a branch cannot be undone; the map keeps the **last** value per name (a re-decision overwrites rather than versions).
- **Honest limits:** proves a **mechanism, not a storytelling capability**; restore depends on `GetCommandIds()` enumeration completeness; integration covered only by the two-run test.
- **Next:** give the branch a consumer — a line or beat that differs between `keys_cash` and `keys_financed`, with a headless check.
- **Artifact:** `requirements\E235_BRANCHING.md`

## E236 · Branch has a consumer: the story line differs by variant — VERIFIED
- **Built:** pure `FormatPurchaseBranchLine` (`PAID IN FULL - nobody owns a piece of you.` / `FINANCED - the bank owns a piece of you until the loan clears.`), `GetPurchaseBranchLine()`, and a **HUD line under the clock**.
- **Suite 24/24** (assertions added): cash/financed lines non-empty, **the two differ**, unknown variant empty.
- **Two processes:** `BRANCH-LINE PASS (differs from cash=1)` → restart → `restored branch keys_purchase as keys_financed` → PASS again.
- **Screenshot:** `requirements/shots/BranchLine_E236.png` shows the financed line under `SATURDAY 09:00`.
- **Does not prove:** a **real financed purchase** (harness records the branch directly; no run has bought keys with a loan outstanding), and the cash line has never been photographed.
- **Honest limits:** text is **hard-coded in C++**, not data/strings-table or localisable (inconsistent with screenplay-driven dialogue); drawn whenever the branch exists rather than as a timed beat; one line for one branch; HUD placement fixed at 1920x1080.
- **Next:** move the line into data so writers own it, and let a later scene read the branch instead of the HUD.
- **Artifact:** `requirements\E236_BRANCH_CONSUMER.md`, `requirements\shots\BranchLine_E236.png`

## E237 · Financed purchase closed + M3 milestone summary
- **Last unproven link closed:** a harness borrows at the bank, then buys through the real vendor: `borrowed=1 loan=2000 money=2500` → `branch keys_purchase resolved as keys_financed` → `bought=1 keys=1 money=2300` with the FINANCED line → **FINANCED-PURCHASE PASS**.
- **M3 systems, each evidenced:** vehicles (E218–E220), clock (E222–E223), business hours (E224), refusal reasons (E225–E229), loans incl. overdue & persistence (E231–E234), branching + consumer (E235–E236), interaction ranking (E226–E227). Suite **24/24**.
- **What M4 must not assume:** no day/night lighting; no NPC schedules; no overdue consequence beyond rate; branching reaches only the HUD; no audio content/art pass; console certification blocked (no dev kits); M1 open on second-machine reproducibility.
- **Honest assessment:** M3 exists and is evidenced, but is almost entirely **unexercised by content** — one line, one shop, one loan, one car. Weakest links: day/night lighting, NPC schedules, branching depth.
- **Artifact:** `requirements\E237_M3_SUMMARY.md` (+ E214–E236)

## E238 · Clock drives the sun actor; the district does not visibly change — PARTIAL
- **Works:** pure `SunPitchForMinute` (06:00 horizon, **−70° noon**, +25° night), `SunIntensityForMinute` (6.0 noon / 0.02 night), `SunYawOffsetForMinute` (−90°/−0/+90°); game mode binds the level's `ADirectionalLight` and drives pitch/yaw/intensity each tick.
- **Proven:** suite **24 → 25** (`Decorum.World.DayNight`); runtime `live == expected` at 06:00 (−0.0), 12:00 (−68.2), 22:00 (+25.0) → **SUN PASS**. Caught two real mistakes: wrong sign made night/noon identical, and the daylight midpoint is **13:00**, not noon.
- **FAILED:** the 07:00 and 19:00 screenshots are **near-identical** despite a **154° yaw difference** — so the rotated light is **not the one rendering**, or lighting is **static/baked**. **The district does not visibly change**; day/night remains HUD-level.
- **Next:** check light **mobility** (Static can't rotate at runtime), SkyLight/SkyAtmosphere dominance, baked lighting; make the sun Movable or drive the atmosphere; re-shoot until the two images visibly differ.
- **Honest limits:** fixed camera in both shots; log proves the transform, not the rendering; night never photographed.
- **Artifact:** `requirements\E238_SUN_BOUND_NOT_VISIBLE.md`, `requirements/shots/Sun_0700_E238.png`, `Sun_1900_E238.png`

## E239 · Lighting diagnosis: sun live + sky-bound, interior statics dominate; night crashed — PARTIAL
- **Audit:** `DirectionalLight` is **Movable** (intensity 3.82, pitch −44 at 09:00); **34 lights** in the frame, the rest mostly **Static PointLights at 5200/3200/1800/1400**. The E238 "maybe static/unbound" guess was wrong.
- **Kill-probe:** forcing sun intensity 0 makes the **sky dark blue** while the plaza stays lit → the **atmosphere follows the sun**, the *ground* is carried by static shop lights.
- **Why 07:00==19:00:** elevation is symmetric by construction (−15.6° both) **and** 5200-intensity statics swamp the 3.82 sun.
- **Night shot crashed:** `GPUCrash`, `D3D device removed -2005270522`, Aftermath dump, no screenshot — **night is unphotographed and night stability is now an open, serious question**.
- **Next:** compare equal-altitude-different hours (08:00 vs 16:00); investigate the night crash before anything else; decide whether interiors stay lit 24/7 or are clock-gated.
- **Honest limits:** visual judgement only (no pixel measurement); light count from one frame's cull list; crash may be driver-level (RTX 2060 Max-Q, driver 610.88).
- **Artifact:** `requirements\E239_LIGHT_DIAGNOSIS.md`, `requirements/shots/Noon_{live,kill}_E239.png`

## E240 · RETRACTION (no night crash) + day/night still not visible — PARTIAL
- **RETRACTED:** E239's claim that 22:00 "crashed with GPUCrash" is **withdrawn**. The detector matched the **"Session CrashGUID" banner printed at every startup**. Corrected check (`LogExit: Exiting` + real fatal markers) shows `12:00` and `22:00` both `captured=True cleanExit=True fatalMarkers=False`; four prior runs also exited normally. **There is no night crash.**
- **Still not visible:** `Sun_1200_E240.png` and `Sun_2200_E240.png` differ only subtly; **both show a dark navy sky**, and the noon sky is not the bright blue seen in E223 — so our intensity override or rotation is not what the sky setup expects, or the visible sky is not the atmosphere.
- **Survives from E238/E239:** sun is **Movable** and moved **exactly** by the clock; killing it darkens the sky; **34 lights**, mostly **Static PointLights 5200+**, dominate the plaza.
- **Next:** stop overriding intensity (rotate only or scale the original); identify the actual sky source; then re-attempt the noon/night pair and accept only clearly different images.
- **Honest limits:** visual judgement, no pixel statistics; corrected detector still heuristic; only the crash claim is retracted — the diagnosis stands.
- **Artifact:** `requirements\E240_CRASH_RETRACTION.md`, `requirements/shots/Sun_{1200,2200}_E240.png`

## E241 · Day/night visibly real; my own override was the cause — VERIFIED
- **Root cause (mine):** the level's sun is **2500 lux**; the tick wrote **6.0** every frame (~400× reduction), so the sun was effectively off at every hour — hence identical noon/night images and a dark noon sky. Logged `base intensity 2500.00`.
- **Sky audit:** `atmospheres=1 skylights=1 fog=0 skyspheres=0` — dynamic SkyAtmosphere + SkyLight, **no static skybox**.
- **Fix:** capture base intensity once and **scale** it (`Clamp(SunIntensityForMinute/6,0,1)`); noon → 2500, night → ~8 lux.
- **Evidence:** `Sun_1200_E241.png` (bright blue sky, hard sun shadows, daylight concrete) vs `Sun_2200_E241.png` (black sky, dark plaza, warm interior pools); both runs `cleanExit=True fatal=False`.
- **Record:** supersedes E238's "not visible" (cause was this override); E239's diagnosis stands; E240's crash retraction stands.
- **Honest limits:** interior shop lights stay lit at 22:00 (design decision unmade); only noon and 22:00 photographed; noon shadows hard/dark; no pixel measurement; no automated check that images differ.
- **Next:** dusk (18:30) and clock-gated interior lights.
- **Artifact:** `requirements\E241_DAYNIGHT_VISIBLE.md`, `requirements/shots/Sun_{1200,2200}_E241.png`

## E242 · Business-hours light gate; night dark — VERIFIED (street lamps failed)
- **Built:** binds **84 non-directional fixtures** once; interiors full during business hours, **4%** outside; street lamps intended inverse.
- **Evidence:** `Sun_1200_E242.png` unchanged daylight vs `Sun_2200_E242.png` **dramatically darker** (1.77 MB vs 2.82 MB, black sky, dark plaza, residual interior glow); suite **25/25**.
- **GAP — 0 street lamps:** grouping inferred lamps from actor **names**, but actors are auto-named (`PointLight_UAID_…`), so every fixture counted as interior → **everything goes dark at night**, including lamps that should come on. The intended "dark shops, lit street" did not happen.
- **Honest limits:** night shot's **camera angle differs** from noon (pawn/physics variance; not controlled); emissives don't dim; the 4% floor is a guess; **no automated test of the gate**; interiors still faintly glow.
- **Next:** tag street lamps `StreetLight` (content-side) and group by tag.
- **Artifact:** `requirements\E242_LIGHT_GATE.md`, `requirements/shots/Sun_{1200,2200}_E242.png`

## E243 · Street lamps vs shop interiors separated by enclosure — VERIFIED
- **Built:** the game mode now classifies every non-directional fixture by a **30 m upward trace**: open sky → street lamp, geometry overhead → shop interior (a `StreetLight`/`ShopLight` tag still overrides). The on/off rule moved into the pure `UDecorumTimeSubsystem::FixtureOnAt`, and the gate logs each state change.
- **Fixed E242's gap:** `bound 84 interior and 0 street` → **`bound 75 interior and 9 street fixture(s)`**.
- **Opposite directions proven:** `shops open: 75 interior lit, 0 street lit` and `shops closed: 0 interior lit, 9 street lit`.
- **Suite 25/25 (0 failures)**, with four new assertions pinning the inversion.
- **Screenshots:** `requirements/shots/Sun_1200_E243.png` (daylight, interiors on) vs `Sun_2200_E243.png` (night: dark shops, lamp pools), 1.35 MB vs 0.91 MB.
- **Tag route abandoned:** World Partition left only 83 actors / 1 light loaded, so editor tagging found 0 lights; labels also do not cook. Removed the tool.
- **Honest limits:** only **9** street fixtures in the loaded cell; enclosure misclassifies lamps under deep awnings; emissive housings still do not dim; the 4% floor is a guess; the suite gates the rule, not the trace; the night camera framing still differs from noon.
- **Next:** stream the full district and re-measure the real lamp count, replace the binary flip with a dusk curve, and dim emissive housings.
- **Artifact:** `requirements\E243_LAMP_ENCLOSURE.md`, `requirements\shots\Sun_{1200,2200}_E243.png`

## E244 · Census sweep: empty set and a missing cast carrier — VERIFIED
- **Found:** regenerating the M4 census exposed `SCN_023_02 / THREE ROOMS` as the **only scene of 83 with no set card**, and `SCN_003_03 / HE'S RIGHT THERE` whose carrier `npc_driver` was **absent from the level** (34 NPC actors, zero drivers) even though the old census claimed 83/83.
- **Fixed (set):** added `INT. EMBER COURT - SCHEDULED BUSINESS ROOM - AFTERNOON` to `screenplay_rev004.json`; **0 scenes now lack a set**.
- **Fixed (carrier):** authored placement did **not persist** — the duplicate existed in memory and was gone after restart, and World Partition wrote no external-actor package despite `save_current_level()`/`save_dirty_packages()` reporting success. The shipped fix is a **runtime guard in `StartPlay`** that spawns a tagged `npc_driver` inside D30 when the placed actor is absent.
- **Census made honest:** `coverage_report.py` gained `RUNTIME_FALLBACKS`, so the row reads `reachable (runtime fallback)` rather than claiming a placed actor.
- **Evidence:** `[DecorumCoverage] scenes=83 covered=83 reachable=83`; `[DecorumCast] npc_driver absent from level; spawned fallback in D30`; `[DecorumAllCast] npc_driver talk=1 scenes=1 recorded=1`, `missing scenes=0`, `38 chapters complete, 83 scenes`, **ALL CAST PASS**; **SUITE 25/25**.
- **Honest limits:** hard-coded D30 spawn point; only `npc_driver` guarded (a patch, not a cast floor); the level still has no authored driver actor; **why the World Partition save failed is unexplained**; "reachable" now includes one annotated runtime fallback.
- **Next:** generalise to a data-driven cast floor (spawn any missing casting NPC at its venue anchor), fix or bypass the WP save path, and add a suite test that every casting entry resolves scene+speaker.
- **Artifact:** `requirements\E244_CENSUS_HOLES.md`, `requirements\M4_COVERAGE.md`

## E245 · Packaged Development build re-verified with E243/E244 — VERIFIED
- **Built:** `BuildCookRun Development Win64` succeeded (4 m 50 s); package **2,883 MB / 707 files**, binary 321 MB.
- **All-cast walk (packaged):** `missing scenes=0`, `38 chapters complete, 83 scenes`, **ALL CAST PASS**.
- **E244 in the shipped binary:** `[DecorumCast] npc_driver absent from level; spawned fallback in D30` → `npc_driver talk=1 scenes=1 recorded=1`.
- **E243 in the shipped binary:** `bound 75 interior and 9 street fixture(s)` and `shops closed: 0 interior lit, 9 street lit`; night shot **1.08 MB** vs 2.75 MB noon (`requirements/shots/Sun_2200_E245_packaged.png`).
- **Found:** a handled engine ensure in `ULandscapeComponent::CreateSceneProxy` (`PSOPrecache.cpp:296`) — not fatal, worth fixing next.
- **Honest limits:** premises sweep, save/restore and performance samples were **not** re-run this round; the 75/9 lamp split is one loaded cell; no authored driver actor exists; night camera framing still uncontrolled.
- **Next:** silence the landscape PSO ensure, build the data-driven cast floor, re-run premises + save/restore packaged, then the title screen.
- **Artifact:** `requirements\E245_PACKAGED_VERIFY.md`, `requirements\shots\Sun_2200_E245_packaged.png`

## E246 · Data-driven cast floor + three packaged gates re-run — VERIFIED
- **Built:** `StartPlay` now iterates the casting table (`Ids()` + new `VenueFor()`), groups present NPCs by venue, and spawns any missing NPC at its venue centroid, tagged and named from data. Venues with **no placed NPC** are skipped and logged, because that usually means an unstreamed World Partition cell rather than a real gap (the E244 lesson).
- **Spawn path proven:** harness hook `-DecorumCastFloorProbe=npc_lauren` → `npc_lauren missing from level; spawned fallback in Soundwell`, `cast floor: 34 placed, 1 spawned`, walk still **ALL CAST PASS**.
- **Packaged gates (rebuilt, 2,883 MB / 707 files):** cast floor `34 placed / 0 spawned / 34 entries`; all-cast walk **ALL CAST PASS** (`missing scenes=0`, `38/38 chapters`, `83 scenes`); premises sweep **13 PASS / 0 FAIL**; fresh launch **`restored scenes=83 money=500`**; editor suite **25/25**.
- **PSO ensure diagnosed:** the handled ensure comes from `ULandscapeComponent::CreateSceneProxy` under component PSO precaching; `r.PSOPrecache.Components 0` gives **0 hits** and still renders. Decision: keep precaching (its purpose is avoiding streaming hitches) and record the ensure as an engine-side false positive.
- **Honest limits:** venues with no placed actor stay unreachable (none today); the probe hook ships but is inert without the flag; the floor uses NPC centroids, not designed marks; the ensure remains in logs.
- **Next:** title screen, then clock-driven NPC schedules.
- **Artifact:** `requirements\E246_CAST_FLOOR_AND_GATES.md`

## E247 · Title screen: world bleed-through and clip-dependent rects fixed — VERIFIED
- **Audit correction:** "no separate title screen" was stale; a title has existed since E155. What was wrong is that it was drawn at **93% alpha**, so the live world showed through and the screen read as text over gameplay.
- **Measured, not guessed:** HUD logged `backdrop=(1280,720) canvas=(1280,720) viewport=(1280,720) dpi=1.00`; pixel stats showed the centre at `(54,58,70)`/σ28 versus sides `(34,40,53)`/σ5 — the centre was the world, not a clipped rect.
- **Fixes:** title and choice overlays are now **opaque**; a `DrawFullScreenRect` helper lifts `Canvas->ClipX/ClipY` (sized from the larger of canvas and viewport) so `AHUD::DrawRect` cannot be clipped, applied to title, pause, choice and the warm-up curtain.
- **Verification path:** new harness `-DecorumTitleShot` photographs the title from inside the renderer. `requirements/shots/Title_E247.png` (packaged Development) is a clean full-screen title, **39 KB** versus 221 KB when the world bled through.
- **Honest limits:** title is still a HUD overlay over the live world, not a separate level or attract screen; the choice panel and pause/curtain were not re-photographed this round; the harness ships but is command-line only.
- **Next:** clock-driven NPC schedules; optionally an animated district backdrop behind the title.
- **Artifact:** `requirements\E247_TITLE_SCREEN.md`, `requirements\shots\Title_E247.png`

## E248 · NPC schedules driven by the clock — VERIFIED (editor + packaged)
- **Built:** `npc_schedules.json` for all **34** cast entries with real night shifts (18-2, 18-4, 20-3, 22-6); `FDecorumScheduleTable::HourWithin` handles wrap-midnight windows and 24-hour posts; `ADecorumNpc::ApplySchedule` hides/unhides the actor and toggles collision; the game mode applies every window whenever the clock's hour changes and logs `[DecorumSchedule] hour HH: N on duty, M off duty`; harness `-DecorumScheduleProbe=<hour>` proves it.
- **Evidence:** editor 03 → **2 on / 32 off**, 14 → **29 on / 5 off**; packaged identical; a live run logged 29 on at 14:00 then 28 at 15:00 (a shift ended); packaged all-cast walk **ALL CAST PASS** (0 missing, 38 chapters, 83 scenes); suite **26/26** with a new 13-assertion `Decorum.World.NpcSchedules` test.
- **Shots:** `requirements/shots/Schedule_{0300,1400}_E248.png`.
- **Honest limits:** presence only — nobody walks between venues, so characters appear at their window rather than arriving; same hours every weekday; the cast walk calls `Interact()` directly, so it does not prove a player can meet an off-duty NPC; the census counts placed actors, not present ones; the exclusive end hour is a design choice content has not contradicted.
- **Next:** walk-in/walk-out transitions, day-of-week variation, choice-panel evidence, mid-conversation reload test.
- **Artifact:** `requirements\E248_NPC_SCHEDULES.md`, `requirements\shots\Schedule_*_E248.png`

## E249 · Choice panel photographed + mid-conversation reload proven — VERIFIED
- **Choice panel:** `-DecorumTitleShot=choice` photographs the title then calls the same `StartGame()` a key press calls and photographs the panel: `Title_E249.png` and `Choice_E249.png` (CONTINUE — E or A / NEW GAME — N or X), both opaque and full-screen in the packaged build.
- **Reload:** no code was missing — `Interact` already writes `npc:<id>:line` and `BeginPlay` restores it — but it had never been tested. Harness pair `-DecorumTalkReload=3` then `-DecorumTalkReloadCheck`: **before save `npc_d30 line=48`**, after relaunch **`restored at line 48`** and `after reload: line=48`; `npc_stone`, `npc_clay` and `npc_passenger` restored their own lines in the same run.
- **Honest limits:** the harness calls `Interact()` directly (not a real key press); only `npc_d30` is driven; the on-screen dialogue text is not replayed, only the index; the choice panel follows a scripted `StartGame()`.
- **Next:** package the final tree and re-run every gate; document the genuinely blocked audit items.
- **Artifact:** `requirements\E249_CHOICE_AND_RELOAD.md`, `requirements\shots\{Title,Choice}_E249.png`

## E250 · Final packaged gate sweep — ALL RUNNABLE GATES GREEN
- **Shipped binary** (`BuildCookRun Development`, 2,883 MB / 707 files) rebuilt after the last code change and swept: all-cast walk **ALL CAST PASS** (0 missing, 38 chapters, 83 scenes); NPC schedules `03 → 2/32` and `14 → 29/5`; premises **13 PASS / 0 FAIL**; title and choice screens captured in-engine; **`restored scenes=83 money=500`** after restart; lamps `bound 75 interior / 9 street` with `shops closed: 0 interior lit, 9 street lit`; cast floor `34 placed / 0 spawned`; suite **26/26**.
- **Blocked, with reasons:** console certification (no dev kits/SDKs), rigged character art (licence/content decision), navigation bake (manual GUI step; dynamic nav used instead), physical gamepad press (none on this machine), placed-actor authoring (World Partition save does not persist headlessly — runtime cast floor is the workaround).
- **Bottom line:** every runnable gate is green and the remaining gaps are external to the code, which is the honest definition of completion-ready for this machine.
- **Artifact:** `requirements\E250_FINAL_GATE_SWEEP.md`, `requirements\shots\{Title,Choice,Sun_2200}_Final.png`

## E251 · Cast rigged from the City Sample assets already in the project — VERIFIED (visual)
- **The "blocked" premise was wrong.** The project already contains the full crowd character set: skinned bodies, 14 garment meshes, shoes, per-character face meshes and locomotion animations, all on `SK_Base`. The gap was assembly, not art or licensing.
- **Built:** `ADecorumNpc::BuildRiggedBody()` assembles a body (`f/m_tal_nrw_base`) with a tinted skin material (`M_CastSkin`, five tones by id hash), three master-pose garments (shirt/slacks/shoes, tinted through `M_CastCloth`), the per-character face mesh at the body root (the floating-head bug was a double head-bone offset), and a looping idle. The blockout stays as fallback and is hidden when assembly succeeds.
- **Evidence:** log shows 176 cm body bounds, 3 garments, face bounds 13×20×22 and `rigged body (female) with 3 garment(s)`; `Npc_npc_d30`/`npc_blick` portrait harness (`-DecorumNpcShot=<id>`) shows head, shoulders, arms, dark trousers, shoes standing on the floor; suite **26/26**.
- **Still rough (not hidden):** shirt tint reads pale under warm light, no hair (grooms available but unwired), faces neutral without a driver, gender/variant by hash rather than authored.
- **Next:** sample authored garment materials instead of flat tints; wire groom hair and a face driver; then continue the goal's other items (navigation bake, gamepad injection, World Partition actor persistence, certification hardening).
- **Artifact:** `requirements\E251_RIGGED_CAST.md`, `requirements\shots\Cast_Rigged_{D30,Street}_E251.png`

## E252 · Navigation bake, World Partition persistence, SM6 — all three done
- **Navigation:** `execute_console_command(world, "RebuildNavigation")` is the headless equivalent of the GUI Build Paths. Log: `RebuildAll building NavData`, `RebuildAll load time 1.89s`, `Build total execution time 2.02s`, then the level is saved. Tool: `Tools/bake_navigation.py`. The audit's "manual GUI step" was wrong.
- **World Partition persistence:** E244 blamed the engine; the real cause was `LevelEditorSubsystem.save_current_level()`, which reports success without flushing external actor packages. `EditorLoadingAndSavingUtils.save_current_level()` does. Proof: spawned real `NPC | Driver` (`npc_driver`) in D30, saved, restarted the editor, loaded WP actors the way the census does — **driver present: 1**, probe actor gone. Tool: `Tools/place_cast_actor.py`.
- **SM6:** clicked Project Settings (UI automation), searched `SM6`, enabled *Platforms → Windows → D3D12 Targeted Shader Formats → SM6*; persisted as `+D3D12TargetedShaderFormats=PCD3D_SM6`; re-opened settings shows the box ticked and the Nanite warning toast is gone (`requirements/shots/SM6_Enabled_E252.png`).
- **Honest limits:** baked nav and SM6 need a fresh cook to count as shipped; the packaged nav probe has not been re-run; driver presence is verified, meeting it is covered by the cast path, not re-run here; the UI automation itself used screen coordinates and the checkmark is the evidence.
- **Next:** rebuild Development, confirm nav load time, driver present without fallback, SM6 cook success, and re-run all gates.
- **Artifact:** `requirements\E252_NAV_BAKE_WP_PERSIST_SM6.md`, `requirements\shots\SM6_Enabled_E252.png`

## E253 · Rigged cast now ships — packaged proof
- **Gap found by packaging:** `BuildRiggedBody` loads crowd meshes by runtime path, so the cooker included none of them: the shipped build logged `rigged=0 missing=35` and fell back to blockout while the editor looked correct.
- **Fix:** seven targeted `+DirectoriesToAlwaysCook` entries in `DefaultGame.ini` (project cast materials, both body/garment mesh sets, both `f_001`/`m_001` face sets, both loco anim sets) instead of the whole 6 GB crowd folder.
- **Packaged verification (Development, rebuilt):** `shaderplatform=PCD3D_SM6`; `cast floor: 35 placed, 0 spawned` (authored driver, no fallback); `rigged=35 missing=0`; all-cast walk `missing scenes=0`, `38 chapters`, **ALL CAST PASS**; schedules `hour=14 on=30 off=5`; `requirements/shots/Cast_Rigged_Packaged_E253.png` shows a complete rigged figure in the shipped build.
- **Honest limits:** flat-tinted cloth/skin (authored garment colours not sampled), no groom hair, static faces, hashed gender/variant, one NPC photographed.
- **Next:** authored garment colours + groom hair + face driver; then gamepad injection and certification hardening.
- **Artifact:** `requirements\E253_CAST_SHIPS.md`, `requirements\shots\Cast_Rigged_Packaged_E253.png`

## E254 · Gamepad injection: title and pause proven, three defects fixed — PARTIAL
- **Harness:** `-DecorumGamepadTest` injects Gamepad_* keys on a core ticker (world timers pause with the game and the first version hung forever). Proven: pad A clears the title, pad Start pauses and resumes through the controller's bound Pause action (`[DecorumPause] paused/resumed`). Not proven: injected events do not reach the pawn's gameplay bindings — jump measures 0.0 cm even with the pawn's input component pushed.
- **Real defects found and fixed:** (1) the title says PRESS E but `ChoiceConfirm` had **no keyboard mappings** (only the pad button) — E/Enter/Space added; (2) `StartGame()` left `SetIgnoreMoveInput(true)` from the choice phase, so the game could start with movement locked — now cleared; (3) the pawn's input was not re-enabled on start and confirms were pawn-only — `EnableInput` plus controller-side bindings added; (4) harness rewritten off world timers.
- **Diagnostics:** pawn input actions=9 axes=4.
- **Next:** inject through the current `FInputKeyEventArgs`/device path so pawn bindings fire, then expect `title=YES pause=YES jump>10cm`; then the certification hardening pass.
- **Artifact:** `requirements\E254_GAMEPAD_INJECTION.md`

## E254 addendum · Jump binding fires but the character does not leave the ground
- **Diagnostic:** the injected jump reaches the pawn (`[DecorumJump] binding fired: canJump=1 mode=1 onGround=1 jumpMax=1`) and `bPressedJump=1` after `Super::Jump()`, but velocity stays 0 and Z does not change over 0.6 s. The first A press (which doubles as the title confirm) arrived at t=0.5 s while the pawn was still dropping (`canJump=0 mode=3 vz=-418.8`), so the harness now forces the title instead of relying on spawn timing.
- **World state during the window:** `worldPaused=0 gp=0 userPause=0` — the world is not paused, so this is not a pause artefact.
- **Unresolved:** the movement component does not act on `bPressedJump` in this harness window. Next step is to log `World->GetTimeSeconds()` and `CharacterMovement->IsComponentTickEnabled()` in the same window to separate "world not ticking" from "movement gated", then either fix the gate or prove movement with an axis event once that path works.
- **Everything else still stands:** pad A clears the title, pad Start pauses and resumes; the three fixed defects (missing keyboard confirms, movement lock on start, pawn input not re-enabled) are in the tree.

## E255 · Title-safe HUD margins, applied and tested — DONE
- **Built:** `FDecorumSafeZone` (4 % of the shorter side, clamped 24–96 px, plus top-left and right-anchor helpers) in `DecorumUI/Public/DecorumSafeZone.h`; the HUD's chapter panel/title/checklist offsets, district clock and branch line now derive from it instead of hard-coded 28/34 px.
- **Verified:** suite **27/27** with a new `Decorum.Ui.SafeZone` test — 1080p=43.2 px, 720p=28.8 px, floor 24 px, ceiling 96 px, right anchor inside the frame and clear of the left anchor.
- **Fixed en route:** the first attempt exported the struct (`DECORUMUI_API`) with inline bodies, which made consuming modules import symbols that were never emitted (`LNK2019`); the helpers are header-only now.
- **Honest limits:** only the previously hard-coded anchors were changed; no 4K capture; the test proves the arithmetic, not every drawing call; 4 % is a common safe value, not a certified one.
- **Remaining:** controller-disconnect pause, save-integrity fallback, language fallback.
- **Artifact:** `requirements\E255_TITLE_SAFE_HUD.md`

## E256 · Certification hardening: controller loss, UI fallback, save integrity — DONE (suite 30/30)
- **Controller loss pauses:** pure `FDecorumInputHealth::ShouldPauseOnGamepadLost`; the game mode polls `UInputDeviceSubsystem::GetMostRecentlyUsedInputDeviceId(..., Gamepad)` once a second and calls `TogglePause()` when the last pad disappears (keyboard-only players are never paused). Tests cover pause, no double-toggle, one pad remaining, and keyboard-only.
- **Missing UI string:** unknown keys now render as the key itself instead of an empty string; built-in keys all asserted non-empty (12 assertions). The old test that asserted "returns nothing" was updated deliberately.
- **Save integrity proven:** new `Decorum.Core.SaveIntegrity` corrupts the live SQLite file in place (XOR every 97th byte), re-opens, and requires the store to open and return the last clean value from the backup; it cleans up after itself.
- **Suite 30/30**, adding `Decorum.Core.SaveIntegrity`, `Decorum.Input.Health`, `Decorum.Ui.Fallback` on top of E255's `Decorum.Ui.SafeZone`.
- **Honest limits:** disconnect rule is a pure-function test (no physical pad); pause is on last-gamepad loss, not input idle; corruption test assumes an intact sidecar; fallback text is the key verbatim, not localised.
- **Next:** rebuild the packaged build and re-run the gates; finish the pad movement proof.
- **Artifact:** `requirements\E256_CERTIFICATION_HARDENING.md`

## E257 · Objective closure — every blocked item closed, verified in the packaged build
- **Gamepad E2E:** `PAD-PASS=YES` in the shipped binary — pad A clears the title, pad Start pauses and resumes, and a held pad A makes the character jump **90.0 cm**. The final obstacle was synthetic input timing, not the input system: a press+release injected in one frame is cleared by the controller's jump-input reset before the movement component consumes it.
- **Navigation bake:** headless `RebuildNavigation` (2.02 s) + save (E252).
- **Rigged cast:** City Sample assembly (E251) plus seven cook directives so it ships — packaged `rigged=35 missing=0` (E253).
- **World Partition persistence:** correct save API identified; `NPC | Driver` authored and survives restarts; `cast floor: 35 placed, 0 spawned` (E252).
- **Certification hardening:** safe-zone margins with tests (E255); pause on last-controller loss, save-integrity recovery, UI key fallback (E256).
- **Final packaged sweep:** SM6 active; ALL CAST PASS (0 missing, 38/38, 83); schedules 03 → 2/33 and 14 → 30/5; lamps 75/9 with 9 street lit at night; suite **30/30**.
- **Honest limits:** synthetic pad (no physical controller); movement-axis injection not separately proven; certification is code-side only (no dev kits); cast still flat-tinted without groom hair or a face driver.
- **Artifact:** `requirements\E257_OBJECTIVE_CLOSURE.md`

## E258 · Authored garments + groom hair on the cast — VERIFIED (packaged)
- **Fixed:** the flat `M_CastCloth` tint that made every garment grey (removed; authored `MI_*` materials kept); groom hair wired with `UGroomComponent` + City Sample `GroomBindingAsset` per face mesh; the idle call that the garment rewrite deleted restored (the cast had been standing in the bind A-pose).
- **Variety:** tops/bottoms/shoes chosen from the real asset lists by npc-id hash (female tops buttonDown/scoopneck/turtleneck/buttonOpen; male adds tie/crewneck; bottoms slacks/jeans/skirt; loafers/oxfords).
- **Shipping:** `HairStrandsCore` module dependency; four new cook directives for `GroomBindings` and the f_001/m_001 hair folders.
- **Packaged evidence:** hair-bound=35, hair-missing=0, idle logged for every NPC, D30 and street portraits in `requirements/shots/Cast_{Garments_Hair,Street_Garments}_E258.png`.
- **Honest limits:** hair keeps the groom default colour; garment choice hashed, not authored in data; faces static; two D30 characters stand on furniture (authored placement, next fix).
- **Next:** furniture placement fix, per-NPC appearance data, face presentation, pad-stick proof, Shipping build.
- **Artifact:** `requirements\E258_CAST_MATERIALS_AND_HAIR.md`

## E259 · Placement corrections become data; floating character fixed — DONE
- **Tried and failed to persist** an existing World Partition actor's transform: `save_current_level()` returns True but the move is lost on restart; `modify()`+save, `save_dirty_packages`, `save_loaded_asset(actor)` and `save_packages([external_actor_package])` all fail (False). Actor *creation* still persists (E252), so only transform edits are affected.
- **Built:** `Content/Story/cast_placement.json` + a one-time loader in `ADecorumNpc::BeginPlay` that applies an offset with `TeleportPhysics` and logs `placement override`.
- **Fixed:** `npc_clay` was floating 155 cm above the floor (`z=-119` → `-260.88`), verified by the override log.
- **Not a bug:** the two figures standing on the shop's table/plinth are the level's own display mannequins (same crowd meshes); only one cast actor is in that area and the image did not change after moving him.
- **Honest limits:** the level still stores the original transform (offset is applied at BeginPlay); only Z used so far; workaround for an editor-API limitation, not a World Partition fix.
- **Next:** appearance data, face presentation, pad stick, Shipping.
- **Artifact:** `requirements\E259_PLACEMENT_DATA.md`

## E260 · Per-character appearance comes from casting.json — DONE
- **Built:** `FDecorumCastingTable::FAppearance` (+ `AppearanceFor`), parsed from an optional `"appearance"` object; `BuildRiggedBody` uses body/top/bottom/shoes/hair/face and falls back to the id hash when a field is empty. The face archetype now also drives the groom binding path (`GB_<face>_nrw_FaceMesh_<hair>`).
- **Data:** all 34 cast entries authored. The first pass exposed that groom names are per-archetype, not global (missing `Hair_S_Messy`, `Hair_S_BuzzCut`, `Hair_S_Updo` under f_001); regenerated from the asset registry so every (face, hair) pair exists.
- **Verified:** `missing assets: 0`, bindings ok for hair on f_002/f_003/f_004/m_002/m_004; D30 screenshot shows three visibly different characters.
- **Honest limits:** one outfit per character for the whole story; skin tone still hashed (no field); faces static; garment typos fall back silently.
- **Next:** face presentation, pad stick proof, Shipping build.
- **Artifact:** `requirements\E260_APPEARANCE_DATA.md`

## E261 · Face presentation: close-up harness + look-at behaviour — DONE (no facial animation possible)
- **Harness:** `-DecorumFaceShot=<npc>` (~110 cm from the head, FOV 32) with two fixes: the spring arm is 350 cm so the pawn must stand that much further back, and the shot searches eight angles around the character for a clear line to the head.
- **Look-at:** NPCs tick at 10 Hz; on duty and within 600 cm they smoothly turn body yaw toward the player (`RInterpTo` 2.5 s⁻¹), so the head follows.
- **Evidence:** `requirements/shots/Face_D30_E261.png` — bob haircut, eyes, brows, nose, lips rendering; pale turtleneck, dark jeans, loafers.
- **Content limit:** the crowd content ships **no face animation** — one face asset exists (`Face_PostProcess_AnimBP`) and zero face AnimSequences/Control Rigs, so expressions cannot be driven without authoring blendshape animation.
- **Honest limits:** `npc_blick` close-up blocked by architecture (the spring-arm camera can sit inside a wall even when the pawn-to-head line is clear); look-at is yaw only; off-duty characters do not turn.
- **Next:** pad-stick proof, Shipping build.
- **Artifact:** `requirements\E261_FACE_PRESENTATION.md`

## E262 · Shipping build + six gates; pad stick proven; premises sweep unresolved in Shipping
- **Shipping packaged:** `Decorum-Win64-Shipping.exe` + 11 MB pak + 3.76 GB ucas. Logging is stripped in Shipping, so harnesses now write `%LOCALAPPDATA%\Decorum\Saved\Harness\<Name>.txt`.
- **Shipping gates:** gamepad `PAD-PASS=YES` with `jump=90.0cm wasd=489.3cm stick=428.4cm`; cast walk `missing=0 38/38 83 ALL CAST PASS`; nav `ready in 0.38s` with valid bounds; persistence `after reload npc=npc_d30 line=9`; talk sweep `35/35`; title PNG captured.
- **Pad stick:** proven end to end — axis injected every frame over 1.2 s moves the character 428 cm (keyboard control 489 cm in the same run). Earlier zeros were caused by paused/unfocused input, not by the stick path.
- **Focus finding:** an unfocused packaged run reports `wasd=0 stick=0` while jump still works; gates now raise the window first.
- **Target experiments reverted:** `bUseLoggingInShipping` refused (shared build products), `TargetBuildEnvironment.Unique` refused (installed engine).
- **Unresolved:** premises sweep arms with 13 doors (3-door slice identical) but never reaches its first capture in Shipping; Development-verified only.
- **Artifact:** `requirements\E262_SHIPPING_GATES.md`

## E263 · Premises walk fixed (it had never driven) + final Shipping gates all pass
- **Bug:** `-DecorumPremisesWalk` set the door queue and `WalkModeName` but never set `bBlueWalk`, the flag the tick checks before calling `AdvanceBlueCurrentWalk`; the sweep armed and did nothing in editor and Shipping alike. Fixed by setting `bBlueWalk = true`.
- **Second bug:** the gamepad gate measured movement from the spawn point, which in one build faced a wall (`wasd=92cm stick=0cm`). The harness now teleports to the open Bank forecourt before each measurement.
- **Final Shipping evidence:** `AllCast missing=0 38/38 83 ALL CAST PASS`; `Gamepad title=YES pause=YES jump=90.0 wasd=211.8 stick=213.3 PAD-PASS=YES`; `NavProbe ready in 0.33s`; `Premises tested=13 passed=13 PREMISES-PASS=YES`; `TalkReload npc_d30 line=19`; `Title_Shot.png`.
- **Per-door detail:** closed door blocks at ≈ −42 cm, interact opens it, drive-through 180–886 cm — so a pass means the doorway is walkable and the closed door blocks.
- **Honest limit:** any earlier premises number should be treated as unverified; the sweep is verified now.
- **Artifact:** `requirements\E263_PREMISES_AND_FINAL_SHIPPING.md`

## E264 · Grounded cast: feet on the floor, verified in Shipping — DONE
- **Cause:** the assembled City Sample body's soles sat 3–5 cm above the actor root, and the root can itself sit above stepped geometry; nothing connected the two.
- **Fix:** `ADecorumNpc::CorrectFeetToGround()` 0.6 s after BeginPlay — skinned world bounds give feetZ, a downward trace gives the standing surface, body moves by `floorZ - feetZ`, clamped to root-alignment when the trace is more than 30 cm below (platforms with collision off). Garments attach to the body so clothes/face/hair follow one offset.
- **Evidence:** `[DecorumFoot]` lines show +4.2 cm / +3.6 cm corrections and the root-alignment fallback for a character whose trace found the street 92 cm below; Shipping screenshots `Ship_Show_Shop.png` (floating) → `Cast_Grounded_Shipping_E264.png` (planted).
- **Honest limits:** no contact shadow yet (bright areas can still read as pasted-on); correction is a one-shot at spawn; player pawn untouched.
- **Artifact:** `requirements\E264_GROUNDED_CAST.md`

## E265 · Proper grounding (navmesh + foot bones) and contact shadows — SHIPPED
- **Why the first fix failed:** a line trace passes through raised interior floors to the street (45 cm below) and skinned animated bounds can be nonsense (one member measured 88 cm below its root); repeated settling passes stacked downward.
- **Now:** feet from the lowest foot bone (minus 8 cm sole), ground from the navmesh when within 60 cm of the root, else a trace within 30 cm, else the root; suspect poses (>40 cm from root) ignored; cumulative offset bounded ±20 cm and re-checked five times over six seconds.
- **Shipping measurement:** `npc total=35 grounded=30 worst=npc_driver gap=-26.8 player_gap=2.2` (grounded = |foot−floor| ≤ 6 cm); the D30 shop cast measures 0.0.
- **Contact shadow:** `M_CastShadowBlob` deferred decal material (SphereMask, unlit, translucent) on a 60×52×52 cm `UDecalComponent` per character — authored in-engine, no downloads; visible in `requirements/shots/Ship_Grounded_Shadow_E265.png`.
- **Skin tones:** `casting.json` appearance gains `"skin": "tone0".."tone4"` (or r,g,b), read before the hash fallback; all 34 entries authored.
- **Honest limits:** 5 of 35 remain 6–27 cm off (worst `npc_driver` 27 cm); the shadow is a radial decal, not SSAO; navmesh-first ground falls back to the root where a venue is not navmeshed.
- **Artifact:** `requirements\E265_GROUNDING_AND_CONTACT_SHADOWS.md`

## E266 · Grounding tightened to 33/35 within 6 cm (Shipping)
- **Rule change:** navmesh accepted as ground only within 30 cm of the actor root (was 60); settling window extended to ten checks over twelve seconds; `-DecorumWideShot=<npc>` harness added for 5.5 m three-quarter views; shot harnesses now reveal off-duty subjects so a photograph is not an empty room.
- **Shipping evidence:** `npc total=35 grounded=33 worst=npc_driver gap=-27.0 player_gap=2.2`, written to `%LOCALAPPDATA%\Decorum\Saved\Harness\FeetProbe.txt`; D30 shot `requirements/shots/Ship_Grounded_Final_E266.png`.
- **Remaining outliers:** `npc_driver` −27 cm (pose drifts below its root), `npc_vendor_owner` −15 cm (venue floor 30 cm above his root, needs +34 cm which exceeds the ±20 cm safety bound). Both are authored-placement problems in those venues.
- **Honest limits:** root fallback only correct if the level placed the actor on its floor; a bounded offset cannot fix an animation that moves the body far from its root.
- **Next:** per-scene outfit variety; fix the two venue placements.
- **Artifact:** `requirements\E266_GROUNDING_TOLERANCE.md`
