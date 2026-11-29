# First Playable Decision Register v1.0

**Status:** Active design register — not approved as implementation baseline  
**Last updated:** 2026-11-28

## 1. Purpose

Track user-confirmed decisions, design defaults, unresolved choices and implementation blockers for the first playable Java + Bedrock mod/world milestone. This register prevents open questions from being silently resolved by assumptions.

## 2. Confirmed user decisions

| ID | Decision | Confirmed value |
|---|---|---|
| D-001 | First playable platforms | Minecraft Java Edition and Bedrock Edition |
| D-002 | First playable content scope | Mod/world bundle |
| D-003 | Long-term product scope | Broad Minecraft content creation, tracked through the feature catalog |
| D-004 | Product interaction | Guided conversation with explicit plan approval |
| D-005 | Interface theme/layout | Hybrid theme, workspace layout |
| D-006 | AI interaction | Text and live voice |
| D-007 | Preview area | Enabled |
| D-008 | Right-side project panel | Hybrid AI-suggested and user-controlled |

## 3. Design constraints accepted for the first milestone

- One project identity and shared manifest; separate Java and Bedrock target profiles.
- Java and Bedrock use independent production adapters, dependency graphs, build/import processes and test evidence.
- Java track may include Java mod, world, datapack and resource pack.
- Bedrock track may include behavior pack/add-on, world and resource pack; Java datapack format is not a Bedrock component.
- Both target tracks must independently pass their required playable acceptance gates before the milestone is called complete.
- A shared gameplay requirement does not imply identical implementation or feature parity.
- No production starts without approval bound to the exact plan and manifest revision.
- All required tests not run are reported as NOT_RUN.
- The first slice is deliberately small; it does not attempt all 232 catalog features.

## 4. Blocking decisions

| ID | Decision required | Why it blocks implementation | Current status |
|---|---|---|---|
| B-001 | Exact Java Minecraft version | Determines APIs, pack formats, dependencies and runtime test target | Open |
| B-002 | Java mod loader: Fabric, Forge or NeoForge | Determines project templates, APIs, build plugins and compatibility | Open |
| B-003 | Exact Bedrock version | Determines pack formats and API support | Open |
| B-004 | Bedrock stable/experimental API policy | Controls feature feasibility and world/device requirements | Open |
| B-005 | First shared gameplay feature set | Required to define concrete mod/add-on behavior and playable map | Open |
| B-006 | Target execution/test environments | Required to prove both deliverables actually load and play | Open |
| B-007 | Development order: sequential or parallel target tracks | Impacts CI, schedule and integration strategy | Open |
| B-008 | Local/cloud/hybrid generation and build execution | Determines security boundary, worker architecture and device requirements | Open |

## 5. Important but deferrable decisions

These do not need to block the first local playable slice if explicitly deferred:
- Initial hosted AI provider list and provider priority.
- Managed provider billing versus bring-your-own-key policy.
- Full team collaboration and custom roles.
- Public marketplace monetization and advanced publishing workflows.
- Full multiplayer/server deployment automation.
- Complete offline AI inference.
- Advanced moderation and community operations.
- Long-term support window for every Minecraft version.

Deferral must not remove the design requirement; it must be recorded as post-slice scope.

## 6. Proposed defaults for review

These are recommendations, not user-confirmed decisions:
1. Use one exact, officially supported Java version and one loader for the initial Java slice.
2. Prefer stable Bedrock APIs for the default path; experimental APIs require explicit opt-in and a separate compatibility warning.
3. Select a small gameplay loop that can be represented in both editions with target-specific implementation.
4. Develop the two target tracks sequentially if parallel testing capacity is unavailable, while retaining both as mandatory milestone deliverables.
5. Use isolated workers for builds and tests; never execute generated code in the control-plane process.
6. Keep the first test environment single-player unless the chosen gameplay feature requires multiplayer.
7. Do not select an AI provider before provider privacy, cost and local/offline behavior are agreed.

## 7. Recommended first gameplay feature selection criteria

The shared gameplay feature should:
- Be visible and understandable in a short play session.
- Have a measurable success/failure condition.
- Be implementable with one Java mod plus a small world and optional datapack/resource pack.
- Have a Bedrock-native equivalent using behavior/resource packs and world content.
- Avoid dependence on experimental APIs unless the user explicitly accepts that risk.
- Be testable in a fresh world with repeatable steps.
- Avoid requiring complex multiplayer, economy, NPC dialogue or advanced simulation for the first slice.

Possible feature families for later selection: custom hostile mob encounter, survival challenge/objective, dungeon/arena progression, environmental hazard, or resource/objective collection loop. These are options only, not selected scope.

## 8. Approval and change policy

A decision is confirmed only when the user explicitly selects it. Recommendations do not count as approval. Any change to target version, loader/API, feature scope, target parity or deliverables requires impact analysis and may require renewed approval of the plan and manifest revision.

## 9. Next decision sequence

Resolve in this order:
1. Shared gameplay feature family and minimum playable loop.
2. Java version and loader, based on current compatibility evidence.
3. Bedrock version and API policy, based on current compatibility evidence.
4. Test devices/environments available for both editions.
5. Sequential versus parallel target development.
6. Local/cloud execution and AI provider policy.

## 10. Implementation boundary

This register records decisions and recommendations only. It does not implement platform adapters, generators, game artifacts or tests. The master coding gate remains closed until the first-slice decisions are resolved or explicitly deferred and the user approves the master baseline.


## 11. Dated compatibility recommendation (not yet approved)

Based on official release information checked on 2026-11-28:
- Proposed Java baseline: Minecraft 26.3 + Fabric.
- Proposed Bedrock baseline: Minecraft 26.60 + stable `@minecraft/server` 2.11.0 where scripting is required.
- Default recommendation: exclude experimental Bedrock APIs from the first playable path.
- Development may proceed sequentially by target, but both target tracks remain required for milestone completion.

Sources and technical caveats are recorded in `docs/FIRST_SLICE_COMPATIBILITY_RECOMMENDATION_2026-11.md`. These are recommendations only. The user must confirm or change the target profiles before implementation.


## 12. User-approved compatibility targets (2026-11-28)

The user explicitly approved the first-slice target profiles:
- **Java Edition:** Minecraft 26.3 + Fabric.
- **Bedrock Edition:** Minecraft 26.60 + stable `@minecraft/server` 2.11.0 where scripting is required.
- **Experimental Bedrock APIs:** disabled for the first playable milestone.

These are confirmed user decisions and supersede the pending recommendations in section 11. Exact toolchain patch versions and runtime prerequisites must still be revalidated at implementation start and pinned from official metadata.

Both target tracks remain mandatory for milestone completion. A sequential development order is acceptable as a schedule proposal, but requires a separate explicit decision if it changes delivery timing.


## 13. Next gameplay decision

The next unresolved decision is the shared gameplay loop. Three cross-edition candidates have been documented:
- Candidate A — The Lost Temple (recommended): three-room dungeon, collect three relic fragments, unlock the central seal and complete the vault.
- Candidate B — Outpost Defense: survive three waves and activate extraction.
- Candidate C — Survival Expedition: gather resources, overcome an obstacle and reach the final camp.

The comparison, target-specific component outline and acceptance criteria are in `docs/FIRST_SHARED_GAMEPLAY_LOOP_DESIGN_V1.md`. No candidate is selected until the user explicitly chooses one.


## 14. User-selected gameplay direction — Zombie Invasion (2026-11-28)

The user selected **Zombie Invasion** and requested a highly detailed design. This resolves the first gameplay-concept choice. The detailed design is recorded in `docs/ZOMBIE_INVASION_GAMEPLAY_DESIGN_V1.md`.

The selected concept is a survival, scavenging and base-defence experience with escalating zombie attacks. The proposed first playable slice is a compact settlement/safehouse scenario with supplies, limited defence repairs, a basic zombie archetype and three escalating attacks.

The following are not yet confirmed by the user: first-map theme, single-player versus cooperative requirement, death/restart rules, exact victory objective, loot randomization, free-form building versus designated repair points, custom weapons in the first slice and target-track development order. Recommended defaults are documented as proposals, not decisions.


## 15. User decision — first-slice player count (2026-11-28)

**Decision: Single-player is sufficient for the first playable slice.**

- First-slice acceptance target: one player.
- Cooperative multiplayer and dedicated-server support: deferred to a later milestone.
- This does not permanently exclude multiplayer from the product roadmap.
- The first-slice architecture should remain reasonably extensible, without implementing multiplayer infrastructure prematurely.


## 16. User decision — first map direction (2026-11-28)

**Decision: Abandoned, expandable town.**

The planned town landmark set includes residential houses, hospital, police station, market, gas station, military checkpoint and underground shelter. The first playable build uses a compact authored subset centred on the safehouse; later districts and fully interactive landmarks are staged expansions.

Detailed map layout and acceptance criteria: `docs/ZOMBIE_INVASION_MAP_DESIGN_V1.md`.


## 17. User decision — Market + Hospital + Police Station (2026-11-28)

**Decision: All three buildings must be functional in the first playable slice.**

- Market: searchable food and general supplies.
- Hospital: searchable medical supplies and at least one usable recovery/medical interaction.
- Police Station: searchable tactical/combat/defence supplies within the approved first-slice combat scope.

These are functional gameplay locations, not decorative shells. The first map scope therefore includes the safehouse, residential section and all three buildings, while remaining compact and authored. The gas station, military checkpoint and underground shelter may remain later-stage landmarks.

Detailed roles, constraints and acceptance requirements: `docs/ZOMBIE_INVASION_MAP_DESIGN_V1.md`.


## 18. Death and restart policy — recommendation only (2026-11-28)

A separate proposal recommends that player death ends the current attempt with a DEFEAT result, then allows the player to manually restart the complete scenario from a clean authored baseline. Restart would reset scenario-owned wave state, zombies, defence points, fixed loot, objectives, radio progression and extraction state without deleting the world save or unrelated user content.

This is **not a confirmed user decision**. The user has not yet approved the death/restart rule. Detailed requirements and acceptance tests: `docs/ZOMBIE_INVASION_DEATH_AND_RESTART_POLICY_V1.md`.


## 19. Zombie roster — proposal awaiting user approval (2026-11-28)

A staged roster proposal has been added in `docs/ZOMBIE_INVASION_ZOMBIE_ROSTER_DESIGN_V1.md`:

- Walker: baseline enemy.
- Runner: fast, less durable pressure enemy.
- Brute: slow, durable breach-pressure enemy.
- Screamer, Exploder, Poisoner, Crawler and Armored variants: deferred candidates.

The proposed first-slice choice is Option C (Walker + Runner + Brute), with strict encounter-budget limits and solo-player balance tests. This is a recommendation only. The user has not yet approved the roster or the inclusion of special archetypes.

The next required decision is to select Option A (Walker only), Option B (Walker + Runner) or Option C (Walker + Runner + Brute). No roster implementation is authorized by this proposal.


## 20. User-approved first-slice zombie roster (2026-11-28)

**Decision: Option C — Walker + Runner + Brute.**

- Walker: baseline common enemy.
- Runner: fast, less durable pressure enemy.
- Brute: slow, durable threat that pressures defence positions.
- Screamer, Exploder, Poisoner, Crawler and Armored variants remain deferred.

The roster scope is approved. Exact health, speed, damage, spawn counts, encounter timings and balance values remain open for implementation-time tuning and repeatable solo-player tests. The approved design is documented in `docs/ZOMBIE_INVASION_ZOMBIE_ROSTER_DESIGN_V1.md`.

This decision does not mean the roster has been implemented or tested in-game.


## 21. Combat and weapon scope — proposal awaiting user approval (2026-11-28)

A cross-edition combat design proposal is recorded in `docs/ZOMBIE_INVASION_COMBAT_AND_WEAPON_SYSTEM_DESIGN_V1.md`. It covers melee and ranged weapon models, optional firearms, ammunition scarcity, reload behavior, damage resolution, zombie-specific counterplay, noise interaction, inventory integration, exploit prevention and Java/Bedrock acceptance tests.

The user has not yet approved whether the first playable slice includes melee only, melee plus non-firearm ranged weapons, or melee plus firearms. Weapon noise, durability and ammunition policy also remain open. No weapon or combat implementation is authorized by the proposal.


## 22. User-approved first-slice combat decisions (2026-11-28)

The user approved the following:
- **Weapons:** Option C — melee weapons and firearms.
- **Weapon noise:** enabled; gunfire generates a bounded event that can alert/investigate nearby zombies.
- **Durability:** enabled; weapons degrade through use.
- **Ammunition:** limited and finite; it must be acquired through gameplay.

Melee remains a viable fallback when firearm ammunition is exhausted. Noise must not spawn unlimited zombies or bypass encounter budgets. Reloading, durability, inventory, death and restart interactions require duplication/loss prevention tests.

Exact weapon catalogue, damage, fire rate, magazine capacity, reload timing, durability values, noise radius, ammunition stack sizes, loot quantities and repair rules remain open for detailed design and balance testing.

Approved scope specification: `docs/ZOMBIE_INVASION_COMBAT_AND_WEAPON_SYSTEM_DESIGN_V1.md`. This approval is a design decision, not evidence of implementation or in-game testing.


## 23. Inventory, scavenging and loot — next design proposal (2026-11-28)

A detailed cross-edition proposal has been added in `docs/ZOMBIE_INVASION_INVENTORY_SCAVENGING_AND_LOOT_DESIGN_V1.md`. It defines the distinct loot identities of Market (food/general supplies), Hospital (medical supplies), Police Station (tactical/defence supplies), residential buildings and safehouse; it also covers finite ammunition, durability, reload integrity, container ownership, scenario reset and acceptance tests.

Recommended first-slice defaults are native Minecraft inventory, no weight/encumbrance system, curated fixed loot, and no custom thirst/infection mechanics. These are recommendations only. Inventory UI, carry limits, safehouse storage, loot variation, hunger behavior and inventory persistence across attempts remain unresolved. No inventory or loot implementation is authorized by this proposal.


## 24. Backpack variety — user-confirmed first-slice requirement (2026-11-28)

The user explicitly stated that multiple backpack varieties must be included. Backpack variety is therefore a **confirmed first-playable requirement**, not an optional future feature or cosmetic-only idea.

The inventory design now proposes distinct small daypack, hiking, tactical, medical and large expedition variants. Their exact capacity, rarity, appearance, loot placement and any specialist effects remain to be balanced. The current proposal uses one equipped backpack with separate slot-based storage, no nested backpacks and persistent contents across ordinary save/load; the final interaction and death/restart behavior still require decisions and tests.

Updated specification: `docs/ZOMBIE_INVASION_INVENTORY_SCAVENGING_AND_LOOT_DESIGN_V1.md`.

This decision authorizes design work only; it does not mean backpack items, storage UI or either edition's add-on/mod have been implemented.


## 25. User-requested injury, amputation and bionic prosthetics system (2026-11-28)

The user requested a comprehensive injury system including bone fractures, cracks and other injuries, with possible limb loss. The user specifically described a progression path where a lost arm can eventually be replaced with a bionic arm, but only after a substantial staged process: finding components, producing required parts and completing assembly/installation. This is recorded as a required design scope; exact injury rules, limb-loss conditions, prosthetic tiers and first-slice availability remain unresolved.

Design specification: `docs/ZOMBIE_INVASION_INJURY_AMPUTATION_AND_BIONIC_PROSTHETICS_DESIGN_V1.md`.

No injury or prosthetic feature is implemented or approved for immediate production by this design entry.

## 26. User-requested staged crafting and workstation progression (2026-11-28)

The user requires broad crafting across the mod and explicitly requires the normal Minecraft Crafting Table to remain the first-stage crafting station. Specialist workstations such as a Weapon Workbench are introduced later through progression. Advanced equipment (including firearms, vehicle systems and bionic prostheses) must not be bypassable through the basic Crafting Table.

Design specification: `docs/ZOMBIE_INVASION_CRAFTING_AND_WORKSTATION_PROGRESSION_DESIGN_V1.md`.

The full workstation list, unlocks, recipes, station placement and which stations are included in the first playable slice remain open for detailed design. This is a design requirement, not an implementation claim.


## 27. User-requested NPC dialogue and fourth-wall narrative (2026-11-28)

The user wants in-game characters to converse with the player and selected characters to break the fourth wall by addressing the player directly. This is recorded as a requested design pillar. Character memory, free-text/voice dialogue, narrative tone, trigger rules and first-slice scope remain open. The design must not imply access to real-world personal data.

## 28. User-requested 3D weapon models (2026-11-28)

The user requires 3D weapon models. The design covers distinct weapon models, supported first/third-person presentation, reload/fire animations and visible compatible attachments. Java and Bedrock require separate target-specific model/animation outputs under a shared logical weapon definition. Exact visual quality and asset pipeline remain open.

## 29. User-requested vehicle manufacturing, modification and mobile living spaces (2026-11-28)

The user wants vehicles manufactured inside factories/facilities and subsequently modifiable. The bicycle is explicitly the simplest starting vehicle. The requested vehicle family includes larger vehicles such as buses. A manufactured bus should be usable as an interior living space. A bicycle may tow a small attached living/cargo module (for example, a compact trailer or small pod); this must not be assumed to be a full-size walk-in caravan. Cars/trucks may support larger caravans/campers in later progression.

The normal Crafting Table remains the initial crafting station; complete vehicles and advanced vehicle assemblies require staged manufacturing facilities. Exact vehicle catalogue, factory access, recipes, interior implementation, towing and balance remain open.

Detailed specification: `docs/ZOMBIE_INVASION_NPC_DIALOGUE_3D_WEAPONS_AND_VEHICLE_MANUFACTURING_DESIGN_V1.md`.

These are design requirements only; no NPC AI, 3D assets, vehicles, factories or interiors are implemented or runtime-tested by this entry.


## 30. User clarification — NPCs address player by chosen name and react to live game state (2026-11-28)

The user clarified that NPCs should naturally use the player's chosen in-game name (example: "Ömer") and comment on actual events and conditions. Example requested lines include "Ömer, böyle olmaz" and a medic saying "Ömer, kemiğin kırılmış" when the game has recorded a fracture.

This is more specific than generic dialogue or fourth-wall breaking. NPCs must receive reliable game-state facts (injuries, resources, vehicle condition, actions and quest history), use the chosen in-game display name naturally, and never invent diagnoses or events. Ordinary NPC dialogue addresses the in-world player; selected fourth-wall characters may separately address the human player directly.

Detailed requirements and acceptance tests are in `docs/ZOMBIE_INVASION_NPC_DIALOGUE_3D_WEAPONS_AND_VEHICLE_MANUFACTURING_DESIGN_V1.md`. This is a design requirement only; no conversational AI or in-game dialogue implementation is claimed.


## 31. User requirement — renewable power, energy storage and fuel infrastructure (2026-11-28)

The user requested a solar power system, wind turbine system, storable energy and gasoline storage. The design expands this into a coherent electricity and fuel infrastructure: solar panels, wind turbines, fuel-powered generators, portable and fixed battery storage, gasoline/diesel containers and tanks, pumps and transfer, electrical distribution, base consumers, power priorities, maintenance and safety risks. It must integrate with base infrastructure, vehicle fuel, the bus mobile base, weather/day-night/season systems, loot and NPC contextual dialogue.

This is a recorded feature requirement. Numerical balance, exact recipes, capacities, rates and detailed implementation choices remain open. See `docs/ZOMBIE_INVASION_POWER_GENERATION_STORAGE_AND_FUEL_INFRASTRUCTURE_DESIGN_V1.md`.


## 32. User-approved expanded zombie apocalypse systems (2026-11-28)

The user explicitly approved adding the following systems to the long-term Zombie Invasion mod scope:
- Water cycle and sanitation: rain collection, wells, treatment, storage, pipes, pumps, distribution, showers, toilets and sewage.
- Base building and operations: free construction, claiming/occupying abandoned buildings, defense, traps, security, and power/water/automation integration.
- Survivors and factions: rescue/recruitment, NPC professions, tasks, schedules, NPC-to-NPC interaction, faction relations, alliances and hostilities.
- World simulation: zombie hordes and base sieges, fire, disease/outbreak events, wildlife and ecology.
- Communications and narrative: radio, research, laboratories and story.
- Player progression and economy: skills, trade, finite stock, scarcity and regional markets.
- Expanded transport: convoys, trains, boats and helicopters, integrated with the existing vehicle/fuel system.

Detailed design proposals and acceptance criteria are recorded in the following documents:
- `docs/ZOMBIE_INVASION_WATER_CYCLE_AND_SANITATION_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_BASE_BUILDING_CLAIM_DEFENSE_AUTOMATION_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_SURVIVOR_NPC_FACTIONS_AND_SETTLEMENT_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_HORDE_FIRE_DISEASE_ECOLOGY_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_RADIO_RESEARCH_AND_STORY_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_CHARACTER_PROGRESSION_AND_ECONOMY_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_EXPANDED_TRANSPORT_NETWORK_DESIGN_V1.md`
- `docs/ZOMBIE_INVASION_CROSS_SYSTEM_INTEGRATION_AND_CONFLICT_AUDIT_V1.md`

Approval applies to inclusion in the long-term design scope, not automatic inclusion in the first playable vertical slice. Detailed balance, feature sequencing, exact recipes, populations, simulation rates, and edition-specific implementation remain open. No implementation or playtest is claimed.


## 33. Multiplayer and online world — design proposal for review (2026-11-28)

Following the user's instruction to continue after the recommendation, an optional multiplayer design proposal was created at `docs/ZOMBIE_INVASION_MULTIPLAYER_COOPERATION_AND_SERVER_DESIGN_V1.md`.

The proposal preserves single-player as a complete mode and defines invite-only co-op, LAN, dedicated servers and future public/community servers; server-authoritative world state; roles and permissions; shared settlements; configurable PvP (recommended default disabled); NPC/faction attribution; death/revival and disconnect handling; multiplayer vehicles/convoys; atomic trade; moderation/privacy; version compatibility; persistence and performance limits.

Important status distinction: the user has not yet explicitly approved multiplayer as a feature requirement or selected its policies. The document is a proposal awaiting review. It does not add multiplayer to the approved feature baseline and does not change the first playable milestone, which remains single-player by default. Java/Bedrock cross-play is not assumed and would require a separate compatibility/bridge project.



## 34. World, regions, biomes and exploration — long-term design proposal (2026-11-28)

A world-scale design proposal has been added at `docs/ZOMBIE_INVASION_WORLD_MAP_BIOMES_AND_EXPLORATION_DESIGN_V1.md`. It expands the existing abandoned-town concept into a connected survival world with urban districts, small towns, villages, farms, forests, mountains, caves, rivers, lakes, coastal areas, ports, transport corridors, airports, military/restricted zones, research facilities and underground complexes.

The proposal uses a hybrid authored/procedural content model, stable region and point-of-interest identifiers, discoverable map knowledge, regional persistence, bounded distant simulation, dynamic world events, region-specific resource distribution and independent Java/Bedrock parity evidence. It also integrates the user's previously requested day/night cycle, seasons, weather, power/water infrastructure, factions, hordes and transport systems.

**User decision recorded in section 35:** the user selected "all" when presented with the three topology choices. The approved long-term architecture combines a large continuous open world, logically connected regional organization, hybrid authored/procedural generation and incremental expansion of existing saves. The region catalogue remains long-term scope; it does not expand the first playable milestone automatically. No world generation or game implementation is claimed.


## 35. User-approved continuous, regional and expandable world architecture (2026-11-28)

The user answered **"Hepsi"** to the three world-topology choices. This is recorded as approval to combine all three into one architecture rather than selecting only one:

1. **Large continuous open world:** the intended experience is one connected world, not a set of unrelated arena maps.
2. **Connected regions:** cities, towns, villages, wilderness, restricted sites and transport corridors are organized into logical geographic and simulation regions. Region boundaries do not inherently mean separate instances or loading screens.
3. **Hybrid generation:** important story areas, major landmarks and critical progression sites are authored and validated; suitable secondary settlements, structures, road events, resource nodes and optional POIs may be deterministically generated.
4. **Incremental expansion:** new regions and content can be added to an existing save while preserving stable identifiers, player construction, discovery, ownership and progression.

The compact abandoned town remains the first playable map. The long-term world catalogue is approved as design scope, not as a requirement to implement every region in the first slice. Technical feasibility, world-size limits, chunk loading, persistence and independent Java/Bedrock validation must be proven before claiming an infinite or fully seamless world.

Detailed architecture and constraints: `docs/ZOMBIE_INVASION_WORLD_MAP_BIOMES_AND_EXPLORATION_DESIGN_V1.md`.

This is a design decision only. No terrain generation, region streaming, world expansion or playable artifact has been implemented or tested.


## 36. Comprehensive ecosystem architecture — design baseline added (2026-11-28)

The user instructed that the ecosystem design be completed as one integrated scope rather than delivered as small isolated topics. A comprehensive design specification has been added:

`docs/ZOMBIE_INVASION_ECOSYSTEM_BIOMES_WILDLIFE_AND_ENVIRONMENT_SIMULATION_DESIGN_V1.md`.

It covers:
- Biomes, habitats, climate bands and region-specific resources.
- Wildlife families, species data, animal behavior, population dynamics and food webs.
- Hunting, trapping, fishing, gathering and harvesting.
- Wild plants, mushrooms, trees, regrowth and reforestation.
- Farming, orchards, greenhouses, soil, crops and livestock.
- Weather, day/night, seasons and their cross-system effects.
- Water quality, pollution, waste and environmental quality.
- Food spoilage, foodborne/waterborne/animal-borne disease and separation from zombie infection.
- Fire, drought, flood, storms, habitat damage and player countermeasures.
- Wildlife/zombie interaction under explicit bounded rules.
- NPC professions and tasks, faction policy, crafting, storage, economy and transport dependencies.
- Active/near/distant simulation fidelity, persistence, shared event contracts, manifest fields and Java/Bedrock parity.

The architecture is approved as the detailed design treatment of the already user-approved long-term wildlife/ecology scope. Exact species roster, balance values, environmental severity and first ecosystem vertical-slice content remain open for later design and testing. The first playable abandoned-town milestone is not automatically expanded. No code, mod, world, entity, asset or runtime test is claimed.


## 37. Integrated dynamic world simulation and resource cycles — design baseline (2026-11-28)

A comprehensive world-scale simulation specification has been added:

`docs/ZOMBIE_INVASION_WORLD_SIMULATION_RESOURCE_CYCLES_AND_DYNAMIC_WORLD_DESIGN_V1.md`.

It integrates the persistent world hierarchy and clock; region state; resource taxonomy and finite-flow accounting; renewable, finite, manufactured and recovered resources; production/consumption; supply chains and logistics; storage and spoilage; regional scarcity and markets; settlement population and needs; factions and diplomacy; regional zombie pressure; environmental feedback; infrastructure networks; player agency; information/radio knowledge; active/near/distant simulation; persistence and save migration; shared event/transaction contracts; and independent Java/Bedrock implementation evidence.

This document consolidates existing user-approved long-term requirements into a world simulation architecture. It does not add every system to the first playable milestone. Calendar scale, resource rates, market curves, population demand, outbreak propagation, simulation budgets and milestone sequencing remain open design/balance decisions. No code, game artifact, runtime test or cross-edition validation is claimed.


## 38. Player journey, campaign and long-term progression — integrated design added (2026-11-28)

A unified progression specification has been added at `docs/ZOMBIE_INVASION_PLAYER_JOURNEY_CAMPAIGN_AND_LONG_TERM_PROGRESSION_DESIGN_V1.md`.

It organizes the long-term player journey into survival, stable safehouse, self-sufficiency, community/regional influence, advanced capability/exploration and world-shaping endgame stages. It defines parallel skill/progression tracks, typed unlocks and prerequisite graphs, soft-lock prevention, quest and settlement-project boundaries, optional narrative structure, persistent player choices, endgame continuity, difficulty/accessibility, reward ownership, NPC work requirements, save migration and Java/Bedrock parity.

This is a long-term design proposal, not user approval of a specific chapter list, ending list, XP model or death/restart policy. The previously proposed three-night extraction scenario remains unapproved as a full campaign structure. The first playable remains the existing bounded abandoned-town vertical slice. No campaign code or playable artifact is claimed.


## 39. Master feature and dependency map added (2026-11-28)

The cross-system map is recorded at `docs/ZOMBIE_INVASION_MASTER_FEATURE_DEPENDENCY_AND_IMPLEMENTATION_MAP_V1.md`. It consolidates feature families, logical dependency layers L0–L12, authoritative subsystem ownership, critical paths, circular-dependency hazards, first-playable versus long-term boundaries, manifest integration, proposed implementation waves and test gates.

The existing 232-feature catalog and traceability matrix remain the granular source of feature IDs and per-feature status. This map does not bulk-mark features designed, approved, implemented or tested. Exact first-playable feature IDs, detailed roster/balance values, per-target feasibility and several milestone choices remain open. This is a design artifact only.


## 40. Feature-level traceability gap assessment (2026-11-28)

A current-state assessment is recorded at `docs/ZOMBIE_INVASION_FEATURE_TRACEABILITY_GAP_ASSESSMENT_V1.md`. The source matrix contains 232 feature records across 18 inventory sections. All 232 remain planned and need traceability review; Java, Bedrock and parity are not assessed for all 232; no feature-level dependency edges, defined acceptance criteria, test cases or evidence records are present in the matrix.

This is a gap report, not a change in approval or implementation status. Existing owner/spec assignments are proposed. Feature-by-feature applicability, requirement provenance, dependencies, acceptance criteria and target-specific mappings must be completed before any matrix status is advanced.


## 41. Foundation compatibility traceability specification (2026-11-28)

A detailed feature-level specification has been added at `docs/ZOMBIE_INVASION_FOUNDATION_COMPATIBILITY_AND_TRACEABILITY_SPEC_V1.md` for BASE-001 through BASE-012.

It defines 12 requirement records, 32 proposed dependency edges, 55 acceptance criteria and 51 test cases, including independent Java 26.3 + Fabric and Bedrock 26.60 + stable Script API 2.11.0 mappings. It also records first-slice runtime boundaries, target-specific dependency resolution, namespaces, configuration/save migration, client/server roles, environment preflight and asset licensing.

This is a detailed design proposal, not a claim that the 12 features are implemented or runtime-verified. Exact toolchain pins and target environment checks remain required at implementation start. The machine-readable feature matrix has not been advanced until dependency-edge and target-status semantics are formalized.
## 42. Foundation feature traceability matrix v1.2.0

## 43. QA and delivery feature traceability (2026-11-28)

A second traceability batch has been added in `docs/ZOMBIE_INVASION_QA_BUILD_AND_DELIVERY_TRACEABILITY_SPEC_V1.md`, covering QA-001..QA-018 and SHIP-001..SHIP-012.

The current matrix v1.2.0 now records:
- 42 mapped features (BASE 12 + QA 18 + SHIP 12).
- 190 features still requiring traceability review.
- 115 feature-specific acceptance criteria and 110 unique test case IDs.
- 95 proposed feature-to-feature dependency edges.
- A static topological check of the 232-node feature graph found no cycle in this revision.
- Java, Bedrock and parity remain `not_assessed` for all 232 features.
- All 232 implementation statuses remain `not_implemented_verified`; no runtime evidence was added.

The DAG check verifies only the recorded graph structure. It does not test generated code, Minecraft runtime behavior, target compatibility or actual builds. Dedicated-server and multiplayer test definitions remain future/conditional gates, not first-playable scope.


## 44. Player, item and crafting feature traceability (2026-11-28)

A third feature-mapping batch is recorded in `docs/ZOMBIE_INVASION_PLAYER_ITEMS_CRAFTING_TRACEABILITY_SPEC_V1.md`, covering PLY-001..PLY-014, ITEM-001..ITEM-016 and CRAFT-001..CRAFT-010.

Current matrix v1.2.0 state:
- 82 mapped features: BASE 12, QA 18, SHIP 12, PLY 14, ITEM 16 and CRAFT 10.
- 150 features remain in traceability review.
- 195 feature-specific acceptance criteria and 190 unique test case IDs are recorded.
- 161 proposed feature-to-feature dependency edges are recorded.
- The full 232-node graph passed a static topological cycle check in this revision.
- Java, Bedrock and parity remain `not_assessed` for all 232 features.
- All implementation statuses remain `not_implemented_verified`; no runtime/build/test evidence was created.

The mapping preserves unresolved decisions: death/restart policy, encumbrance, exact hunger/thirst rates, character creation scope, item/recipe quantities, loot weights and first-slice farming scope. The graph check validates only the declared dependency DAG; it does not validate gameplay or Minecraft APIs. The 40 features are mapped for design traceability, not all automatically included in the first playable milestone.


## 45. Combat, entity and NPC feature traceability (2026-11-28)

A fourth mapping batch is recorded in `docs/ZOMBIE_INVASION_COMBAT_ENTITY_NPC_TRACEABILITY_SPEC_V1.md`, covering COM-001..COM-012 and ENT-001..ENT-018.

Current matrix v1.2.0 state:
- 112 mapped features: BASE 12, QA 18, SHIP 12, PLY 14, ITEM 16, CRAFT 10, COM 12 and ENT 18.
- 120 features remain in traceability review.
- 255 feature-specific acceptance criteria and 250 unique test case IDs are recorded.
- 225 proposed feature-to-feature dependency edges are recorded.
- The full 232-node graph passed a static topological cycle check in this revision.
- Java, Bedrock and parity remain `not_assessed` for all 232 features.
- All implementation statuses remain `not_implemented_verified`; no build, import, runtime or gameplay evidence was created.

The mapping preserves scope boundaries: Walker/Runner/Brute and melee/firearms are approved first-slice decisions; explosives, PvP, exact boss roster, special zombie variants, multiplayer and dedicated-server support remain optional, unresolved or later-stage. NPC dialogue is required to read actual game state and must not invent injuries or diagnoses. The graph check validates only the recorded dependency structure.


## 46. World and structure feature traceability (2026-11-28)

A fifth mapping batch is recorded in `docs/ZOMBIE_INVASION_WORLD_STRUCTURE_TRACEABILITY_SPEC_V1.md`, covering WORLD-001..WORLD-017 and STRUCT-001..STRUCT-010.

Current matrix v1.2.0 state:
- 139 mapped features: BASE 12, QA 18, SHIP 12, PLY 14, ITEM 16, CRAFT 10, COM 12, ENT 18, WORLD 17 and STRUCT 10.
- 93 features remain in traceability review.
- 309 feature-specific acceptance criteria and 304 unique test case IDs are recorded.
- 277 proposed feature-to-feature dependency edges are recorded.
- The full 232-node graph passed a static topological cycle check in this revision.
- Java, Bedrock and parity remain `not_assessed` for all 232 features.
- All implementation statuses remain `not_implemented_verified`; no world generation, pack import, runtime or gameplay evidence was created.

The approved topology is a continuous regionally organized world with authored landmarks and deterministic procedural expansion. This does not prove that both editions expose equivalent runtime terrain-generation APIs. The design explicitly retains authored/prebuilt world bundles as a fallback, keeps first playable compact, and protects player-built/discovered state during expansion.


## 47. Complete 232-feature traceability mapping (2026-11-28)

The full 232-feature traceability pass is recorded in `catalogs/feature-traceability-matrix.v1.json` v1.3.0. All 232 feature IDs are now mapped to requirement IDs, feature-specific acceptance criteria and test case IDs.

Verified matrix totals:
- 232/232 features mapped for design traceability; 0 remain in `needs_traceability_review`.
- 495 acceptance criteria and 490 unique test case IDs.
- 486 proposed feature-to-feature dependency edges.
- All 232 feature nodes passed static graph validation: unique edge IDs, valid endpoints, no self-edges, unique acceptance/test IDs and a successful topological sort with no dependency cycle.
- Java coverage: 232 `not_assessed`; Bedrock coverage: 232 `not_assessed`; parity: 232 `not_assessed`.
- Implementation: all 232 remain `not_implemented_verified`; evidence records: 0.

This closes the feature-level design traceability gap, not implementation or compatibility. The 486 edges remain proposed, not approved. The test cases are specifications, not executed tests. Exact toolchains, target builds, imports, runtime gameplay and manual playtests are still required before any feature can advance to implemented/built/tested. The first playable scope remains separately bounded; long-term feature mapping does not put every feature into the first release.


## 48. Implementation readiness and code entry gate (2026-11-28)

The implementation gate is defined in `docs/ZOMBIE_INVASION_IMPLEMENTATION_READINESS_AND_CODE_ENTRY_GATE_V1.md`.

It records the current state as design traceability complete but not ready for full playable implementation. The remaining blockers are: (1) freeze exact first-playable feature IDs in a revisioned manifest; (2) revalidate/pin Fabric and Bedrock toolchains; (3) identify actual test runtimes/devices for both editions; (4) select local/cloud/hybrid build execution and sandbox workflow; and (5) resolve gameplay policies only if they are included in the first slice.

The document proposes W0–W7 for the first playable and W8–W9 for long-term expansions. It does not start source-code implementation or claim a playable mod. Existing user-approved targets and gameplay decisions remain unchanged.


## 49. First-playable specification consolidation (2026-11-28)

The first-playable specification now consolidates the explicit user-approved Zombie Invasion requirements: Java 26.3 + Fabric, Bedrock 26.60 + stable Script API 2.11.0, experimental APIs off, single-player, abandoned expandable town, functional Market/Hospital/Police Station, Walker/Runner/Brute, melee + firearms, bounded gunfire noise, durability, finite ammunition, backpack variety and staged crafting with vanilla Crafting Table first.

The consolidated scope is in `docs/FIRST_PLAYABLE_VERTICAL_SLICE_SPEC_V1.md` sections 22–23. Exact first-slice feature IDs and additional survival/medical/crafting details still need a revisioned manifest freeze; long-term systems do not automatically enter the first release.


## 50. Current target toolchain research (2026-11-28)

Current documentation research is recorded in `docs/ZOMBIE_INVASION_TARGET_TOOLCHAIN_COMPATIBILITY_RESEARCH_2026-11.md`.

- Java 26.3: current Fabric Develop selector recommends Loader 0.20.1, Loom 1.19-SNAPSHOT and Fabric API 0.166.0+26.3; Java runtime baseline is 25+. Gradle wrapper version remains unresolved pending the chosen Loom build. These are compatibility candidates, not a completed project build.
- Bedrock 26.60: the official 2026-10-27 changelog confirms stable `@minecraft/server` 2.11.0. Experimental APIs remain disabled. Pack format and actual import/load remain unverified.
- The manifest records these candidates and keeps build verification false. Java and Bedrock runtime tests remain separate and not run.

No implementation or compatibility pass is claimed.


## 51. Project Manifest v2 draft and review

The draft manifest is `schemas/zombie-invasion.project-manifest.v2.draft.json`; its review and structural validation record is `docs/ZOMBIE_INVASION_PROJECT_MANIFEST_V2_DRAFT_REVIEW_V1.md`.

The draft has 18 project requirements, 9 proposed components, 8 unresolved component dependency edges, 14 target-specific validation plans and 8 planned deliverable definitions. It contains 84 candidate first-slice feature IDs, all present in the 232-feature catalog. The candidate list is explicitly `proposed_not_approved`; the manifest has no approval records or test evidence. Production remains blocked until the user approves the exact feature-ID scope and remaining implementation prerequisites.


## 52. Readable first-slice feature scope review

The 84 candidate feature IDs are expanded by family and rationale in `docs/ZOMBIE_INVASION_FIRST_SLICE_FEATURE_SCOPE_REVIEW_V1.md`. This is a readable review aid only; every candidate remains `proposed_not_approved`. The user must approve or revise the exact list before production.


## 53. Two-tier first-slice scope and dependency closure (2026-11-29)

The proposed 84 candidate feature IDs are divided into:
- Tier A minimum playable vertical slice: 72 IDs.
- Tier B expanded first release: 12 IDs.

Full food/thirst and day/night modules are proposed for Tier B; this is a sequencing proposal only and does not cancel the confirmed project requirements. Vanilla Crafting Table remains the first crafting stage; specialist workstations are Tier B.

The new specification is `docs/ZOMBIE_INVASION_FIRST_SLICE_TWO_TIER_SCOPE_AND_GATES_V1.md`. Its dependency closure audit identifies 25 proposed incoming edges from feature IDs outside the 84 candidates. The external prerequisites must be promoted or explicitly covered by bounded, tested sub-capabilities before the scope can be frozen. The manifest remains unapproved and no implementation has started.


## 54. Proposed external dependency dispositions (2026-11-29)

The two-tier scope document now contains a proposed disposition for all 25 incoming dependency edges from outside the 84 candidate IDs. Recommendations distinguish bounded first-slice support (single-player integrated runtime, pinned dependencies, limited materials, one Overworld, one authored town, minimal workstation interfaces) from non-applicable long-term systems (custom block families where vanilla blocks suffice, skill trees, NPC dialogue/reputation, vehicles).

This is analysis only: 25/25 edges have a proposed treatment, but 0 dispositions are user-approved, 0 project-scoped manifest overrides exist, and 0 target-specific evidence records exist. Dependency closure is not yet complete. The user must approve the treatments or promote the corresponding feature IDs before scope freeze.


## 55. Machine-readable scope map (2026-11-29)

Created `schemas/zombie-invasion-first-slice-scope-map.v1.json` as a separate, machine-readable review artifact. It records all 84 candidate IDs, the 72/12 Tier A/Tier B partition, all 25 incoming dependency edges from 13 external feature IDs, and proposed dispositions for those external prerequisites.

It references manifest revision 1 and its current digest without changing the manifest or global feature matrix. All dispositions remain `proposed_not_approved`; there are zero approvals and zero target evidence records.


## 56. Java/Bedrock technical feasibility assessment (2026-11-29)

Created `docs/ZOMBIE_INVASION_JAVA_BEDROCK_TECHNICAL_FEASIBILITY_MATRIX_V1.md` and companion `schemas/zombie-invasion-java-bedrock-feasibility.v1.json`.

The assessment maps all 84 candidate IDs (72 Tier A, 12 Tier B) to both target adapters:
- Java Edition 26.3 + Fabric.
- Bedrock Edition 26.60 + stable `@minecraft/server` 2.11.0, experimental APIs disabled.

Architecture rule: shared engine-agnostic gameplay contracts and state machines; separate Java and Bedrock implementations; parity measured by scenario outcomes, not shared source or pixel-identical UI.

High-risk prototype gates: Bedrock backpack storage/UI, firearm aiming/recoil and hit behavior, custom HUD/map presentation, entity AI tuning, persistence/migration and clean package import. The assessment contains 8 proposed prototype gates; none has been run. The manifest remains unapproved, and no feature implementation or target evidence is claimed.


## 57. Shared gameplay contracts and adapter interfaces (2026-11-29)

Created:
- `docs/ZOMBIE_INVASION_SHARED_GAMEPLAY_CONTRACTS_AND_PLATFORM_ADAPTER_INTERFACE_V1.md`
- `schemas/zombie-invasion-shared-gameplay-contracts.v1.schema.json`

The contracts cover zombie archetypes, weapons, items/storage policy, player survival state, world scenario state, POI records, normalized gameplay events and target evidence. They define server authority, deterministic event handling, idempotency, schema versioning, migration and semantic parity fixtures.

This is a design/schema artifact only. No Java/TypeScript implementation, schema-validator run, package build or in-game test is claimed.


## 58. Prototype test plan and cross-edition acceptance criteria (2026-11-29)

Created:
- `docs/ZOMBIE_INVASION_PROTOTYPE_TEST_PLAN_AND_CROSS_EDITION_ACCEPTANCE_V1.md`
- `schemas/zombie-invasion-prototype-test-plan.v1.json`

The plan defines 8 prototype gates and 62 test cases: 42 critical, 19 major and 1 minor. Each case targets Java 26.3 + Fabric and Bedrock 26.60 + stable API 2.11.0 independently. Coverage includes zombie AI, melee/firearms/ammo/noise, backpack inventory integrity, vanilla-compatible crafting/loot, player/POI persistence, HUD, clean packaging and the three required landmarks.

All 62 cases remain `not_run`; executed/passed/failed/blocked counts are zero. This is a test design, not runtime evidence. Manifest revision 1 remains unapproved.


## 59. Prototype test case traceability closure

The 62-case test plan now carries case-level links to feature IDs, requirement IDs, acceptance criteria IDs, existing catalog test-case IDs and primary specification paths. All case mappings remain within the 84 candidate IDs; no test was mapped to an out-of-scope feature. This is reference traceability only: target coverage remains not assessed and all runtime tests remain not run.



## 60. Automated test execution and evidence pipeline architecture (2026-11-29)

Created `docs/ZOMBIE_INVASION_AUTOMATED_TEST_EXECUTION_AND_EVIDENCE_PIPELINE_SPEC_V1.md`.

The proposed architecture separates the shared test catalog/fixtures/orchestrator/normalizer/evidence model from the Java and Bedrock execution runners. Java stages cover schema/static checks, unit tests, pinned Fabric compilation, integration/GameTest feasibility, clean JAR installation and save/reload. Bedrock stages cover pack JSON/manifests, TypeScript and stable API allowlist checks, unit tests, clean BP/RP import, in-world harness and save/reopen. The exact Bedrock in-world automation environment remains unresolved.

The design requires immutable per-attempt evidence, artifact hashes, exact toolchain versions, deterministic fixtures, explicit blocked/failed states and semantic parity only after both target results exist. All runners and workflows remain unimplemented; no test execution or parity evidence is claimed.



## 61. Machine-readable test execution evidence schema

Created `schemas/zombie-invasion-test-execution-evidence.v1.schema.json` and linked it from the automation pipeline specification. It defines one target-specific test attempt with run/case identity, fixture and seed, runtime versions, assertion outcomes, normalized state, artifact SHA-256 values, failure category, retry linkage and evidence-integrity flags.

The file parses as JSON. A formal JSON Schema validator has not been run, and no real test evidence record has been produced. This schema is a draft, not proof of execution.


## 62. Feature-level Java/Bedrock compatibility decisions (2026-11-29)

Created `docs/ZOMBIE_INVASION_FEATURE_LEVEL_JAVA_BEDROCK_COMPATIBILITY_DECISIONS_V1.md` and its machine-readable companion `schemas/zombie-invasion-feature-platform-decisions.v1.json`.

The register classifies all 84 candidate feature IDs individually against Java 26.3 + Fabric and Bedrock 26.60 + stable Script API 2.11.0. Current design counts: Java 67 supported candidates, 5 blocked/unverified, 12 Tier B deferred; Bedrock 55 supported candidates, 4 requiring a platform-native alternative, 13 blocked/unverified, 12 Tier B deferred. These are design dispositions, not runtime support claims. Every feature remains `not_proven`; zero features have verified parity.

Highest-risk gates include Bedrock backpack/container storage, Bedrock combat input/aim/recoil, custom UI parity, specialist crafting interfaces, persistence and runtime automation. Tier A/Tier B assignments remain proposed and unapproved. The feature catalog's broad target coverage remains `not_assessed`; this register does not silently upgrade catalog status or approve the manifest. No source implementation or runtime test was performed.


## 63. Deterministic prototype fixture catalog

Created `docs/ZOMBIE_INVASION_PROTOTYPE_FIXTURE_CATALOG_V1.md` and `schemas/zombie-invasion-prototype-fixtures.v1.json`. The catalog links all 62 existing cases to eight isolated gate fixture profiles, per-case stable fixture IDs and deterministic harness seeds. Nominal target executions are 124 (each case independently on Java and Bedrock).

The fixture catalog preserves unresolved values rather than inventing gameplay balance: zombie tuning, weapon values, backpack capacity, recipe/loot definitions, POI coordinates, HUD thresholds and exact toolchain/runtime remain open. Existing concrete test baselines (including P02-02 ammunition and P03-02 item conservation) are retained. All cases remain `not_run`; no fixture world or runtime evidence was generated.


## 64. Bedrock 26.60 stable API constraint audit

Added `docs/ZOMBIE_INVASION_BEDROCK_STABLE_API_CONSTRAINT_AUDIT_V1.md` and feature-level `bedrock.platform_constraints` metadata in the decision register. The review excludes beta `playerItemAttackEntity` and `BlockRecipeProcessingComponent`, experimental entity storage, experimental container-title support and experimental collision-box syntax. It requires strict 26.60 entity/AI JSON validation before pack import.

The resulting blockers are explicit: Bedrock backpack storage and combat input/hit validation need stable-API prototypes; UI must use a supported native alternative rather than assume arbitrary Java-like HUD/container behavior. Stable WorldClock APIs are a possible future candidate, not an approval of Tier B day/night. No runtime test or pack import was performed.


## 65. Fabric 26.3 build-toolchain pinning follow-up

The toolchain research now records the current official selector values (Loader 0.20.1, Loom 1.19-SNAPSHOT, Fabric API 0.166.0+26.3), the separately published stable Loom 1.19 release, and the correct modern plugin ID family `net.fabricmc.fabric-loom` for Minecraft 26.1+. Official Fabric documentation does not state one exact Gradle wrapper version for the current selector combination. Gradle therefore remains unresolved; the earlier unofficial 9.7.1 report was tied to an older Loom/API combination and is not accepted as a pin.

A minimal isolated toolchain proof is required before production code entry. No production source was changed and no build was run.


## 66. Master design closure register

Created `docs/ZOMBIE_INVASION_MASTER_DESIGN_CLOSURE_REGISTER_V1.md` and `schemas/zombie-invasion-design-closure-register.v1.json`. The register consolidates 23 open decisions: 12 require explicit user decisions, 7 require target/toolchain/runtime proof, and 4 require design resolution. It includes exact closure evidence and the gates each decision blocks.

The register does not close or approve any decision. Manifest revision 1 remains `not_approved`; the 84 candidate IDs and 72/12 tier split remain proposals. Production code remains unauthorized. The register's recommended order is scope/dependency closure, critical cross-edition proofs, minimum gameplay fixture values, contract freeze, then manifest approval.


## 68. External dependency closure review

Added `docs/ZOMBIE_INVASION_EXTERNAL_DEPENDENCY_CLOSURE_REVIEW_V1.md` and `schemas/zombie-invasion-external-dependency-closure.v1.json`. All 25 incoming edges now have a reasoned proposed disposition: 4 Studio QA pipeline requirements, 12 bounded sub-capabilities, 3 split/bounded capabilities and 6 conditional/non-applicable edges.

Key boundaries: single-player runtime only; Studio QA remains in the Studio rather than the mod; materials are limited to first-slice recipes/loot; the authored town does not imply a procedural city engine; vehicle/NPC dependencies remain conditional. None of these proposals are approved. The canonical scope map and manifest are unchanged.
