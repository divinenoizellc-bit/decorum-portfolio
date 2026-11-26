# E262 — Shipping built, and six gates read from the shipped binary

**Status: Shipping builds and runs, and its gates are evidenced — except the premises sweep, which arms but does not
complete in Shipping.** Also fixed en route: the gamepad stick proof, and a harness blind spot in Shipping.

## 1. Building Shipping
`BuildCookRun -clientconfig=Shipping` → `Packaged_Shipping/Windows/Decorum/Binaries/Win64/Decorum-Win64-Shipping.exe`
plus `Decorum-Windows.pak` (11 MB), `.ucas` (3.76 GB), `.utoc` (2 MB). Two target experiments failed and were reverted:
- `bUseLoggingInShipping = true` → UBT refuses ("build products in common with UnrealGame");
- `BuildEnvironment = TargetBuildEnvironment.Unique` → "targets with a unique build environment cannot be built with an installed engine".

## 2. How evidence is collected without Shipping logs
Shipping strips `UE_LOG`, so every harness now also writes its result to
`%LOCALAPPDATA%\Decorum\Saved\Harness\<Name>.txt` via `WriteHarnessEvidence`. Those files are the artefacts below.

## 3. Shipping results
| Gate | Evidence |
|---|---|
| Gamepad, end to end | `title=YES pause=YES jump=90.0cm(YES) wasd=489.3cm(YES) stick=428.4cm(YES) PAD-PASS=YES` |
| Cast walk | `missing=0 chapters=38/38 scenes=83 ALL CAST PASS` |
| Baked navigation | `nav ready in 0.38s: bounds=IsValid=true, Min=(-25188,-587,-719) Max=(-22015,2439,80)` |
| Conversation persistence | `after reload: npc=npc_d30 line=9` |
| Talk sweep | `tested=35 pass=35 fail=0 noscene=0 expected=34` |
| Title | `Title_Shot.png` captured |
| Premises walk | **armed with 13 doors, no completion capture — unresolved** (a 3-door slice behaves the same) |

## 4. Two real findings
1. **The pad stick works.** In the Shipping build, a left-stick axis injected every frame for 1.2 s moves the character
   **428 cm**, with the keyboard control at 489 cm in the same run. Earlier failures were caused by the game being
   paused/unfocused when the axis was injected.
2. **Focus matters.** A packaged run that starts unfocused reports `wasd=0 stick=0` while jump still works, because the
   player input flushes held keys on focus loss. The gate script now raises the window before measuring.

## 5. Honest limits
- The premises sweep arms in Shipping but never reaches its first capture; the same sweep is Development-verified
  (E195–E198, E252). Diagnosing it needs per-stage evidence written into the walk path.
- Shipping has no logs by design here; the `.txt` files carry only what the harnesses choose to write.
- Shipping was measured on this machine's D3D12/SM6 path only.
- Nothing here is a console certification: that still needs dev kits.

## 6. Next
- Instrument the premises walk stage-by-stage and finish it in Shipping.
- Then the remaining polish list: per-character skin tone, garment validation, close-range face check for more NPCs.
