# E174 — The slice photographed: a shop, a prompt, and a purchase that changes the money — VERIFIED

**Status: VERIFIED. The systems proof of E173 now has a visible counterpart, captured from the rendered build during the actual walkthrough.**

## 1. What was added
`-DecorumWalkShots` makes the walkthrough request a screenshot at each beat pass, into
`Saved/Screenshots/Walk_<beat>.png`. Two beats are instrumented so far (receiving, purchase).

## 2. The receiving beat
`requirements/shots/Walk_1_receiving.png` — D30's interior from inside:
clothing racks with hanging jackets, three display tables with folded stock, wooden counters,
hanging ceiling panels, the **"E  Talk to Smoke"** prompt, and the chapter panel reading
**CHAPTER 003 — YOUR NAME ON IT · SCENES 2/6 · STORY 2 · 500**.

That is a shop. Not a blockout with a prompt: racks, tables, counters and product.

## 3. The purchase beat
`requirements/shots/Walk_6_purchase.png` — the First Keys moment:
- money in the corner reads **300** (it was 500)
- the chapter panel reads **SCENES 6/6 · STORY 7** with every item ticked
- the prompt is **"E  Buy the keys (200)"**
- D30's dialogue box is on screen: *"That's supposed to be normal."*

So the HUD, the prompt, the price and the wallet agree with the log from E173: 500 − 200 = 300 with
six scenes complete.

## 4. Verified on this build
```
PREMISES     13/13 PASS   (7 + 3 + 3 door slices, 0 failures)
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```

## 5. Honest limits
- The purchase frame is **motion-blurred**: the walkthrough drives the pawn, so the camera was moving
  when the capture fired. The HUD and prompt are legible; the room behind them is not.
- Only two of six beats are instrumented; the four NPC beats have no captures yet.
- These are still **scripted** screenshots of a scripted walk — they show the systems rendering, not a
  person finding their way.
- No capture has been taken of the door phase or the save/reload transition.

## Files
- `Source/Decorum/Private/DecorumGameMode.cpp` — `-DecorumWalkShots`, `CaptureBeatShot`
- `requirements/shots/Walk_1_receiving.png`, `Walk_6_purchase.png`
