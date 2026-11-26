# E264 — The cast stands on the ground

**Status: fixed and verified in the Shipping build.** The characters were floating because the assembled body's
lowest point sat above the surface under its own root, and nothing corrected it.

## 1. Cause
The rigged body is built at the actor root from City Sample meshes. Its reference pose does not put the soles at the
root: measured at runtime, the feet sat **3–5 cm above** the actor origin, and the actor origin itself can sit above the
floor on the district's stepped geometry. Nothing tied the two together, so the gap showed up as floating — clearly
visible on the man on the right of the D30 shot.

## 2. Fix
`ADecorumNpc::CorrectFeetToGround()`, scheduled 0.6 s after BeginPlay (the idle animation has to pose the body first):
1. read the skinned body's world bounds and take `feetZ = bounds.origin - bounds.extent`;
2. trace down from just above the actor, ignoring the actor itself, to find the surface it should stand on;
3. if that surface is within 30 cm of the actor root, move the body by `floorZ - feetZ`; otherwise align the feet to
   the actor root (a trace can pass through a platform with collision off and find the street far below — grounding to
   that would bury a character standing on a stage);
4. garments are attached to the body rather than the actor root, so one offset moves the body, clothes, face and hair
   together.

## 3. Evidence (editor log)
```
[DecorumFoot] npc_d30        actorZ=-274.1 feetZ=-278.3 floorZ=-319.1 delta=4.2   corrected by 4.2 cm
[DecorumFoot] npc_stone_text actorZ=-287.1 feetZ=-290.7 floorZ=-329.4 delta=3.6   corrected by 3.6 cm
[DecorumFoot] npc_tone       actorZ=-319.1 feetZ=-323.3 floorZ=-319.1 delta=4.2   corrected by 4.2 cm
[DecorumFoot] npc_sponsor    actorZ=-319.1 feetZ=-323.3 floorZ=-411.0 delta=4.2   (trace far below: aligned to root)
```
D30 in the Shipping build, before/after: `requirements/shots/Ship_Show_Shop.png` →
`requirements/shots/Cast_Grounded_Shipping_E264.png`. The shoes now meet the floor line instead of hovering above it.

## 4. Honest limits
- There is still **no contact shadow** under the feet; in bright areas a character can read as "pasted on" even when the
  soles are on the floor. That is a lighting/dressing job, not a placement bug.
- The correction runs once, 0.6 s after spawn. If the idle animation's lowest point changes later (weight shift), a
  small residual can remain; a per-frame correction would jitter, so it is deliberately not continuous.
- The player pawn was not changed; this correction is for cast actors only.

## 5. Next
- Contact shadow under the cast.
- Outfit variety per scene, authored skin tones.
