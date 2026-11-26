# E175 — Six stills of the slice, and one of them looks like a game — VERIFIED

**Status: VERIFIED. Every beat of the walkthrough now captures a sharp frame.**

## 1. What was wrong with E174's frames
The purchase still was smeared because the walkthrough drives the pawn continuously, so the camera was
moving when the capture fired. Two changes:
- **motion blur disabled for shot runs** (`r.MotionBlurQuality 0`, `r.DefaultFeature.MotionBlur 0`,
  applied only when `-DecorumWalkShots` is set)
- **the four NPC beats instrumented** as `Walk_npc_<scenesDone>.png`

## 2. The six frames
```
Walk_1_receiving.png   reception desk, prompt "E Talk to Smoke", SCENES 2/6 · STORY 2 · 500
Walk_npc_3.png         first dialogue scene
Walk_npc_4.png         Delivery Driver: "Shipment's in. Count it before I go."
Walk_npc_5.png         third scene
Walk_npc_6.png         fourth scene
Walk_6_purchase.png    money 300, SCENES 6/6 · STORY 7, prompt "E Buy the keys (200)"
```

## 3. The frame that answers the art question
`Walk_npc_4.png` is sharp and reads as a retail interior: **three clothing racks with hanging jackets
in navy, grey and cream, wood display counters with drawers, a mannequin bust, a monitor on the
counter, tiled floor, a soft wall wash**, with the HUD at `SCENES 3/6 · STORY 4`.

The dialogue box carries the scene: **Delivery Driver — "Shipment's in. Count it before I go."**

That is the difference this round bought: E174's purchase frame could not be judged as art at all.

## 4. Verified on this build
```
PREMISES     13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```

## 5. Honest limits
- The NPC frames are captured **mid-drive**, so framing is incidental: some show the back of a head or
  a wall edge. They are evidence, not screenshots chosen for composition.
- The interior is **still lit flatly** — no bounce, no interior fill; the room reads as a well-dressed
  box under skylight.
- Cast remain **blockout figures** (capsule bodies, no faces); the shop reads better than the people in it.
- The six frames are all from one scripted run at one time of day.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — per-beat captures, blur disabled for shot runs
- `requirements/shots/Walk_1_receiving.png`, `Walk_npc_3..6.png`, `Walk_6_purchase.png`
