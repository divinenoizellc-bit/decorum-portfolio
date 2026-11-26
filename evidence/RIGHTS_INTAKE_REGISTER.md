# DECORUM — Source Rights Intake Register (v0.1)

**Required by spec §11.** The creator represents that rights/licenses are held for all supplied materials. This register records that representation per file and tracks the evidence needed before commercial release. **Nothing here overrides the creator's representation — it formalizes it.**

## Required record fields (spec §11)
For every supplied file: **file name and format · description and intended use · owner/rights holder · license or proof of permission · restrictions, attribution requirements and expiry · reference-only vs may be included in the final game.** Plus a hash for identity.

## Standing rules
1. **Reference-only** files never ship. They inform design only.
2. **Likeness** (photo-first character packs) needs use-specific clearance: game, marketing, modification, synthetic/derived use, territory, term.
3. **Vendor/sample content** (e.g. CitySample assets, Fab purchases, WorldBLD) carries its own license — separate from creator-supplied materials. Its terms control redistribution and console/mod inclusion.
4. **AI-generated material** (ChatGPT boards, any generated concept art) is recorded with: tool/model, date, prompt, output file hash, and intended use. Generated references are proposals; final assets are authored/cleared separately.
5. Where evidence is not yet supplied, mark **PENDING** — never assume clearance.

## 1. Creator screenplay & story
| File | Format | Use | Owner | License/evidence | Restrictions | Class | Status |
|---|---|---|---|---|---|---|---|
| `DECORUM_COMPLETE_SCREENPLAY_001_038_PRODUCTION_REV004.pdf` | PDF | Story authority | Creator (represented) | Creator representation (§11); written clearance PENDING | Fictionalize real-world references; no real brands in dialogue usage beyond canon | **Include** | PENDING evidence |
| `screenplay_rev004.json` + story JSONs (6) | JSON | Game data | Creator (represented) | same | derived from screenplay | **Include** | PENDING evidence |

## 2. Character packs (Extended Files — 33 items)
All 17 character-stack/production-pack zips + 9 JPG references + `Character builds.txt` + handoffs.
| Group | Count | Use | Owner | License/evidence | Restrictions | Class | Status |
|---|---|---|---|---|---|---|---|
| Character stacks/production packs (Jabari, D30 Ice, Hustlers×2, Brick, DJs, event coordinators, facilities, generals, kitchen, macks, pimps, players, promoters, servers, talent buyers, VIP hosts) | 17 zips | Photo-first likeness + role references | Creator representations | Per-file releases PENDING | **Likeness/voice use-specific clearance required**; some packs reference real people's photos | **Include only cleared files; otherwise reference** | PENDING evidence |
| Handoff/thread archives (Gentleman's Code ×5) | 5 zips | Historical design canon | Creator | PENDING | May contain third-party/private material | **Reference** | PENDING evidence |
| Loose photo references (9 JPG) | JPG | Visual reference | Creator | PENDING | Subject likeness; may be real people | **Reference only** unless cleared | PENDING evidence |
| `Character builds.txt` | TXT | Production method | Creator | n/a (authored instruction) | — | **Include as docs** | OK |
| LiveLinkFace captures (2 zips, byte-identical — ONE session) | ZIP (MOV+depth+CSV) | Facial performance source | Creator/performer | Performer release PENDING | Voice/face performance terms; synthetic use scope | **Include only with performer release** | PENDING evidence |

## 3. World/map references
| File | Format | Use | Owner | License | Restrictions | Class | Status |
|---|---|---|---|---|---|---|---|
| `Decorum game build/DECORUM` (45.75 GiB master) | project tree | Source of truth | Creator | Creator representation | Mixed embedded third-party content — audit per asset before ship | **Reference/selective include** | PENDING evidence |
| USGS DEM tiles (5) | GeoTIFF | Terrain reference | USGS (public domain) | Public domain | none for reference; game terrain is fictional | **Reference** | OK |
| OSM Arizona extract | SHP zip | Road/POI reference | © OpenStreetMap contributors | **ODbL** | Attribution + share-alike on derivative databases; game must use authored geometry | **Reference** | OK (attribution required if data derived) |
| Esri World Imagery tiles (32) | JPG | Visual reference (roofs/shade/parcel scale) | Esri/partners | Esri terms | **Reference only — never ship** | **Reference** | OK |
| Retained world content (D30/Stone/Blue Current/Central maps+meshes) | .uasset/.umap | First-party assets | Creator (represented) | PENDING | Audit embedded vendor/sample content | **Include** | PENDING evidence |

## 4. Software/vendor dependencies (separate licensing)
| Item | Use | License | Ship risk | Status |
|---|---|---|---|---|
| Unreal Engine 5.8.3 | Engine | Epic EULA + royalty addendum | royalty reporting | OK |
| WorldBLD 1.4.8 + CityBLD/RoadBLD content | Windows authoring | Vendor terms (entitlement unverified — zero tools recorded at checkpoint) | **Win64-only runtime — bake out, never ship modules** | PENDING entitlement |
| CitySample crowd/vehicles | Sample content (purged from project) | Epic sample terms | re-acquire only if needed | OK (not in project) |
| Fab purchases (future) | Assets | Fab EULA per item | per-item review | N/A |
| git / LFS / Perforce client | Tooling | GPL-2.0 / MIT / P4 terms | none | OK |

## 5. Audio / music / voice
| Item | Status |
|---|---|
| Voice performances | **None recorded/cleared yet.** Creator has voice actors; releases pending. |
| Music / SFX | None selected. Every cue needs written license for game + marketing + streamer contexts. |
| Ambient/foley | To be licensed or commissioned. |

## 6. AI-generated material (to be logged as created)
| Item | Status |
|---|---|
| ChatGPT reference boards (characters, districts, interiors) | ✅ **RECEIVED 2026-11-22** — 23 boards at `ReferenceBoards\`, hashed at audit (`REFERENCE_BOARDS_REGISTER.md`). Intended use = **reference only** until the creator confirms generation tool/model and any publication intent. Log prompts used per `CHARACTER_VISUAL_SPECS.md` / `CHATGPT_DISTRICT_PROMPTS.md`. |
| "Deep Seek Harness" | **Unverified product/plan/rights (DEC-009).** No game-asset rights established. |

## 7. Next actions
1. Creator supplies per-file rights evidence (or an attestation) for §1–3 groups as available.
2. Likeness/performer releases executed before any character capture work.
3. AI board set logged with hashes on receipt.
4. Vendor entitlement check for WorldBLD before any bake.
5. Re-run this register before each gate (M2, M4, M5) — it is a living document.
