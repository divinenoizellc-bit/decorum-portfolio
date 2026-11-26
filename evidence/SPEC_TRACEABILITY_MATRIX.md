# DECORUM — Original Spec Fine-Tooth Comb & Traceability Matrix

**Source:** `open_world_game_project_specification.md` — the creator's original brief.
**Fingerprint (verified 2026-11-22):** 34,779 bytes · SHA-256 `f43bea88d15af020eae0fee7a1d655fe0d2d3ba18fe47fa366e7d2ec1a6349d5` — **EXACT MATCH** to the blueprint's recorded fingerprint. Copied to `requirements\open_world_game_project_specification.md`.
**Method:** full read of all 873 lines. Every section checked against (a) the Astra blueprint's treatment, (b) the current reference/build artifacts, (c) still-open creator decisions.

## 0. Headline result
**No requirement in the original spec is missing or contradicted by the blueprint.** The spec's own structural claims verify exactly: **§16 = 27 confirmed rows**, **§17 = 23 open questions**, **§18 = 12 requested deliverables** — all reproduced by the blueprint in the same order. The comb surfaced **nine full-text nuances** the summary chapters compressed (below), all now captured.

---

## 1. Section-by-section trace

| § | Requirement (condensed) | Blueprint treatment | Build state / artifact | Gap |
|---|---|---|---|---|
| 1 | Original single-player open-world; "alternate reality" persistent world; hyper-real/photoreal; Phoenix-inspired fictional city; screenplay-based; financial literacy; **$1M gross**; 1–2 yrs but vision-first | Ch.00 verbatim + verdict | `ORIGINAL_VISION_SPEC.md`; master doc | none |
| 2.2 | $1M **gross** (not profit); full deduction planning | Ch.05 waterfall | master doc / blueprint §5 | none |
| 2.3 | 5-part completion: story, world, AI, polished, released PC+PS+Xbox | M6 gate = five outcomes together | phase gates | none |
| 2.4 | "Preserve the vision; extend the timeline if necessary" | governing rule | goal structure | none |
| 3.1 | 8 core experience goals (immersion, freedom, interaction, persistence, screenplay, choices, economy, fidelity) | Ch.00/02 | master doc | none |
| 3.2 | Loading screen surreal artwork **fading between images** + cinematic intro | M4 authoring item | to build (M4) | tracked |
| 3.3 | Enter stores/gas stations/restaurants/**homes**; interact broadly; "**virtually anybody**"; **do not silently reduce the aspiration** | interiors census + 440 sensitivity; explicit "no silent reduction" | `VENUE_DESIGN_SHEETS.md`, `DISTRICT_WORLD_PLANS.md`, kit approach presented as *implementation not reduction* | none |
| 4.1 | Fictional but Phoenix-inspired; supplied maps/photos as references; **"A formal world bible should define districts, roads, landmarks, architecture, climate, environmental storytelling"** | architecture + visual audit | district plans + venue sheets + valley research (three-part world bible in substance) | **nuance #1** — consolidate into one `WORLD_BIBLE.md` artifact |
| 4.2 | Hyper-real, photoreal characters, **fictional vehicle brands**, realistic lighting, cinematic; "indistinguishable from real life" as aspiration not guarantee | measured visual grades + benchmarks | `CHARACTER_VISUAL_SPECS.md`, `VEHICLE_CAST_SPEC.md` | none |
| 4.3 | Audio expected; assets/music/voice/licensing **not yet defined** | audio plan (recorded actors default) | voice roster; audio in master doc | creator-side open (languages, music) |
| 5.1 | Existing screenplay is the story foundation; creator has **most** source files to provide | REV004 verified | screenplay PDF + payload in project | none |
| 5.2 | Adapt screenplay; preserve character identity/role; player choices affect story; scripted dialogue for screenplay characters; **no generative AI contradicting story facts** | authored graph + authority rules | master doc §5; voice roster | none |
| 5.3 | Hybrid narrative system (authored core / flexible crowd / story orchestration); **do not assume multiple endings** | module split + scene graph; blueprint explicitly notes no multi-ending proof | master doc; blueprint DEC-032 | none |
| 6.1 | Persistent world continues off-screen; **distance-based simulation/LOD/event-driven** not full-fidelity-per-entity | simulation tiers 0–2 | master doc §5 | none |
| 6.2 | **Fully accessible interiors**; estimate count/types, unique vs reusable, objects, streaming/memory/lighting/QA; modular kit is *implementation, not reduction* | interiors census + 5,280-check sensitivity + kits | venue sheets; district plans | none |
| 6.3 | Vehicles + traffic; **fictional brands**; **number/categories not yet specified by creator** | vehicle plan | `VEHICLE_CAST_SPEC.md` = proposal → needs creator ratification | **nuance #2** |
| 7.x | AI is a major need; "Deep Seek Harness" paid but **unverified**; 6 capability categories; **hybrid architecture** (engine logic + BT/FSM/planners + LLMs only where latency/cost acceptable); 10 engineering questions | full assessment: hosted/local/authored, cost math, fallback | master doc §5 + blueprint Ch.01 | DSH identity still creator-side open |
| 8 | Financial literacy gameplay; credit, financing, banking, stocks, metals; **all simulated in-game, no real financial links**; "proposals for design exploration, not all confirmed" | ledger-first design; simulated-only rule | master doc; blueprint economy architecture | none |
| 9 | **PC + PlayStation + Xbox** confirmed; single-player; Windows+Mac dev; **console generations/SKUs not specified**; cross-platform implications early | M5/M6 gates; generations open | phase gates | creator-side open (DEC-016) |
| 10 | Mods **and** DLC; data-driven; save compat; platform-specific differences; **do not promise identical mods across platforms** | mod/DLC architecture + gates | master doc | none |
| 11 | Creator **represents** rights held; **formal intake process** with file name/format, description/use, owner, license, restrictions/attribution/expiry, **reference-only vs include-in-game** | rights register design; "creator representation must be verified" | `Extended Files` intake; master doc | **nuance #3** — intake records need rights fields attached per file |
| 12.1 | **UE5 is a candidate for evaluation, NOT a final selection**; compare alternatives via small prototype | engine comparison protocol + DEC-025 | UE 5.8.3 pinned **provisionally** per blueprint recommendation | **nuance #4** — final engine choice remains creator decision post-trial |
| 12.2 | 14 subsystem architecture list | module architecture + tech spec | master doc §5 | none |
| 12.3 | Performance targets per platform; **AI latency/availability/cost/fallback targets**; critical gameplay must work if service unavailable | perf gates + offline-first | master doc §5 | none |
| 13 | Total budget **undetermined**; 14 cost categories; creator may find LLMs independently but hosting/integration still budgeted | Ch.05 three cases | blueprint budget model | creator-side open (DEC-018) |
| 13.3 | Revenue planning at multiple price points | 5 price scenarios | blueprint | none |
| 14 | 1–2 yrs = aspiration; **six-phase approach** (discovery → prototypes → vertical slice → full production → alpha/beta/cert → launch) | M0–M6 mapping | phase gates (verified 1:1) | none |
| 15 | 10 named risks (scope, schedule, AI cost, AI reliability, simulation, interiors, parity, mods, rights, commercial uncertainty) | R01–R22 risk register (superset) | blueprint | none |
| 16 | **27 confirmed rows** | all 27 traced | verified below | none |
| 17 | **23 open questions** | DEC-001…023 same order/wording | verified below | creator-side answers needed |
| 18 | **12 deliverables** | all 12 delivered in blueprint | verified | none |
| 19 | Guiding principle: cohesive believable alternate reality; honesty about realities; validate hardest assumptions early | governing standard | goal structure | none |

## 2. Count verification (from the actual document)
- **§16 confirmed rows = 27** — Project, Story, End goal, Opening, Exploration, Interactions, Interiors, Distinctive gameplay, Visuals, Setting, Vehicles, World, Story choices, Game mode, Platforms, Development OS, NPC approach, AI need, Current AI tool, Modding/DLC, Source rights, Purpose, Revenue target, Initial timeframe, Completion, Compromise, Feedback preference. ✓ matches blueprint.
- **§17 open questions = 23** — Creative/content 8 + Technical/AI 9 + Production/business 6. ✓ matches blueprint's DEC-001…023 in the creator's original order.
- **§18 deliverables = 12**. ✓ all delivered by the blueprint.

## 3. Nine full-text nuances the summary compressed
1. **World bible is itself a deliverable** (§4.1) — not just districts: districts, roads, landmarks, architecture, climate, environmental storytelling. → Consolidate `DISTRICT_WORLD_PLANS` + `VENUE_DESIGN_SHEETS` + `PHOENIX_VALLEY_VENUES` into a single `WORLD_BIBLE.md` (non-blocking).
2. **Vehicle roster is creator-open** (§6.3) — "number or categories of vehicles" unspecified. Our six-marque roster is a proposal for ratification.
3. **Rights intake record fields are specified** (§11) — our Extended Files intake should gain per-file rights fields (owner/license/reference-only/expiry).
4. **Engine is explicitly provisional** (§12.1) — UE 5.8.3 pin is the blueprint's recommendation; final selection stays a creator decision after the like-for-like trial.
5. **"Do not silently reduce" mandate** (§3.3) — our kit approach is documented as production method, not scope reduction. Keep that framing in every scope conversation.
6. **"Virtually anybody" interaction** (§3.3) — every represented NPC needs a role-appropriate interaction; the blueprint's interaction taxonomy satisfies this.
7. **No real financial services** (§8) — hard boundary; any future "connect your bank" idea is a scope change requiring legal review.
8. **Six-phase structure** (§14.2) maps 1:1 to M0–M6 — verified, no mismatch.
9. **§15 risk list is the creator's own top-10** — the blueprint's 22-risk register covers all ten plus domain detail.

## 4. What remains open (creator-owned, from §17)
Still requiring creator answers before the affected gates: camera perspective/customization (DEC-003), core activities roster (DEC-004), rating/audience (DEC-005), city census/density (DEC-006/007), combat/law systems (DEC-008), DSH identity/entitlement (DEC-009), languages (DEC-012), population/conversations (DEC-013), NPC memory (DEC-014), frame/hardware tiers (DEC-015), console generations (DEC-016), mod surface (DEC-017), funding (DEC-018), team topology (DEC-019/020), price (DEC-021), marketing (DEC-022), entity/publisher (DEC-023).
**None of these block the current reference phase.** They block M1–M6 decisions, and the blueprint's recommended defaults carry the work until the creator overrides.

## 5. Reference-phase consequence
The spec comb is **complete**. The only remaining reference-phase input is the ChatGPT visual board set + creator sign-off. After that, Unreal reopens and the M1 build starts.
