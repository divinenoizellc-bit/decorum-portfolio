# DECORUM — narrative game portfolio (Unreal Engine 5.8)

**DECORUM** is an open-world narrative game prototype set in a Phoenix-Valley-inspired district,
built in **Unreal Engine 5.8.3 (C++)** from a 304-page production screenplay (38 chapters, 83 scenes,
11 branching scenes).

## Development modality (honest disclosure)

This project was built through an **AI-directed workflow**: the author defined the specification,
acceptance criteria, and verification gates; AI-assisted tooling implemented features; the author
reviewed the evidence and wrote the verdict for every change. The craft demonstrated here is
**specification, verification, and structured feedback** — the evidence library is the deliverable.

## Scale

- 253 commits · 3,656 tracked files · 7 runtime C++ modules + 1 editor module
- 276 verification documents (`evidence/`) — every feature ships with a verdict + reasoning + honest limits
- 25/25 editor automation suite (see `evidence/E242_LIGHT_GATE.md`)
- Clean reproducible editor build: 44 actions, 202.9s, exit 0 (see `evidence/M1_VERIFICATION_REPORT.md`)
- Packaged Windows builds exist locally (not committed here — binaries excluded)

## Notable verification work in this repo

- **E240 crash retraction:** a "GPU crash" verdict was traced to a false-positive log detector
  matching a routine startup banner; the detector was corrected and the retraction documented.
- **Day/night lighting (E238–E242):** root-caused a 400× sun-intensity bug via instrumented
  experiments; fixed and verified with before/after screenshots.
- **Milestone gates M0–M5:** acceptance evidence for story coverage, save/restore, casting,
  packaging, and performance.

## What's included / excluded

| Included | Excluded (why) |
|---|---|
| 276 evidence docs (markdown) | Engine binaries / DerivedDataCache / packages (size, rebuildable) |
| Curated screenshots (13) | Vendor content: WorldBLD, City Sample (third-party assets) |
| Production screenplay (PDF + JSON) | Source content not in the screenplay (rights hygiene) |

## Screenshots

![DECORUM showcase](screenshots/decorum-showcase.png)

See [`screenshots/`](screenshots/) for the full set — district exteriors, interiors, HUD/dialogue, lighting rigs, street dressing.
