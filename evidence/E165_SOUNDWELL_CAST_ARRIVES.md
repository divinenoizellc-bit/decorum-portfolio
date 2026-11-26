# E165 — Soundwell's cast arrives: 7 → 1 of 35 clipping — VERIFIED

**Status: VERIFIED. The re-site is complete: the room is standable and its characters stand in it.**

## 1. The mechanism that was wrong twice
E164 moved six characters with `set_actor_location` + `save_dirty_packages(True, True)` and reported success — but the descriptors kept their old bounds and the audit still found them inside the spine.

That is now confirmed as a rule of this project's World Partition level:

> **A transform set on a loaded actor does not persist. Only a newly spawned actor does.**

E152 moved Corey and the Delivery Driver successfully **because** it deleted their stale packages first and let the tools spawn fresh copies. E164 tried to move; E165 deleted and re-spawned.

## 2. What was done
- `purge_soundwell_cast.py` listed the six stray packages (`Soundwell | Gee`, `| Roc`, `| Seay`, `| Sponsor rep`, `Cast | Blaze`, `Cast | Lauren`) → **6 deleted** with the editor closed.
- The three Soundwell placement tools had a hard-coded `PAD = (4600, -2000)`; corrected to the new pad `(-76.9, 3494.1)`.
- Re-ran `place_gee`, `place_sponsor`, `place_soundwell_cast`, `place_casting` — all find-or-move, so no duplicates. Characters respawned at the new site:
```
[DecorumGee]     Gee        at (-20782, 524, -319)
[DecorumSponsor] Sponsor Rep at (-20581, 412, -319)
```

## 3. Verified
```
CAST AUDIT   tested=35 buried=1 of 35     (was 7 — every Soundwell character cleared)
PREMISES     13/13 PASS
ALL CAST     38/38 chapters · 83/83 scenes · PASS
SUITE        16/16
```
The only remaining flag is `Cast | Blick - Text`, a text renderer sitting in apartment furniture — not a person.

Visual: `requirements/shots/SoundwellNewSite_E165.png` — the Soundwell cast standing on open pavement at the new location, with the Copper Veil frontage across the way and the chapter panel reading CHAPTER 003 with SCENES 2/2 and STORY 83.

## 4. What the capture also reveals
The shop now stands on **open pavement**: there is sky behind the characters and no neighbouring wall framing them. It is standable and functional, but it does not yet read as a *shop on a street* — the frontage needs context (adjacent frontages, a kerb, or a re-facing) before it looks intentional. That is a dressing task, not a correctness task.

## 5. Honest limits
- The capture frames the cast and the open ground, not the relocated shell itself; the shell's look at the new site has not been reviewed directly.
- `Blick - Text` remains the single cast-audit failure and is a text renderer, not a character.
- The `.uasset` deletions are destructive; they are safe only because the placement tools regenerate deterministically (and re-running them is now idempotent).
- Soundwell's nav bounds and any signage moved only if their labels matched the three prefixes — the sweep passing shows the door is reachable, not that every attached piece followed.

## Files
- `Tools/purge_soundwell_cast.py`, `Tools/place_gee.py`, `Tools/place_sponsor.py`, `Tools/place_soundwell_cast.py`
- `requirements/shots/SoundwellNewSite_E165.png`
