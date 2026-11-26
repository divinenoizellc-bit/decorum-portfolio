# E237 — M3 milestone summary: what is built, what is proven, what is not

**Status: M3's named systems are built and each has evidence. This document records the state honestly, including
what a fourth milestone's content can and cannot rely on.**

## 1. Systems, in the order they were built

| system | evidence | state |
|---|---|---|
| **Vehicles** — own → enter → drive → steer → exit → repeat after reload | E218 (695.3 cm), E219 (input path + persistence), E220 (98.7° steering, screenshot) | **drivable, kinematic**. Chaos path broken and deferred |
| **District clock** — day/minute, business hours, persistence | E222 (arithmetic gate, runtime, restart) | **live and visible** (E223 HUD, screenshot) |
| **Business hours gate** — vendor refuses when shut | E224 | **works**, refusal is reasoned |
| **Refusal reasons** — closed / invite / funds, with the `E` affordance kept | E225–E229 | **works**, wording proven by test |
| **Loans** — borrow, repay, 2%/day interest, overdue ×2, restart-safe | E231, E232, E233, E234 | **works**, two persistence bugs found and fixed |
| **Branching** — durable choice + a consumer line on the HUD | E235, E236, E237 | **mechanism + one line**; a real financed purchase now produces it |
| **Interaction selection** — doors rank below counters/characters | E226, E227 | **works**, rank rule is a suite gate |

Suite: **24 tests, all passing**. M2 slice: green in every round where it was re-run.

## 2. The financed purchase, end to end — the last link closed this round
```
[DecorumFinanced] invite recorded=1 money=500
[DecorumFinanced] borrowed=1 loan=2000 money=2500
[DecorumNarrative] branch keys_purchase resolved as keys_financed
[DecorumFinanced] bought=1 keys=1 money=2300 branch=keys_financed
                  line="FINANCED - the bank owns a piece of you until the loan clears."
[DecorumFinanced] FINANCED-PURCHASE PASS
```
The player borrowed, spent, and the story recorded **how** they paid — through the real vendor, not a harness hook.

## 3. What M4 content can rely on
- A durable journal with scenes, grants, purchases, loans and branches that survives restarts (two-run tests).
- A clock that runs, persists and gates trade.
- A working economy with priced goods, refusals, credit and consequences.
- Branch-aware narrative state with one working consumer.
- Interaction prompts that explain themselves.
- A drivable car and a chase camera.

## 4. What M4 content must NOT assume
- **No day/night lighting.** The sky ignores the clock.
- **No NPC schedules.** Characters stand where they were placed.
- **No collection or consequence for overdue debt** beyond a higher rate.
- **No branching dialogue.** The branch changes one HUD line, not any conversation.
- **No audio content or art pass.** Venues are themed, not dressed.
- **No console certification** — no dev kits or SDKs are available on this machine, and that remains blocked.
- **M1 is still open on one item**: second-machine build reproducibility, untestable here.

## 5. Unfinished named items from the M1/M2 evidence report
- day/time — **clock done**, day-night lighting and schedules not
- economy depth — **loans done**, collection/consequence/tuning not
- branching scenes — **mechanism + one line**, content not
- audio — subsystem exists, content not
- art pass — not started
- vehicles — **kinematic**, Chaos deferred

## 6. Honest assessment
M3 is a systems milestone that does what it set out to do: every system named in the plan exists, and each has
evidence rather than assertion. It is also almost entirely **unexercised by content** — one line, one shop, one loan,
one car. The systems are not the game; they are the things a fourth milestone's content can now be built on.

The weakest links, in order: **no day/night lighting**, **no NPC schedules**, and **branching that reaches only the
HUD**. Those are the first things content will expose.

## Files
This summary aggregates E214–E236; the ledger holds each entry and `requirements/shots/` holds the visual evidence.
