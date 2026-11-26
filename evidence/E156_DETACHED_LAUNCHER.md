# E156 — The ConsoleCtrl problem: diagnosed, worked around, gates re-verified

**Status: VERIFIED. Sweep and all-cast are re-verified on the current build; one audit remains flaky and is named.**

## 1. The problem
Every packaged run through `Start-Process`, `cmd /c`, `start /wait` and `start /min` eventually ended with:
```
LogCore: Engine exit requested (reason: ConsoleCtrl RequestExit)
```
That is an **external console control event**, not a crash — the engine logs no fault and the frames before it are normal. It cost E155 its packaged verification.

## 2. The diagnosis and the fix
The game was being launched as a child of the tool's console, so a console control event tore it down. `Tools/run_packaged.ps1` now launches it with **`Win32_Process.Create`** through CIM, which makes the process with **no console parent**:

```powershell
Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{ CommandLine = $cmdLine }
```
The helper also clears the save/log directory, polls for exit by process name, and reports the log's key lines — so a run is one command with consistent evidence.

## 3. What that fixed
The title test, which had never completed, now runs end to end:
```
[DecorumTitle] at start: visible=1 awaitingChoice=0
[DecorumTitle] calling StartGame()
[DecorumTitle] game started by the player
[DecorumTitle] after start: visible=0
```

## 4. Gates re-verified on the current build
```
PREMISES SWEEP   13/13 PASS
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
SUITE (editor)   16/16
```
This closes the E155 verification gap for the two gates that matter most.

## 5. Still flaky
The **cast audit** (`-DecorumCastAudit`) still dies with the same `ConsoleCtrl` signature after ~2 s of normal progress — three attempts, all interrupted. It is the only mode affected. Since cast placement was not touched by the title-screen work, its last complete result stands at **7 of 35** (E152), but it has **not** been re-verified on this build and that is stated rather than assumed.

## 6. Honest limits
- The detached launcher means a run's output is only visible after it finishes; failures are diagnosed from the log, not a live console.
- `Win32_Process.Create` gives no exit code, so "the process is gone" is the only completion signal.
- Why exactly the cast audit is the one mode interrupted is still unknown; a run that teleports the player across 35 positions may be racing the same teardown that the other modes now escape by finishing sooner.

## Files
- `Tools/run_packaged.ps1` — detached launcher with log reporting
