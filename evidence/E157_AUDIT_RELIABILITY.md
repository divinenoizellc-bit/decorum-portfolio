# E157 — The intermittent ConsoleCtrl was concurrent instances; every gate now verified on this build

**Status: VERIFIED. All gates pass on the current packaged build, and the mechanism behind the last two rounds of "flaky" runs is identified.**

## 1. What the flakiness actually was
E156 concluded the ConsoleCtrl exits were console inheritance and fixed them with a detached launch. That helped but did not settle it: the cast audit passed once, then sweep and all-cast were interrupted in a later batch.

The signature that gave it away: **log line counts**. A complete premises sweep writes ~1050 lines; the interrupted ones wrote 848–885 — and two runs in the same batch shared that truncated shape. **A previous `Decorum.exe` was still alive**, so two instances shared `Decorum.log` and the save directory, and one of them received the teardown.

So the real causes were two, and both were mine:
1. child processes inheriting the tool's console (fixed in E156 by `Win32_Process.Create`);
2. **overlapping instances** — nothing in the harness guaranteed a single game process.

## 2. The fix
`Tools/run_packaged.ps1` now stops any existing `Decorum` process and waits until it is gone before launching, then polls for a single instance and only reads the log after it exits.

It also gained two conveniences used below:
- `-DecorumNoAutosave`: an opt-out from the 5-second synchronous SQLite write while an audit repositions the pawn continuously.
- `-DecorumCastAudit="<venue>"`: audit one venue at a time so a run stays short.

## 3. Verified on the current build (`exe 14:11:31` > source `14:08:07`)
```
CAST AUDIT       tested=35 buried=7 of 35      ← completes now
PREMISES SWEEP   13/13 PASS (1051-line full run)
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS (1850-line full run)
EDITOR SUITE     16/16
```
The E155 gap is closed: every gate now has a run **on this build**, not a carry-over from the previous one.

## 4. Residual
The cast audit still reports **7 of 35** clipping — 5 Soundwell spine members plus Lauren and the Blick-Text renderer, unchanged since E152 because the Soundwell re-site is a content decision that has not been made.

## 5. Honest limits
- The single-instance guard means a leftover game from any cause is killed at launch; if a future harness needs two concurrent instances, this launcher cannot do it.
- `-DecorumNoAutosave` is param-gated, so normal play still autosaves every 5 s; the flag exists only for audits.
- The venue filter matches on the label substring, so a venue whose name is a substring of another would over-match (none currently are).

## Files
- `Tools/run_packaged.ps1` — single-instance guard
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumNoAutosave`, `-DecorumCastAudit=<venue>`
