# E169 — Dressing made idempotent (verified); the sign still does not show — PARTIAL

**Status: PARTIAL. The duplicate bug is fixed and proven. The lettered fascia is not visible, and the final gate re-run was truncated.**

## 1. The duplicate bug, closed
The dressing tool used `destroy_actor` for cleanup, which cannot remove an unloaded World Partition actor, so every re-run doubled the pieces (E168 found 11 for 4). It now **asks the descriptor table** whether each labelled piece exists and skips it — the same find-or-skip rule the cast tools use.

Proof, running the tool twice in a row:
```
pass1  placed=4 skipped=4
pass2  placed=0 skipped=8      ← idempotent
```
A purge then a single run produced **exactly 8 actors**: 4 pieces, 3 lights, 1 sign text.

## 2. The lettered fascia — not working
A `TextRenderActor` was added for "SOUNDWELL". Two attempts:
1. first sign faced into the shop (yaw + 180) — invisible from the street;
2. sign repositioned to face the street at `y = -half_d − 46`, `z = floor + 292`.

Still **not visible** in `SoundwellSign_v2_E169.png`. The likely cause is that `z = floor + 292` places it **inside the sign band box**, which spans roughly 245–315 cm, so the text is buried in the fascia rather than standing proud of it. The sign should sit in front of the band's outer face, not at its centre.

An intermediate attempt failed with `module 'unreal' has no attribute 'HorizontalTextAligment'` — my enum spelling — and that failure aborted the rest of the update path; it is now split into individually guarded setters.

## 3. Verification state
```
SUITE (editor, this build)   16/16
PREMISES SWEEP               NOT VERIFIED on this build
ALL-CAST                     NOT VERIFIED on this build
CAST AUDIT                   NOT VERIFIED on this build
```
Three attempts to run the packaged gates ended after ~850–860 log lines with no summary — the same truncation seen in E155/E156, now recurring. The last green gates are **E168's build**: sweep 13/13, all-cast 38/38 · 83/83, cast audit 1/35.

This round's content changes are a non-colliding text actor and repositioned lights, so a doorway regression is unlikely — but unlikely is not verified, and the sweep is exactly the check that catches it.

## 4. Honest limits
- The fascia is still **blank**; the shop is lit but unnamed.
- No packaged gate has been re-run successfully since the sign was added.
- The truncation cause is unresolved (the single-instance guard from E157 is in place, so something else is ending the process early).
- The idempotency proof covers this tool only; other dressing tools still use destroy-based cleanup.

## Files
- `Tools/dress_soundwell_frontage.py` — find-or-skip, guarded setters, street-facing sign
- `requirements/shots/SoundwellSign_v2_E169.png`
