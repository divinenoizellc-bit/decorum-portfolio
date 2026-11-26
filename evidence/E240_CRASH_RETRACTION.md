# E240 — RETRACTION: the night "crash" was my detector; day/night is still not visible — PARTIAL

**Status: PARTIAL, with an explicit retraction of E239's crash claim.**

## 1. Retraction
E239 reported that the 22:00 shot "crashed with a GPUCrash". **That was wrong.** My detector searched the log for the
strings `GPUCrash`/`D3D device removed`/`Aftermath`, and every session prints a **"Session CrashGUID"** banner at
startup, so the check fired on normal runs.

Re-tested with a proper check (`RequestExit` → `LogExit: Exiting`, and fatal markers that only appear on a real crash):

```
22:00 (A)        captured=True  crash=True   ← old detector
22:00 (B)        captured=True  crash=True   ← old detector
22:00 + sun off  captured=True  crash=True   ← old detector
12:00 (control)  captured=True  crash=True   ← old detector
--- corrected ---
12:00            captured=True  cleanExit=True  fatalMarkers=False
22:00            captured=True  cleanExit=True  fatalMarkers=False
```
Every run captured a screenshot and exited normally. **There is no night crash.** The claim in E239 is withdrawn.

## 2. What that leaves
Day/night is still **not visibly convincing**:
- `Sun_1200_E240.png` and `Sun_2200_E240.png` differ only subtly; both show a **dark navy sky** and a plaza lit by
  warm interior lights.
- The noon sky is **not** the bright blue seen in earlier rounds (E223), which suggests our tick's intensity override
  or rotation is not what the sky setup expects — or the visible sky is not the atmosphere at all.

## 3. What is still true from E238/E239
- The sun is **Movable**, and the clock moves it **exactly** (live pitch == expected at three hours).
- Killing the sun **darkens the sky**, so the atmosphere does respond to it.
- **34 lights** are in the frame, most **Static PointLights at 5200+**, which dominate the plaza.

## 4. Next
1. Stop overriding the sun's **intensity** with our own number; rotate only, or scale the level's original value.
2. Identify the actual sky source (SkyAtmosphere vs SkyLight vs skybox material) before more shots.
3. Only then re-attempt the noon/night pair — and accept only two clearly different images.

## 5. Honest limits
- Two screenshots judged by eye; no pixel statistics.
- The corrected detector is better but still heuristic.
- E239's *diagnosis* (statics dominate, atmosphere follows the sun) survives; only its **crash claim** is retracted.

## Files
- `requirements/shots/Sun_1200_E240.png`, `requirements/shots/Sun_2200_E240.png`
- Retracted claim: `requirements/E239_LIGHT_DIAGNOSIS.md` §4
