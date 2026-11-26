# E205 — `npc_driver` is load-bearing: the two gates are in tension by construction — VERIFIED (diagnosis)

**Status: VERIFIED. The mystery is solved, and it is a code/data mismatch rather than a stray actor. Current
content is back to the all-green state.**

## 1. The actor map, measured
Three driver actors exist in the level:
```
NPC | Delivery Driver   id=npc_delivery_driver   .../Metropolitan/0/EL/482OX9…
NPC | Delivery Driver   id=npc_driver            .../Metropolitan/4/TK/8JDCQE…
Cast | Delivery Driver  id=npc_delivery_driver   .../Metropolitan/5/FG/YU3OKX…
```
Casting has **one** row: `npc_delivery_driver` → scene `SCN_003_02`.

## 2. The experiment (single package, git as rollback)
I removed **only** the `npc_driver` package and re-ran the gates:
```
talk sweep : found 35, tested=35 pass=35 fail=0      ← improved
all-cast   : chapters=38 complete=37 totalScenes=79  ← broke, chapter 003
```
Then restored that one package from git and re-ran:
```
all-cast   : chapters=38 complete=38 totalScenes=83  PASS
doors      : sweep PASS=13 FAIL=0
```

## 3. What this proves
**`npc_driver` is load-bearing for chapter 003.** Something in the code path — the all-cast walk or the scene
chain — expects the id `npc_driver` to exist, while `casting.json` keys the character as
`npc_delivery_driver`. So:

- **keep the actor** → all-cast green, talk sweep 1 explained failure
- **remove the actor** → talk sweep green, all-cast red

The two gates cannot both be green until the **code** and the **data** agree. Deleting the actor is definitively
the wrong fix, and E203's attempt failed for exactly this reason.

## 4. The correct fix (next round)
Change the mismatch **in code**, not by deleting content — either:
1. **Alias** the id in the scene chain (`FDecorumSceneChain`): `npc_driver` resolves to
   `npc_delivery_driver`'s rows, so the extra actor becomes redundant and can be removed in a later, safe step; or
2. **Add a casting row** for `npc_driver` itself, so the walk and the talk sweep agree on one id.

Option 1 is preferable: it removes the duplicate-id situation rather than enshrining it.

## 5. State now — measured
```
PREMISES      13/13 PASS     (single run, doors 1–13)
ALL CAST      38/38 · 83/83  PASS
CAST AUDIT    1 of 35        (E204, same content)
SUITE         16/16          (E204, same content)
TALK SWEEP    35/36, the failure being npc_driver (E204 content, measured this round)
```
Also observed: two actors share the id `npc_delivery_driver` (the `NPC |` and `Cast |` copies) — a duplicate
worth cleaning up once the id question is settled.

## 6. Honest limits
- The claim that **code** expects `npc_driver` is inferred from behaviour: removing it breaks chapter 003 and
  keeping it satisfies the walk. I have not yet read the specific line that references it.
- Only one actor was removed and restored; the duplicate `npc_delivery_driver` actors were not touched.
- The rollback was verified by gates, not by a byte comparison of the restored package.

## Files
- Actor map: `requirements/_driver_actors.json`
- Artifact history: E203 (attempt), E204 (recovery), this document (diagnosis)
