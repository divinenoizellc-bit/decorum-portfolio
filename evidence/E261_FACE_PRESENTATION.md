# E261 — Face presentation: close portrait harness and characters that notice you

**Status: DONE, with a stated limit.** The head, hair and face materials render; characters now turn to face a nearby
player. Facial *animation* is not possible with the shipped content.

## 1. A harness that can see a face
`-DecorumFaceShot=<npc_id>` stands the view about 110 cm from the head, at FOV 32. Two corrections were needed:
- the view is a spring arm 350 cm behind the pawn, so the pawn has to stand that much further back;
- characters stand at every orientation, so the shot searches the eight angles around the character and takes the
  first whose line to the head is clear.

## 2. What the close-up shows (D30, packaged assets)
`requirements/shots/Face_D30_E261.png` — a woman with a short bob, eyes, brows, nose and lips all rendering, pale
turtleneck, dark jeans, tan loafers. The face is a real MetaHuman-style head, not a blockout.

## 3. Characters notice the player
NPCs now tick at 10 Hz and, when on duty and within 600 cm, smoothly turn their **body yaw** toward the player
(`FMath::RInterpTo`, 2.5 s⁻¹). Since the head follows the skeleton, the whole figure turns to watch you. This is what
makes them read as present rather than as display dummies.

## 4. What is not possible with the shipped content
There are **no face animation assets** in the City Sample crowd content — a registry search found exactly one face
asset, `Face_PostProcess_AnimBP` (a post-process graph the crowd system drives procedurally), and zero face
AnimSequences or Control Rigs. Without a driver, expressions stay neutral. Building a face driver means authoring
60+ blendshape animations or a Control Rig — content work, not wiring.

## 5. Honest limits
- The `npc_blick` close-up is blocked by architecture even with the angle search: the *camera* (350 cm behind the pawn)
  can end up inside a wall where the pawn-to-head line is clear. The D30 portrait is the usable evidence.
- Look-at is body yaw only — the head does not tilt, and eyes do not track.
- Turning is disabled when a character is off duty, and stops beyond 600 cm.

## 6. Next
- Pad-stick proof.
- Shipping build and gate sweep.
