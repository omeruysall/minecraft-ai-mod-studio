# Zombie Invasion — Environmental Succession, Structural Aging and Whole-Tree Forestry Design V1

**Document ID:** ZI-ENV-SUCCESSION-001  
**Version:** 1.0  
**Date:** 2026-12-01  
**Status:** DESIGN PROPOSAL — CORE USER REQUIREMENTS RECORDED; DETAILED RULES NOT APPROVED; NOT IMPLEMENTED  
**Targets:** Java Edition 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Related design:** `docs/ZOMBIE_INVASION_WORLD_SIMULATION_OFFLINE_REGION_PROGRESSION_DESIGN_V1.md`, `docs/ZOMBIE_INVASION_ECOSYSTEM_BIOMES_WILDLIFE_AND_ENVIRONMENT_SIMULATION_DESIGN_V1.md`  
**Machine-readable contract:** `schemas/zombie-invasion-environmental-succession.v1.json`

> User-confirmed requirements: a time-passing world with buildings that visibly age, decay, become mossy/overgrown or collapse; large, dense forests; all supported tree types can grow; trees fall as whole trees rather than requiring the player to break each trunk block. The detailed rates, species profiles, physics fidelity and milestone placement remain open. This is a design, not an implementation or a claim of target API proof.

## 1. Design intent

The world should visibly remember time. Abandoned buildings become weathered, damp, moss-covered, overgrown and structurally unsafe. Forests should feel mature and dense, with large trees and species-specific growth forms. A tree felled by the player should behave as one coherent tree-felling event, not as a long sequence of unrelated trunk-block breaks.

The system must be inexpensive. It must not continuously tick every building, leaf, moss patch or tree in the world. It uses region-level environmental summaries, sparse persistent object records, deterministic transitions and event-driven visual updates.

Three quality goals govern the design:
- **Visible change:** the player can recognize long-term environmental succession.
- **World integrity:** decay, collapse, tree growth and felling preserve stable identity and resource accounting.
- **Low overhead:** distant content advances as compact data; detailed block/entity work occurs only near the player or at meaningful events.

## 2. Environmental time model

Use the shared logical World Clock and region simulation cursor. Do not independently create a second clock. Every environmental transition declares its ruleset revision and the logical interval it covers.

Environmental processes are evaluated in coarse intervals, not per game tick:
- building weathering and structural condition;
- moss, lichen, damp and vegetation succession;
- tree growth and forest regeneration;
- fallen tree decomposition and ground cover;
- storm, fire, disease, drought and flood damage.

Exact interval length is configurable and unresolved. It must be chosen after performance profiling and playtesting, not hardcoded as an untested universal rate.

For unloaded regions, calculate a bounded transition from the last environmental cursor to the current logical time. Use a deterministic seed and region summary. For loaded regions, update only objects whose conditions crossed a meaningful threshold. Avoid repeated block scans.

## 3. Building aging, weathering and collapse

### 3.1 Per-building condition record

Each tracked structure/site may store a compact record:
- stable structure/site ID and generation revision;
- material composition summary and structural class;
- construction/last-repair logical time;
- condition score or discrete condition stage;
- moisture exposure, weather exposure and vegetation pressure bands;
- critical support/roof/wall integrity flags;
- occupied/claimed/maintained status;
- collapse eligibility and last evaluation cursor;
- player modifications and protected/immutable components.

Do not create a durable record for every decorative block. Use structure-level summaries plus sparse exception records for player changes and critical load-bearing elements.

### 3.2 Visible aging stages

Proposed stages (visual states are data-driven; exact thresholds and elapsed time are unresolved):
1. **Maintained:** intact surfaces and stable structure.
2. **Weathered:** faded, stained, chipped or discoloured materials.
3. **Neglected:** broken fixtures, cracked surfaces, damaged doors/windows, roof leaks.
4. **Overgrown/damp:** moss, lichen, vines, roots, wet staining and vegetation intrusion where climate allows.
5. **Structurally unsafe:** sagging roof, failed floor/beam segments, blocked access, localized falling debris.
6. **Collapsed/ruined:** partial or full collapse only where the structure's support model and collapse policy permit it.

Not every building must pass every stage. Climate, material, exposure, maintenance, fires, floods, nearby vegetation and previous damage influence the path. Stone, timber, metal, concrete and composite structures require different deterioration profiles.

### 3.3 Collapse must be controlled

Do not randomly delete a whole building. Collapse is a structural event:
- evaluate support dependencies and protected load-bearing elements;
- select a bounded affected section from a deterministic seed;
- preserve salvageable materials through a one-time debris/loot ledger;
- update navigation, collision, interior access and POI state;
- create dust/noise and threat attraction only as explicit events;
- prevent collapse from duplicating loot or destroying protected player construction;
- record the collapse event and resulting structure revision.

Player-built or claimed buildings should not collapse merely because a timer elapsed. They require explicit exposure/damage thresholds and a player-configurable maintenance/repair option. Critical story sites and functional landmarks can be protected by authored rules. A world-setting or per-structure policy should distinguish ambient decay from player-agency damage.

### 3.4 Player restoration and maintenance

Players may repair, reinforce, weatherproof, drain, clean moss, remove vines, replace roofs/windows and maintain supports using appropriate materials/tools. Maintenance should slow or reverse selected condition effects, but must not magically restore missing structural material. Repair consumes inputs and commits through the item/resource transaction system.

## 4. Moss, lichen, damp and vegetation succession

Moss and lichen are environmental overlays, not independent high-frequency entities. Their spread depends on:
- biome/climate and temperature band;
- shade/sunlight exposure;
- moisture/rainfall and nearby water;
- surface material and orientation;
- pollution, fire and disturbance;
- elapsed logical time.

Use sparse patches, decals/variants or batched block updates where supported. Avoid scanning every block on every interval. A region stores a compact environmental potential map or coarse habitat bands; only eligible surfaces near loaded areas are materialized as detailed visuals.

Vines, roots, shrubs and saplings can colonize neglected structures. Roots may damage weak masonry or foundations only through a declared structural transition; they must not silently grief player builds. Moss/lichen is cosmetic unless a specific, balanced wetness/slipperiness mechanic is explicitly approved.

## 5. Whole-tree model and tree identity

### 5.1 Tree as one logical object

A tree is a logical organism with a stable tree ID, species profile, root/anchor position, trunk geometry, branch/leaf canopy descriptor, age/growth stage, health, environmental inputs, seed lineage and persistent player/world modifications.

The visible tree may be rendered using vanilla-compatible blocks or target-specific structures, but its logical identity is not inferred by scanning every block at every tick. Tree geometry is generated from a deterministic species profile and growth seed. Player edits become sparse overrides.

### 5.2 Species diversity and large mature trees

Every supported tree species receives a profile describing:
- mature height and canopy width ranges;
- trunk taper, branching pattern and root spread;
- growth rate and age stages;
- light, water, soil and temperature preferences;
- regeneration/seed dispersal rules;
- wood, branch, leaf and sap resource yields;
- wind/storm resistance and decay behavior.

Large mature trees are required as a world-design outcome. Mature oak/meşe can become exceptionally tall and broad, with old-growth variants and irregular crowns. Other tree types also receive their own large forms; they should not all be identical scaled copies. Species-specific maximum size and generation envelopes remain configurable and must respect target block/build-height constraints.

### 5.3 Forest density and composition

Support sparse groves, mixed woodland, dense forest, old-growth forest, regenerating forest and damaged/burnt forest. Density is controlled by biome, soil, moisture, light competition, seed availability, disturbance history and authored map rules.

Dense forests should create meaningful traversal and visibility differences, habitat, resource opportunities and threat concealment. They must also preserve navigable corridors, prevent pathological trunk overlap, respect terrain/slope and avoid filling every biome uniformly.

Procedural forest generation is deterministic from region seed and generation revision. Once generated, player-cut trees, planted saplings, fires, roads and clearings persist; unloading or revisiting a region must not regenerate removed trees.

## 6. Tree growth without per-tick block work

Tree growth is stage-based and event-driven:
1. seed/sapling establishes at a valid soil/light/moisture location;
2. logical time accumulates under species-specific conditions;
3. a growth interval evaluates whether a threshold is crossed;
4. the tree's logical dimensions and growth stage advance;
5. only changed geometry is materialized near loaded regions;
6. a region summary is updated for canopy, biomass and density.

Growth may pause or slow due to drought, winter, shade, poor soil, damage or competition. Exact growth speed and mature age are unresolved. The system should not instantly replace a harvested mature tree. Regrowth is a long-term process with explicit seedling/sapling stages.

For unloaded regions, update tree age, health and expected growth stage in aggregate or compact tree records. Materialize the final geometry only when the region is loaded, using the same deterministic growth outcome.

## 7. Whole-tree felling behavior

When the player breaks a recognized trunk segment:
- identify the logical tree ID through a precomputed block-to-tree index or bounded local lookup;
- validate that the struck block belongs to a felling-eligible tree and that the tool/action can fell it;
- compute the fall direction from strike position, player/tool impulse and collision constraints;
- generate one felling event with a stable idempotency key;
- animate the tree as a coherent fall where the target runtime supports it;
- convert trunk, branches and leaves into a bounded set of physical/logical drops;
- apply collision damage only if a separately approved mechanic exists;
- mark the tree felled exactly once and update the forest biomass/clearing state.

The player should not have to break each trunk block individually. The logical result is a single tree-felling action. The visual may use a temporary falling-tree representation, a staged block transformation, or another target-specific technique; no exact implementation is assumed until proven on Java and Bedrock.

### 7.1 Resource accounting

A felled tree produces a species- and size-dependent yield. To avoid item floods:
- use bundled logs/wood stacks or a bounded drop manifest;
- branch/leaf/sap/seed by-products have caps;
- leaf decay and sapling drops follow deterministic rules;
- all drops are committed once;
- unloaded trees do not drop physical items until a relevant player interaction/harvest event occurs.

Tree felling must not duplicate wood when interrupted, reloaded or replayed. Player-built tree-like structures and custom builds must not be mistaken for natural trees; only registered tree IDs or validated species structures are eligible.

## 8. Falling-tree physics and safety budget

A full rigid-body simulation for every branch is unnecessary. The proposed hierarchy:
- distant/unloaded felling: resolve directly to a committed fallen-tree/resource state;
- loaded ordinary tree: use a single bounded falling-tree proxy/animation;
- exceptional large tree: optional staged trunk/canopy visual with a strict entity/time budget.

Avoid spawning one physics entity per log or leaf. Fall direction and obstruction resolution should use a bounded collision query. If a platform cannot support the same animation, it may use a shorter target-specific visual, but the canonical outcome (tree removed, yields, clearing, damage if approved) must remain semantically equivalent.

## 9. Forest ecology and recovery

Tree populations interact with fire, disease, drought, storms, logging, wildlife, soil and water. A forest can become sparse after repeated disturbance and recover over time if seed sources and conditions permit. Reforestation and planting should be supported. Regrowth must not erase player-created roads, buildings, clearings or protected land.

Use region-level biomass/density summaries for distant forest dynamics. Detailed tree IDs are retained for mature landmark trees, player-planted trees, harvested/modified trees and trees near player settlements. Unmodified background trees may be represented by deterministic stand records until a region requires detail.

## 10. Performance architecture

The system must avoid:
- per-tick scans of all world blocks;
- per-leaf or per-moss entity simulation;
- full rigid-body simulation of every tree component;
- persistent object records for every decorative surface;
- unbounded catch-up after long absence;
- full forest regeneration when chunks/regions reload.

Required techniques:
- sparse structure/tree records and region summaries;
- deterministic seeded generation;
- interval-based environmental evaluation;
- threshold-triggered state changes;
- active-region-only geometry materialization;
- batched block/structure updates;
- bounded felling proxy/entity count;
- cached indexes with revision invalidation;
- deferred, resumable region catch-up;
- explicit telemetry for evaluation cost, materialized objects, changed blocks, entity count and catch-up duration.

No numerical budget is invented here. DEC-018 must define hardware, active-region, changed-block, entity, frame-time, memory and catch-up limits.

## 11. Java/Bedrock compatibility and proof requirements

The shared contract defines tree/structure IDs, condition stages, species profiles, growth/felling transitions, deterministic seeds, yields and conservation invariants. Each target adapter owns world block/structure materialization, animation, collision, persistence hooks and packaging.

No claim is made that both targets support identical falling-tree physics, arbitrary-height trees, large block batches or dynamic structure replacement under the stated versions. These are proof requirements. If an exact animation is unsupported, the adapter may use a different presentation only if the canonical felling outcome remains equivalent and the alternative is approved.

Required prototype gates:
- ES-01: building aging stage transitions and persistence;
- ES-02: moss/lichen eligibility and batched visual materialization;
- ES-03: collapse safety, navigation update and one-time salvage;
- ES-04: tree species profile and large mature geometry;
- ES-05: sapling growth across save/unload/reload;
- ES-06: whole-tree felling from a trunk hit;
- ES-07: deterministic fall direction and bounded collision/animation;
- ES-08: yield conservation and replay/idempotency;
- ES-09: dense forest generation without overlap/pathological performance;
- ES-10: forest persistence, clearing and regeneration parity.

All gates are proposed and `not_run`. Numeric growth/decay rates, tree dimensions, felling yields, physics fidelity and performance thresholds remain unresolved.

## 12. Status and decisions still open

- User-confirmed: time-based environmental change; visible building aging/decay/collapse; moss/overgrowth; large trees; all supported tree species can grow; dense forests; one-action whole-tree felling.
- Proposed: structure condition stages, sparse tree identity records, aggregate distant forest stands, bundled resource yields, protected player construction, event-driven materialization.
- Unresolved: exact time scale, decay rates, collapse probability/eligibility, repair costs, moss spread rates, tree species list and size envelopes, mature growth time, tree fall visuals/physics, yield caps, first-playable inclusion, per-target technical feasibility and performance budgets.
- No manifest, feature catalog or first-slice tier changed.
- No code, assets, runtime tests or performance measurements are claimed.

## 13. Forest-floor ecology integration

The ground-layer ecology is specified in `docs/ZOMBIE_INVASION_FOREST_FLOOR_ECOLOGY_SOIL_DEADWOOD_AND_UNDERSTORY_DESIGN_V1.md` and `schemas/zombie-invasion-forest-floor-ecology.v1.json`. Whole-tree felling, storms and eligible structural events may create one persistent deadwood record linked to the source tree/event; timber and other yields must be granted once through the canonical harvest ledger. Leaf litter, needles, shrubs, grasses, ferns, moss, fungi and soil condition use biome/region summaries and bounded active-area materialization. The forest-floor subsystem reuses the World Clock, tree identity, climate/moisture context, hazard service and persistence owner. It must not create per-leaf/per-root entities or duplicate the tree's resource ledger. FF-01..FF-10 remain not_run; no first-playable scope change is implied.
