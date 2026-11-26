# E30 — Full automation regression gate — **10/10 GREEN**

**Status: PASS** — every automation test in the project passes in one run.

## The run
```
UnrealEditor-Cmd.exe Decorum.uproject -unattended -NullRHI -nosound -NoSplash -log -stdout \
  -ExecCmds="Automation RunTests Decorum;Quit" -TestExit="Automation Test Queue Empty"

Found 10 automation tests based on 'Decorum'
**** TEST COMPLETE. EXIT CODE: 0 ****
```

| # | Test | Path | Result |
|---|---|---|---|
| 1 | SaveStore | `Decorum.Core.SaveStore` | ✅ |
| 2 | PurchaseItems | `Decorum.Economy.PurchaseItems` | ✅ |
| 3 | DoorAccess | `Decorum.Interaction.DoorAccess` | ✅ |
| 4 | InteractVerb | `Decorum.Interaction.InteractVerb` | ✅ |
| 5 | SceneChain | `Decorum.Narrative.SceneChain` | ✅ |
| 6 | DialogueLines | `Decorum.Npc.DialogueLines` | ✅ |
| 7 | SpawnAndRig | `Decorum.Player.SpawnAndRig` | ✅ |
| 8 | CountCorrection | `Decorum.Receiving.CountCorrection` | ✅ |
| 9 | ManifestSign | `Decorum.Receiving.ManifestSign` | ✅ |
| 10 | PlayerStateRoundTrip | `Decorum.Save.PlayerStateRoundTrip` | ✅ |

## Why this matters
Every mechanic claimed in the session has an automated proof that runs in isolation:
save-store atomicity · economy purchases · door access rules · the interaction verb ·
scene-chain ordering · dialogue advancement · player spawn/rig · count correction ·
manifest signing · player-state persistence.

The command above is the regression gate for every future change in this project: run it, and any regression shows up as a named failure.
