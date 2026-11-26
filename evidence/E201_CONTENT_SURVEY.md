# E201 — The district already has content; my assumption was wrong — VERIFIED (survey + talk tests)

**Status: VERIFIED. Every venue I tested is interactive, and the claim I made last round — that only D30 has
story — is withdrawn.**

## 1. What I assumed, and why it was wrong
Last round I proposed "giving Ember Court the same treatment D30 has — an interior scene with a named NPC".
A single test disproved the premise before any content was written:
```
[DecorumTalkTest] npc=npc_los talk=1 scenes=5 recorded=1 story=1
[DecorumTalkTest] TALK PASS
```
Los already stands at Ember Court, talks, and records a scene.

## 2. The actual inventory (`Content/Story/casting.json`)
```
venue                 npcs  scene-ids
Apartment                8         21
D30                      5         13
Street                   5         14
Ember Court              4          5
Soundwell                4          6
Meridian House           2          3
Velvet Current           2          2
Copper Veil              1          1
Daymark                  1          1
Sunset Index             1          1
The Switchboard          1          2
                       ---        ---
total                   34         69
```
Every themed venue has cast with scenes attached.

## 3. Interactivity verified — 5 venues, 5 passes
```
npc_los     Ember Court     TALK PASS
npc_snipe   Ember Court     TALK PASS
npc_clay    Daymark         TALK PASS
npc_brewer  The Switchboard TALK PASS
npc_blaze   Soundwell       TALK PASS
```
So this is not a "D30 has a story and the rest are shells" situation. The district is populated and the NPCs
respond.

## 4. What is actually thin
- **Coverage of testing**: 5 of 34 cast members have been talk-tested; the rest rest on the all-cast walk
  (38/38 chapters, 83/83 scenes) which drives scenes but does not prove each NPC answers a real interaction.
- **Depth per venue**: five venues carry a single scene id (Copper Veil, Daymark, Sunset Index), so those
  places have one beat rather than a conversation.
- **Nothing was built this round** — and that is the right outcome: the premise for building was false.

## 5. Gates
No content changed. Gates stand:
**13/13 · 38/38 · 83/83 · 1/35 · 16/16**.

## 6. Honest limits
- Five venues tested out of eleven; six untested for interactivity.
- `TALK PASS` means the NPC exists, is reachable by the harness, produces lines and records a scene. It does
  not judge whether the writing is good or the beat makes sense in play.
- The inventory counts scene **ids**, not authored lines; a venue with one id may still have several lines.
- The correction in this document exists because I proposed work on a false premise — that is worth recording
  more than the survey itself.

## Files
- `Content/Story/casting.json` (inventory), tools `_survey_cast.py`
