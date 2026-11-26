# E54 — Objective checklist HUD + a restore bug caught by it — VERIFIED

**Status: VERIFIED.** The HUD now shows the player their objectives, driven by durable game state — and building it exposed a real durability bug.

## 1. The checklist
Six beats for chapter 003, drawn under the chapter marker with `[x]`/`[ ]` and green/grey colour:

| Beat | Source of truth |
|---|---|
| Count the shipment | journal command `…:recount:` (or a signature) |
| Sign the manifest | journal command `…:sign:` |
| Meet the delivery driver | narrative `SCN_003_03` done |
| Talk to Stone | narrative `SCN_003_04` done |
| Talk to D30 | narrative `SCN_003_05` done |
| Buy the keys | economy `HasItem("dunley_keys")` |

State comes from the **save journal**, not from actor flags, so the checklist is identical in a fresh session as after a reload.

## 2. Bug caught: the desk only restored inside the harness
`ADecorumReceivingStation::RestoreSigned()` was previously called **only by the walkthrough** (`DecorumGameMode.cpp:1148`). A player who signed the manifest and reloaded would find the desk unsigned — the checklist exposed it immediately.

**Fix:** the station now restores its own durable state in `BeginPlay` by querying `recv:<id>:sign:<n>` / `recv:<id>:recount:<n>`:
```
[DecorumRestore] station=D30_Receiving_Desk signature=1 recount=1 (spawn restore)
[Decorum] Receiving manifest at D30_Receiving_Desk restored as signed.
```
(Important: the old walkthrough path did check the store before calling RestoreSigned, so prior reload evidence was not a false pass — but the restore never happened in normal play.)

## 3. A false alarm I had to correct
At full-frame scale the "Sign the manifest" row looked unchecked and I nearly reported a bug. Cropping the region at 3× proved **all six rows are checked**. Lesson recorded: verify small UI text at native resolution before calling a defect.

## 4. Proof
`requirements/shots/HUD_checklist_all.png` and the 3× crop `HUD_checklist_crop.png` showing all six `[x]` rows under "CHAPTER 003 — YOUR NAME ON IT".

## 5. Gates
```
SUITE   12/12 · EXIT CODE 0
SLICE   RECEIVING PASS · NPC PASS ×4 · PURCHASE PASS
SWEEP   Bank R007 · Cafe R004 · Station R007 · Workshop R007 → PASS ×4
```

## 6. Remaining
- Checklist is hard-coded to the chapter-003 beats; it should be data-driven from the screenplay JSON.
- No quest log / waypoint markers.
- No "next objective" highlight.

## Files
- `Source/Decorum/Private/DecorumHud.cpp` — checklist drawing
- `Source/Decorum/Public/DecorumReceivingStation.h`, `Private/DecorumReceivingStation.cpp` — spawn restore
- Shots: `HUD_checklist_all.png`, `HUD_checklist_crop.png`
