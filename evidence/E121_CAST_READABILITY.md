# E121 — Cast readability: faces, palette variety, contrast — VERIFIED (visual, with before/after)

**Status: VERIFIED by before/after captures. Still a blockout — deliberately.**

## 1. What the first screenshot showed
`requirements/shots/NPC_before_E121.png` — the venue is well dressed (clothing racks, tables, counter, window light) but the character was a **featureless black column**: a dark sphere fully covering the head, a charcoal shirt on charcoal trousers, and thin dark legs. At gameplay distance it read as a mannequin, not a person.

## 2. What changed
1. **Hair became a cap, not a covering sphere.** The head sphere keeps the skin material, so a face exists; a thin charcoal cap sits on top, plus a small nose block so the silhouette has a front.
2. **A palette instead of one dark default.** Shirt and trousers are chosen from the authored materials by a stable hash of the character id, so the same character looks the same every scene while different characters differ.
3. **Contrast rule.** Shirt and trousers may never be the same material, and a charcoal shirt forces light trousers — the "one dark mass" problem.
4. **Named characters keep authored colours** (Smoke navy, Driver wood, Stone leather, D30 cream).
5. Slightly wider legs and torso so the figure reads human at distance.

`requirements/shots/NPC_after_E121.png` shows the result: visible face and hair, a light torso, and — in the same frame — a second character in a different colour by the counter.

## 3. What this is not
A blockout with better colours is still a blockout: no hands, no facial features beyond eyes and a nose, no cloth, no animation. Making the cast actually *look* like people needs skeletonised characters and art assets, which is a content-production decision (free Fab characters first, per the project's asset policy), not a code change.

## 4. Gates
```
SUITE            16/16 · EXIT CODE 0
PACKAGED ALLCAST 38/38 chapters · 83/83 scenes · ALL CAST PASS
NAV              Path found: points=2 length=417.6 cm
```

## Files
- `Source/Decorum/Private/DecorumNpc.cpp` — `PaletteFor`, contrast rule, hair cap, nose, proportions
- `requirements/shots/NPC_before_E121.png`, `requirements/shots/NPC_after_E121.png`
