# Open-World Game Project

## Vision, Requirements, and Technical Discovery Specification

**Prepared for:** Astra\
**Document status:** Initial project brief / discovery specification\
**Version:** 1.0\
**Date:** November 19, 2026

------------------------------------------------------------------------

## 1. Executive Summary

The project is an original, commercially released, single-player
open-world game intended to establish a new standard for the genre. It
should not be a clone or derivative of any existing title. Major
open-world games may serve as quality benchmarks, but the project must
have its own identity, setting, characters, narrative, systems, and
player experience.

The central creative ambition is to build **a world that feels like an
alternate reality**: a highly immersive, persistent environment in which
people, businesses, vehicles, neighborhoods, and economic systems
continue to operate whether or not the player is directly interacting
with them.

The intended presentation is hyper-realistic and photorealistic, with
cinematic visual quality approaching controllable live-action footage.
The fictional city will be inspired by Phoenix, Arizona, without being
an exact recreation. The story will be based on the creator's existing
screenplay and supported by character files, maps, photographs, and
other reference materials supplied by the creator.

The player should have broad freedom to explore, enter establishments
and homes, interact with people, undertake screenplay-based missions,
and participate in interconnected everyday and financial systems. A
distinctive feature is the inclusion of meaningful simulated financial
literacy and economic gameplay, including credit building, financing or
purchasing vehicles, banking, and investments such as stocks and
precious metals.

The creator's stated initial revenue target is **\$1 million in total
sales**. The initial desired release window is 1--2 years, but the
creator has explicitly prioritized preserving the vision and quality
over meeting that deadline. The schedule should therefore be extended if
required rather than removing essential features merely to meet an
arbitrary date.

This document separates confirmed requirements from proposed
implementation approaches and unresolved decisions. Astra should assess
feasibility, identify missing inputs, estimate resources and costs, and
recommend a realistic production plan.

------------------------------------------------------------------------

## 2. Project Goals and Success Criteria

### 2.1 Primary purpose

Create a new standard for open-world gaming through an unusually
immersive, realistic, interactive, and persistent world.

### 2.2 Commercial objective

-   Develop and commercially release an original game.
-   Target an initial **\$1 million in gross total sales**.
-   Treat the revenue target as gross sales, not net profit. Platform
    fees, distribution, marketing, taxes, refunds, operating costs, and
    development expenses must be included in financial planning.
-   Develop a commercial strategy covering pricing, sales volume,
    distribution, marketing, and potential post-launch content.

### 2.3 Definition of completion

The creator considers the project complete only when all of the
following are achieved:

1.  The screenplay's intended story has been implemented in the game.
2.  The world is explorable and interactive to the agreed scope.
3.  All major AI systems are operational.
4.  The game is polished, optimized, and thoroughly tested.
5.  The game has been commercially released on PC, PlayStation, and
    Xbox.

These are high-level completion criteria. Detailed acceptance tests and
measurable thresholds still need to be defined.

### 2.4 Production principle

**Preserve the vision; extend the timeline if necessary.**

The creator prefers extending development rather than compromising
essential features or quality. This does not mean every feature must be
built simultaneously. Astra should recommend sensible sequencing,
prototypes, milestones, and technical validation while preserving the
long-term target experience.

------------------------------------------------------------------------

## 3. Creative Vision and Player Experience

### 3.1 Overall experience

The game should feel less like a collection of missions and more like
entering another functioning reality. The player should be able to
explore and participate in a world that has its own activity, routines,
systems, and consequences.

Core experience goals:

-   Immersion and believability.
-   Broad freedom of exploration.
-   Meaningful interaction with people and places.
-   A persistent world that continues operating outside the player's
    immediate attention.
-   A screenplay-driven story and mission experience.
-   Player decisions that affect the storyline.
-   Interconnected economic and life-simulation systems.
-   High visual and audio fidelity.

### 3.2 Opening experience

The intended startup experience includes:

-   A loading screen featuring surreal, highly detailed artwork.
-   Artwork that slowly fades out and transitions to another image.
-   A cinematic introduction before the player enters the open world.

The exact loading-screen sequence, art direction, and opening cinematic
remain to be designed.

### 3.3 Exploration and interaction

The intended experience includes:

-   Free exploration of the fictional city.
-   The ability to enter the establishments represented in the game
    world, including examples such as stores, gas stations, restaurants,
    and homes.
-   Broad interaction with people throughout the world.
-   Storyline and missions derived from the supplied screenplay.
-   Player decisions that influence the storyline.

The phrase "all establishments" and the goal of interacting with
"virtually anybody" imply very large content and simulation
requirements. The production team must translate these ambitions into a
defined world inventory, interaction taxonomy, and content scope. The
creator's aspiration should not be silently reduced, but technical and
production implications must be made explicit.

------------------------------------------------------------------------

## 4. Setting, Visual Direction, and Audio

### 4.1 World setting

-   The game map is fictional.
-   Its inspiration is Phoenix, Arizona.
-   Supplied maps and photographs are intended as visual and
    environmental references.
-   The game should create an original city rather than reproduce
    Phoenix exactly.

A formal world bible should define districts, roads, landmarks,
architecture, climate, environmental storytelling, and the relationship
between the fictional geography and the supplied references.

### 4.2 Visual direction

The creator's stated visual direction is:

-   Hyper-realistic.
-   Photorealistic characters.
-   Fictional vehicle manufacturers and brands.
-   Realistic lighting throughout the world.
-   A cinematic, live-action-film appearance.
-   An ambition that viewers should have difficulty distinguishing the
    game from real-life video footage.

The "indistinguishable from reality" goal is an artistic aspiration, not
a guaranteed technical outcome across all scenes, hardware, camera
angles, and platforms. Astra should translate it into measurable visual
targets and representative benchmark scenes.

Areas requiring art and technical direction include:

-   Character faces, skin, hair, clothing, and animation.
-   Architecture, streets, interiors, props, and materials.
-   Vehicles, paint, glass, tires, lighting, and damage.
-   Day/night lighting, shadows, reflections, weather, and atmospheric
    effects.
-   Environmental audio, spatial audio, dialogue, music, and ambient
    sound.

### 4.3 Audio

The creator expects the project to include an appropriate audio
experience, but specific audio assets, music direction, voice talent,
dialogue recording approach, and licensing requirements have not yet
been defined.

------------------------------------------------------------------------

## 5. Narrative, Characters, and Missions

### 5.1 Narrative source

An existing screenplay will provide the foundation for the game's story.
The creator has most of the source files for the characters and intends
to provide relevant materials.

### 5.2 Requirements

-   Adapt the screenplay into playable story content and missions.
-   Preserve the intended identity and narrative role of screenplay
    characters.
-   Support player decisions that affect the storyline.
-   Use scripted dialogue and controlled story behavior for characters
    listed in the screenplay.
-   Avoid allowing generative AI to contradict established story facts
    or undermine authored scenes.

### 5.3 Recommended narrative architecture

Astra should assess a hybrid narrative system:

-   **Core story characters:** authored character profiles, scripted key
    dialogue, story-state rules, controlled memory, and defined
    boundaries for improvisation.
-   **General world population:** more flexible dialogue and behavior,
    constrained by world facts, character context, safety rules, and
    performance budgets.
-   **Story orchestration:** a central system that tracks mission state,
    important decisions, character relationships, and narrative
    continuity.

Branching depth, endings, relationship mechanics, and the precise degree
of player choice are not yet specified. Do not assume multiple endings
unless confirmed by the creator and supported by the screenplay.

------------------------------------------------------------------------

## 6. Open-World Simulation

### 6.1 Persistent world

The creator explicitly wants the world to continue operating when the
player is not interacting with it.

Potential simulation domains include:

-   NPC routines and activities.
-   Traffic and vehicle movement.
-   Businesses and public spaces.
-   Environmental activity.
-   Time-based events and world-state changes.

The precise persistence model remains to be designed. Astra should
distinguish between a world that is conceptually persistent and a
simulation in which every entity is continuously updated at full
fidelity. The latter is likely too expensive computationally. Use
distance-based simulation, levels of detail, event-driven updates, and
persistence rules where appropriate.

### 6.2 Interiors

The creator's requirement is that building interiors be fully
accessible. Examples include stores, gas stations, restaurants, and
homes.

This is a major content-production and optimization requirement. Astra
should estimate:

-   Number and types of buildings.
-   Unique versus reusable interior layouts.
-   Interactive objects and activities per interior type.
-   Streaming, memory, lighting, and performance implications.
-   Required art, prop, animation, and QA effort.

A modular building and interior kit may help scale production while
retaining visual variety. This is a proposed implementation approach,
not a reduction of the stated goal.

### 6.3 Vehicles and traffic

The game requires vehicles and a traffic experience appropriate to a
high-fidelity open world. Vehicle brands are to be fictional.

Vehicle design, handling, physics, damage, customization, ownership,
financing, traffic AI, and pedestrian interaction require detailed
design. The creator has not yet specified the number or categories of
vehicles.

------------------------------------------------------------------------

## 7. AI and LLM Requirements

AI systems are a major identified need. The creator currently pays for a
product/tool described as **"Deep Seek Harness."** The exact product
name, provider, plan, model access, API availability, licensing, and
technical capabilities must be verified before it is selected for
production.

The creator has indicated an intention to find LLMs. No final model
stack has been selected.

### 7.1 Intended AI capabilities

The following are requirements or desired system categories to
investigate:

1.  **General NPC intelligence**
    -   Flexible conversations and context-aware responses.
    -   Distinct personalities and behaviors.
    -   Interaction appropriate to the NPC's role and knowledge.
2.  **Screenplay-character intelligence**
    -   Scripted dialogue for each character identified in the
        screenplay.
    -   Consistent personality and narrative knowledge.
    -   Controlled improvisation, if allowed, without breaking story
        continuity.
3.  **World activity and simulation**
    -   NPC routines and activities.
    -   Business and public-space behavior.
    -   Traffic and other world systems.
    -   Persistent state where appropriate.
4.  **Economic simulation**
    -   Simulated financial institutions and economic actors.
    -   Credit, loans, financing, purchases, investments, and markets.
    -   In-game consequences for financial decisions.
5.  **Mission and story support**
    -   Player choices affecting story state.
    -   AI support that respects authored mission logic and narrative
        constraints.
6.  **World memory**
    -   Appropriate retention of important player actions, NPC
        interactions, and world-state changes.

### 7.2 Important architecture principle

Do not assume that an LLM should directly control every NPC, vehicle,
business, or simulation tick.

A more reliable architecture is likely to combine:

-   Conventional game-engine logic for movement, physics, combat or
    other real-time mechanics, traffic rules, and deterministic
    gameplay.
-   Behavior trees, state machines, planners, or utility systems for
    routine NPC behavior.
-   LLMs for selected language, dialogue, interpretation, and
    higher-level decisions where latency and cost are acceptable.
-   A controlled memory and world-state service.
-   Validation and narrative rules to prevent invalid or contradictory
    actions.

This hybrid approach is a recommendation for evaluation, not a final
architecture decision.

### 7.3 AI engineering questions for Astra

Astra should assess:

-   Which tasks genuinely benefit from LLMs.
-   Which tasks should use conventional game AI.
-   Local inference versus hosted inference.
-   Model licensing and commercial-use rights.
-   API terms, privacy, data retention, and rate limits.
-   Latency and concurrency at realistic player and NPC counts.
-   Cost per player-hour and projected monthly operating costs.
-   Offline behavior and fallback behavior if a model or network service
    is unavailable.
-   Memory architecture, context management, and safeguards against
    hallucinated world facts.
-   Whether "Deep Seek Harness" can be integrated into a production
    game, and what it actually provides.

The game should not depend on an unverified tool or model for critical
functionality.

------------------------------------------------------------------------

## 8. Financial and Economic Gameplay

A distinctive gameplay feature is the ability for players to engage with
realistic financial concepts and systems.

The creator specifically identified:

-   Financial literacy.
-   Building credit.
-   Financing a vehicle versus buying it outright.
-   Investments such as stocks and precious metals.

Potential connected systems to evaluate include:

-   Credit score and payment history.
-   Banking and account balances.
-   Loans, interest, repayment, and financing eligibility.
-   Vehicle purchases and ownership.
-   Stocks and precious-metals markets.
-   Employment and income.
-   Business ownership and operations.
-   Assets, liabilities, and net worth.

These additional systems are proposals for design exploration, not all
confirmed requirements.

All such activities are intended as **simulated in-game systems**. The
brief does not request connections to real financial accounts or
real-money investment services. Astra should keep the game economy
clearly separated from real-world financial services unless the creator
explicitly changes that requirement and legal review is completed.

Astra should propose a coherent economic model that is understandable,
fun, balanced, and internally consistent rather than a collection of
disconnected menus.

------------------------------------------------------------------------

## 9. Platforms, Mode, and Distribution

### 9.1 Confirmed platforms

The creator selected all three:

-   Windows PC.
-   PlayStation.
-   Xbox.

The exact console generations and supported hardware tiers are not yet
specified.

### 9.2 Game mode

-   Single-player.
-   No multiplayer requirement has been stated.

### 9.3 Development operating systems

The creator expects to use:

-   Windows PC.
-   Mac.

The primary development workstation has not been selected. Astra should
recommend a development environment and explain any platform-specific
constraints.

### 9.4 Cross-platform implications

Cross-platform release should be considered early in engine, rendering,
input, save-system, performance, and build-pipeline decisions. Console
certification, platform SDK access, developer program requirements, and
testing hardware must be included in the production plan.

------------------------------------------------------------------------

## 10. Modding and Post-Launch Content

The creator wants both:

-   Mod support.
-   Future downloadable content (DLC).

Astra should propose a sustainable content architecture, including:

-   Data-driven content where practical.
-   Modding tools or documented interfaces.
-   Asset and scripting boundaries.
-   Save compatibility and versioning.
-   Security and platform restrictions.
-   DLC packaging, entitlement, and compatibility.
-   A process for testing community-created content.

Mod support on PC and console may differ substantially. Do not promise
identical mod capabilities across all platforms without confirming
platform policies and technical feasibility.

------------------------------------------------------------------------

## 11. Source Materials and Rights

The creator reports having most source files for characters, a map,
photographs of stores, gas stations, neighborhoods and other town
details, accessories, and other world references. The creator has stated
that they own or have the necessary rights and licenses for all supplied
character files, photographs, music, and source materials.

This is a creator-provided representation and should be verified through
a formal asset and rights inventory before commercial release.

Astra should recommend a source-material intake process that records:

-   File name and format.
-   Description and intended use.
-   Owner or rights holder.
-   License or proof of permission, where applicable.
-   Restrictions, attribution requirements, and expiration dates.
-   Whether the asset is a reference only or may be included in the
    final game.

The screenplay, character materials, reference map, photographs, music,
and other materials should be organized into a controlled project
repository with version history and backups.

------------------------------------------------------------------------

## 12. Technical Direction to Evaluate

### 12.1 Candidate engine

**Unreal Engine 5 is a candidate for evaluation, not a final
selection.**

It may be suitable for the desired high-fidelity visuals, large
environments, streaming, animation, lighting, and console/PC
development. Astra should compare it against relevant alternatives using
a small technical prototype and the actual project requirements.

### 12.2 Core technical subsystems

Astra should produce a proposed architecture covering:

-   World partitioning and streaming.
-   Rendering and performance scalability.
-   Character creation, rigging, animation, and facial performance.
-   Vehicle physics and traffic.
-   NPC behavior and dialogue.
-   Mission and narrative state.
-   Interior and building systems.
-   Audio and spatial sound.
-   Time, weather, and environmental systems.
-   Financial and economic simulation.
-   Save/load and persistent world state.
-   AI model integration, orchestration, and memory.
-   Mod and DLC support.
-   Cross-platform build, testing, and certification.

### 12.3 Performance and reliability

The target is a high-fidelity game on PC and consoles. Astra must define
realistic performance targets for each supported platform and test them
early.

AI features must have explicit latency, availability, cost, and fallback
targets. Critical gameplay should remain functional if a hosted AI
service is unavailable.

------------------------------------------------------------------------

## 13. Budget and Commercial Planning

### 13.1 Current budget status

**Total budget is not yet determined.**

The creator has said they may be able to find the LLMs independently.
This does not eliminate the need to budget for model hosting, inference,
integration, memory, monitoring, and ongoing service costs.

### 13.2 Cost categories to estimate

Astra should create a low/base/high estimate for:

-   Game engineering and technical direction.
-   Environment and prop art.
-   Character art, rigging, and animation.
-   Vehicles and physics.
-   Narrative implementation and mission design.
-   Voice acting, recording, dialogue editing, and audio production.
-   Music and sound effects.
-   AI model access, hosting, inference, orchestration, and monitoring.
-   Hardware, software, storage, and build infrastructure.
-   QA, performance testing, accessibility, and localization.
-   Console development kits and certification.
-   Legal review, rights clearance, and business setup.
-   Marketing, community building, distribution, and launch support.
-   Post-launch support and DLC.

### 13.3 Revenue planning

The initial goal is \$1 million in gross sales. Astra should model
several price points and corresponding unit-sales requirements, then
account for platform fees, refunds, taxes, discounts, marketing, and
other costs.

The project should not treat gross sales as guaranteed revenue or as
profit.

------------------------------------------------------------------------

## 14. Timeline and Production Strategy

### 14.1 Stated target

The creator initially identified a 1--2 year target. However, the
creator explicitly chose to extend the timeline rather than compromise
the vision if the project requires more time.

Therefore:

-   1--2 years is an initial aspiration, not a hard deadline.
-   The release date must be based on validated scope, staffing, budget,
    and technical risk.
-   Quality and essential features take priority over an arbitrary
    deadline.

### 14.2 Recommended phased approach

The following is a proposed planning structure for Astra to refine.

**Phase 1 --- Discovery and feasibility** - Review screenplay and
supplied source materials. - Create a world and narrative bible. -
Inventory assets and verify rights. - Define the minimum technical
architecture. - Identify high-risk features. - Estimate team, budget,
schedule, and operating costs.

**Phase 2 --- Technical prototypes** - Test the selected engine and
target hardware. - Prototype a representative city block. - Prototype
one accessible interior. - Prototype a player character and a screenplay
character. - Test vehicle handling and traffic. - Test NPC dialogue and
memory with a small controlled population. - Test world persistence and
AI fallback behavior. - Test a small financial gameplay loop.

**Phase 3 --- Vertical slice** Build one small but polished playable
section that demonstrates the intended quality and integration of: - A
representative neighborhood. - A player character. - A screenplay
character and story mission. - Several general NPCs. - At least one
vehicle and traffic behavior. - Accessible interiors. - Dialogue and
audio. - A meaningful financial/economic interaction. - Persistent world
activity.

The vertical slice is a validation milestone, not the final scope.

**Phase 4 --- Full production** - Expand the city and its districts. -
Produce the required interiors, characters, vehicles, and activities. -
Implement the screenplay and mission content. - Expand and optimize AI
and simulation systems. - Implement economic gameplay and persistence. -
Build mod and DLC foundations.

**Phase 5 --- Alpha, beta, and certification** - Feature completion and
integration. - Performance and stability optimization. - Gameplay,
narrative, and economy balancing. - Accessibility, compatibility, and
platform testing. - Console certification and release preparation.

**Phase 6 --- Launch and support** - Commercial release. - Monitoring
and patching. - Community and mod support as permitted. - Post-launch
content and DLC planning.

Astra should estimate durations only after reviewing the screenplay, map
scope, content inventory, target platforms, team assumptions, and
prototype results.

------------------------------------------------------------------------

## 15. Major Risks and Reality Checks

Astra should explicitly assess and quantify these risks rather than
gloss over them.

1.  **Scope and scale:** A photorealistic open world with broadly
    accessible interiors and interactions with nearly every person is a
    very large production.
2.  **Schedule:** A complete AAA-scale game across PC and two console
    ecosystems is unlikely to fit a 1--2 year schedule without a
    substantial, experienced team and significant resources. The creator
    has authorized extending the timeline.
3.  **AI operating costs:** Frequent LLM calls across many NPCs can
    create substantial latency and recurring costs.
4.  **AI reliability:** Generative dialogue can contradict story facts,
    produce unsuitable content, or behave inconsistently unless
    constrained and tested.
5.  **Persistent simulation:** Simulating every NPC and business
    continuously at full fidelity is unlikely to be practical. Efficient
    simulation tiers will be necessary.
6.  **Interiors and content volume:** Making every building unique and
    fully interactive has major art, design, memory, streaming, and QA
    costs.
7.  **Cross-platform parity:** High-end PC visuals may not be achievable
    on every console at the same settings. Platform-specific quality
    tiers will be required.
8.  **Modding:** Mod support can affect security, compatibility,
    certification, and update schedules.
9.  **Rights and licensing:** All final assets, music, voice
    performances, software, and AI models must be cleared for commercial
    use.
10. **Commercial uncertainty:** A \$1 million gross-sales target is an
    objective, not a forecast or guarantee.

------------------------------------------------------------------------

## 16. Confirmed Decisions and Requirements

The following items reflect the creator's stated answers and should be
treated as confirmed unless the creator later changes them.

  -----------------------------------------------------------------------
  Area                                Confirmed direction
  ----------------------------------- -----------------------------------
  Project                             Original open-world game, using
                                      major AAA games only as
                                      genre/quality benchmarks

  Story                               Existing screenplay provides the
                                      story foundation

  End goal                            Commercially released game capable
                                      of competing with major AAA titles

  Opening                             Surreal high-detail
                                      fading/transitioning loading
                                      artwork and cinematic introduction

  Exploration                         Broad freedom to explore

  Interactions                        Broad interaction with people and
                                      places

  Interiors                           Fully accessible building interiors

  Distinctive gameplay                Financial literacy and simulated
                                      financial systems

  Visuals                             Hyper-realistic, photorealistic,
                                      cinematic

  Setting                             Fictional city inspired by Phoenix,
                                      Arizona

  Vehicles                            Fictional vehicle brands

  World                               Persistent world that operates when
                                      the player is not interacting

  Story choices                       Player choices affect the storyline

  Game mode                           Single-player

  Platforms                           PC, PlayStation, Xbox

  Development OS                      Windows PC and Mac

  NPC approach                        AI for general world people;
                                      scripted dialogue for screenplay
                                      characters

  AI need                             AI systems identified as a major
                                      missing requirement

  Current AI tool                     "Deep Seek Harness" (exact product
                                      and capabilities to verify)

  Modding/DLC                         Both desired

  Source rights                       Creator states rights/licenses are
                                      held for supplied materials

  Purpose                             Create a new standard for
                                      open-world gaming

  Revenue target                      \$1 million in gross total sales

  Initial timeframe                   1--2 years, but not a hard deadline

  Completion                          Story implemented, world
                                      interactive, major AI operational,
                                      polished/tested, released on all
                                      three platforms

  Compromise                          Extend timeline rather than
                                      sacrifice the vision

  Feedback preference                 Direct, objective truth, including
                                      uncomfortable problems
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. Open Questions Requiring Answers

These are not confirmed and should be resolved during discovery.

### Creative and content scope

-   What is the screenplay's length, structure, and current state?
-   How many main characters and named supporting characters are there?
-   What is the intended player character perspective and customization?
-   What are the game's core activities and gameplay mechanics beyond
    exploration and finance?
-   What content rating and audience are intended?
-   What is the approximate map size, district count, and density?
-   How many buildings, interiors, vehicles, and NPC archetypes are
    required?
-   What are the intended combat, law enforcement, crime, or other
    action systems, if any? Do not assume these from genre comparisons.

### Technical and AI scope

-   What exactly is "Deep Seek Harness," and what plan or API access is
    available?
-   Which LLMs and providers are under consideration?
-   Should AI dialogue work offline, online, or in both modes?
-   What languages must be supported?
-   What are the desired NPC population and simultaneous conversation
    counts?
-   What memory and persistence should individual NPCs retain?
-   What are the required frame rate, resolution, and hardware tiers?
-   Which console generations are targeted?
-   What modding capability is expected on each platform?

### Production and business

-   What funding is available now, if any?
-   Is the creator planning to hire a studio, build an internal team,
    use contractors, or combine approaches?
-   What team members and skills are already available?
-   What is the preferred business model and launch price?
-   What marketing resources and launch strategy are expected?
-   What legal entity, publishing arrangement, and platform
    relationships will be used?

------------------------------------------------------------------------

## 18. Requested Deliverables from Astra

Astra should use this brief to produce the following:

1.  **Feasibility assessment:** What is achievable, what is uncertain,
    and what is not realistic under current assumptions.
2.  **Scope breakdown:** A detailed feature and content inventory,
    separating required features from proposed enhancements.
3.  **Technical architecture:** Recommended engine, AI architecture,
    simulation architecture, data/persistence approach, and
    cross-platform strategy.
4.  **AI model assessment:** Evaluate the current "Deep Seek Harness"
    tool and suitable LLM/model options, including licensing, latency,
    cost, privacy, and integration.
5.  **Prototype plan:** Identify the smallest set of prototypes needed
    to validate the riskiest assumptions.
6.  **Vertical-slice plan:** Define a representative playable section
    and objective acceptance criteria.
7.  **Team plan:** Identify roles, staffing levels, skills, and which
    work can be contracted or automated.
8.  **Budget model:** Low/base/high estimates with one-time development
    costs and recurring operating costs clearly separated.
9.  **Schedule:** A milestone-based schedule based on validated scope,
    not an arbitrary deadline.
10. **Risk register:** Technical, creative, production, legal, platform,
    and commercial risks with mitigations.
11. **Commercial plan:** Pricing and unit-sales scenarios for the \$1
    million gross-sales objective.
12. **Decision register:** Clearly identify which decisions belong to
    the creator and which are recommendations from Astra.

Astra should not silently remove or downgrade confirmed requirements. If
a requirement appears infeasible, Astra should explain why, quantify the
impact, and present alternatives for the creator to decide.

------------------------------------------------------------------------

## 19. Guiding Principle

The goal is not merely to produce a large map or a game populated by AI
characters. The goal is to create a cohesive, believable alternate
reality in which narrative, people, places, vehicles, economics, and
world activity reinforce one another.

**The creator's priority is to establish a new standard for open-world
gaming. Preserve that ambition, be honest about the engineering and
production realities, validate the hardest assumptions early, and extend
the timeline when necessary rather than quietly sacrificing the
vision.**
