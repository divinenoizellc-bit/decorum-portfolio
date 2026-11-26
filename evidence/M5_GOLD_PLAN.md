# M5 — Gold / certification plan

M5 in the master document is **gold/certification**, with M6 as the commercial Windows + PlayStation + Xbox release. This plan turns that into verifiable items and states plainly what cannot be checked here.

## A. What this machine can verify

| # | Item | How it is proven | Status |
|---|---|---|---|
| A1 | **Packaged build** (Development, Win64) cooks and stages | `BuildCookRun … -build -cook -stage -pak -archive`; check the output tree | in progress |
| A2 | **Story content ships** — the two runtime JSON files are staged as loose files | `DirectoriesToAlwaysStageAsNonUFS=(Path="Story")` in `DefaultGame.ini`; verify the staged tree contains `Content/Story/*.json` | config added, verifying |
| A3 | **Packaged game starts** and reports the screenplay as loaded | run the staged exe headless, look for `[DecorumScreenplay]` and `[DecorumCasting] loaded N` | pending A1 |
| A4 | **Save durability** — journal survives reload; no partial writes | existing SQLite journal + meta; suites `SaveStore` and `PlayerStateRoundTrip` | ✅ suite 14/14 |
| A5 | **No missing assets at runtime** — cast/dialogue resolve in a cooked build | A3 log: NPC line counts, casting table count | pending A1 |
| A6 | **Crash-free soak** — N minutes of scripted play without a crash | repeat the all-cast walk and a movement loop for a fixed duration, count crashes | to add |
| A7 | **Controller support** — every interaction reachable on a gamepad | `DefaultInput.ini` has gamepad axes but **no gamepad action bindings**; the interact key is keyboard-only | **gap** |
| A8 | **Localization-readiness** — player-facing text externalized | dialogue comes from the screenplay JSON (externalised ✅); HUD strings are literals in `DecorumHud.cpp` | **partial** |
| A9 | **Rights provenance** — every asset traceable | `RIGHTS_INTAKE_REGISTER.md` (57 lines) exists; kit venues and cast are project-authored | ✅ for authored content; third-party City Sample noted |
| A10 | **Performance** — frame time within budget on this machine | stat unit capture during the all-cast walk | to measure |

## B. What cannot be verified here, and why

| Item | Blocker |
|---|---|
| **PlayStation certification (TRC)** | No PS5 dev kit, no Sony SDK installed; cannot build, sign or run a PS package |
| **Xbox certification (XR requirements)** | No Xbox dev kit / GDK; same |
| **Platform achievements, entitlements, save-data APIs** | Depend on the above services |
| **Suspend/resume lifecycle** | Console-only behaviour (PC has no equivalent contract) |
| **Storefront requirements** (metadata, age ratings, legal) | Creator/business-side, not code |
| **Voice and music licensing** | Spec says actors/recorded voice are the default; none recorded yet |

These are stated as **blocked, not pending** — no amount of code here produces them.

## C. Order of work

1. **A1–A3, A5** — get a packaged build that starts and finds its story content. This is the single most valuable gold item available: it proves the game is not editor-only.
2. **A6 soak** — run the walk repeatedly, count crashes.
3. **A7 controller** — add gamepad bindings for interact and movement, prove with a log that a gamepad device path works (or state that no device was available to test).
4. **A8** — move remaining HUD literals into a data file.
5. **A10** — capture a frame-time baseline.

## D. Honest position

DECORUM is a **vertical slice with full scene coverage** — 83/83 scenes recordable, 38/38 chapters complete through conversation, 13 gated premises. It is **not gold**: the characters are blockouts, the venues are kit rooms, audio is synthesised placeholders, and no console target can even be attempted without hardware and SDKs. M5's PC-side items are reachable; its console-side items are not, and saying otherwise would be a false claim.
