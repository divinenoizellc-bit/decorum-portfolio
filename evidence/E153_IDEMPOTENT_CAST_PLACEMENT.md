# E153 — The duplication trap fixed at its source — VERIFIED by double-run

**Status: VERIFIED. Five hand-placement tools are now idempotent; running each twice leaves exactly one actor.**

## 1. The trap, stated properly
The hand-placed cast tools (`place_gee`, `place_corey`, `place_brewer`, `place_preme`, `place_sponsor`) had **no removal step at all**. Every run spawned another NPC:
```
[CastDupes]  Ember Court | Corey x3 · Brewer x3 · Preme x3 · Soundwell | Sponsor rep x2
```
The obvious fix — delete first — does not work, because `destroy_actor` removes the loaded instance but **not the World Partition external-actor package**, so the descriptor survives and the next run doubles it anyway (E143 props, E148 table cast, E152 hand cast — four rounds of the same wall).

## 2. The fix: find-or-move, never spawn twice
`Tools/wp_place.py` exposes `place_npc(label, loc, yaw, tags, npc_id, display_name, folder)`:
- if an actor with that **label already exists**, load it by guid and **move/rotate it** — no new actor;
- if the descriptor exists but the actor will not load, it returns `failed` and **refuses to spawn**, so a load problem cannot silently duplicate;
- only when no descriptor exists does it spawn once.

## 3. Verification: run each tool twice, count the labels
```
place_brewer.py      pass1 errors=0 · pass2 errors=0
place_corey.py       pass1 errors=0 · pass2 errors=0
place_preme.py       pass1 errors=0 · pass2 errors=0
place_sponsor.py     pass1 errors=0 · pass2 errors=0
place_gee.py         pass1 errors=0 · pass2 errors=0

counts after the double runs (expected 1 each):
  Ember Court | Brewer       -> 1
  Ember Court | Corey        -> 1
  Ember Court | Preme        -> 1
  Soundwell | Sponsor rep    -> 1
  Soundwell | Gee            -> 1
```
Ten tool executions produced zero new copies.

## 4. A bug I introduced and fixed on the way
The first conversion was done with a PowerShell single-quoted replacement containing `\r\n`, which wrote **literal backslash sequences** into the Python files:
```
SyntaxError: unexpected character after line continuation character
```
All five tools failed three times each before I noticed. Fixed by rewriting the escapes as real CRLF, then re-running the double-run test cleanly. The failed runs placed nothing, so no duplicates were created by the mistake.

## 5. Shipped build
```
CAST EXPORT   35 entries (cast=22, named=9, npc=4)
CAST AUDIT    tested=35 buried=7
PREMISES SWEEP 13/13 PASS
ALL CAST      38/38 chapters · 83/83 scenes · PASS
SUITE         16/16
```

## 6. What is still not idempotent
- `place_d30_npcs.py`, `place_soundwell_cast.py`, `place_ember_cast2.py` are multi-NPC table tools and were **not converted** — they still rely on `destrodefender_actor` plus post-hoc dedupe. They should get the same treatment next.
- `place_casting.py` still removes by `destroy_actor` and depends on `cleanup_cast.py` package deletion before each run. It works, but it is a two-step ritual that a caller can forget.

## Files
- `Tools/wp_place.py` — find-or-move placement
- `Tools/place_brewer.py`, `place_corey.py`, `place_preme.py`, `place_sponsor.py`, `place_gee.py`
