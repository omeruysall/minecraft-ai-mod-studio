# Zombie Invasion — World Simulation Configuration and Balance Registry V1

**Document ID:** ZI-WORLD-CONFIG-001  
**Version:** 1.0  
**Status:** DESIGN PROPOSAL — configuration architecture defined; numeric values and profiles not approved; not implemented  
**Targets:** Java Edition 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Parent systems:** World Clock and Region Simulation; Climate/Weather; Ecology; Environmental Succession; Forest-Floor Ecology; Water/Soil; Hazards; Transport/Ships; Persistence; Cross-Edition Parity.

## 1. Purpose

Define one governed configuration system for world-time, seasons, climate, weather, survival exposure, ecology, environmental aging, forest growth, resources, wildlife, hazards, ships and performance limits. The purpose is to prevent each subsystem from inventing its own clock, duplicate rates, conflicting difficulty settings or untracked numeric constants.

This document defines configuration ownership, layering, versioning, validation and balance workflow. It deliberately does not invent unresolved numeric values.

## 2. Non-negotiable rules

1. One authoritative World Clock; no subsystem-owned competing calendars.
2. Every tunable value has one owner, stable key, type, unit, allowed range, default status and evidence reference.
3. Missing or unapproved values remain unresolved; they are not silently replaced with arbitrary constants.
4. Shared gameplay configuration is edition-neutral. Java and Bedrock adapters may expose platform-specific technical limits, but must not independently rebalance the same gameplay rule.
5. Configuration changes are versioned, auditable and deterministic.
6. Runtime changes apply at a defined safe boundary; never midway through a committed simulation transaction.
7. Performance budgets are explicit constraints, not difficulty settings.
8. First-playable configuration is a named subset and does not silently activate long-term systems.
9. World save records include the configuration revision/hash used for deterministic interval evaluation.
10. Configuration cannot override player ownership/protection, persistence integrity, resource conservation or approved safety invariants.

## 3. Configuration authority and ownership

| Configuration domain | Authoritative owner | Consumers |
|---|---|---|
| Logical clock, day length, calendar and seasons | World Clock service | All time-dependent systems |
| Region climate, temperature bands, weather probabilities | Region Climate/Weather service | Exposure, ecology, water, visibility, transport |
| Player exposure and recovery | Survival service | Clothing, shelter, food/drink, medical |
| Plant, wildlife and habitat parameters | Regional Ecology service | Gathering, farming, hunting, NPC tasks |
| Building aging, moss and whole-tree forestry | Environmental Succession service | Structures, forestry, navigation, salvage |
| Ground cover, soil and deadwood | Forest-Floor Ecology service | Regrowth, gathering, wildlife habitat, fire fuel |
| Fire/flood/drought/storm effects | Environmental Hazard service | Ecology, structures, water, routes |
| Water quantity, quality and distribution | Water service | Survival, farming, ships, sanitation |
| Ship fuel, capacity and life-support consumption | Transport/Ship service | Inventory, power, water, sanitation, NPCs |
| Simulation and materialization budgets | Runtime Scheduler/Telemetry | All domain services |
| Difficulty and scenario modifiers | World Rules service | Only explicitly permitted gameplay parameters |

No subsystem may directly rewrite another owner's configuration keys.

## 4. Configuration layers and precedence

The effective configuration is resolved from immutable, versioned layers:

1. **Engine-safe constraints:** platform capabilities, hard limits and safety invariants. These cannot be overridden by gameplay profiles.
2. **Global product defaults:** shared baseline values for the game version.
3. **World preset:** the selected world mode or scenario profile.
4. **Region/biome profile:** climate and habitat-specific values for a region.
5. **Scenario/event modifier:** time-bounded changes from an explicitly active world event.
6. **Player/world-owner override:** only keys explicitly marked user-overridable.

Precedence is not universal. Each key declares which layers may override it. A higher layer cannot override a key unless the key's policy explicitly permits it. Conflicts fail validation rather than silently selecting a winner.

Difficulty profiles may adjust only keys tagged `difficulty_adjustable`. They may not alter persistence guarantees, resource-ledger idempotency, platform safety limits, protected player structures or test acceptance criteria.

## 5. Typed parameter registry

Every parameter record must include:
- stable `parameter_id` and domain owner;
- semantic description and gameplay intent;
- numeric/string/boolean/enum type;
- canonical unit (seconds, game-days, blocks, items, percentage, rate-per-interval, temperature band, etc.);
- minimum, maximum and step where meaningful;
- default value or explicit null/unresolved status;
- allowed override layers;
- first-playable applicability;
- dependent parameters and validation constraints;
- evidence source, revision and approval status.

No unitless rate is permitted where a physical/gameplay unit can be stated. Avoid hidden conversions between real seconds, logical ticks and game-days.

## 6. Required configuration domains

### 6.1 World Clock and calendar

- Logical time unit and conversion to runtime ticks.
- Day/night duration and pause behavior.
- Calendar length, season order and transition boundaries.
- Offline/unloaded-region elapsed-time policy.
- Interval size, maximum catch-up work and resumable cursor limits.

All numeric values and offline policy remain open under DEC-024 until approved and proven.

### 6.2 Climate and weather

- Climate bands and regional seasonal baselines.
- Weather-state eligibility, transition probabilities and duration.
- Temperature/exposure severity mapping.
- Wind, wetness, shelter and clothing modifiers.
- Snow accumulation, freeze/thaw and ice-route thresholds.
- Blizzard visibility and hazard telegraphing.

Snow biome must remain colder than temperate regions; glacier/polar must remain substantially harsher under equivalent exposure. Exact numeric values are unresolved under DEC-026.

### 6.3 Ecology, plants and forest-floor cycles

- Species/habitat suitability and population caps.
- Growth, dormancy, migration and regeneration intervals.
- Canopy/shade, soil, moisture and elevation bands.
- Leaf litter, deadwood and decomposition stages.
- Fungal fruiting and gathering regeneration.
- Harvest yields and conservation rules.

Exact roster and rates remain open under DEC-025/DEC-027 and the ecosystem design.

### 6.4 Environmental succession and structures

- Building weathering and condition transition intervals.
- Moisture/moss/lichen eligibility and growth rates.
- Structural safety thresholds and collapse eligibility.
- Tree growth stages, species dimensions and storm resistance.
- Whole-tree felling presentation, yield caps and materialization limits.
- Player structure protection and restoration costs.

No automatic collapse or player-build degradation may occur without approved eligibility/protection rules.

### 6.5 Water, soil and resources

- Water regeneration, collection and contamination transitions.
- Treatment throughput and resource consumption.
- Soil moisture/fertility bands and crop response.
- Storage capacity, spoilage and resource regeneration.
- Pipes/pumps and distribution constraints.

Each resource has one authoritative ledger and explicit conservation tests.

### 6.6 Hazards and hostile populations

- Fire/flood/drought/storm transition rates.
- Fuel/moisture and spread budgets.
- Zombie population, spawn, detection and horde movement.
- Disease/outbreak and recovery parameters.
- NPC needs, tasks, population abstraction and settlement catch-up.

Hazard rates cannot bypass warning, route fairness or player protection invariants.

### 6.7 Ships and vehicles

- Vehicle/ship capacity, fuel consumption and maintenance.
- Ship compartment capacities and life-support inputs/outputs.
- Weather/ice navigation constraints.
- Crew capacity and bounded NPC simulation.
- Offline/distant vehicle progression.

All ship resources consume shared inventory, power, water and sanitation authorities.

### 6.8 Performance and simulation budgets

Budgets are separated by target and named hardware baseline. Candidate budget categories:
- active actors and pathfinding operations;
- region catch-up work per scheduler batch;
- block/structure materialization operations;
- persistent records and serialized bytes;
- memory and save duration;
- render/visual proxy counts;
- physics/collision operations;
- telemetry/evidence overhead.

Exact thresholds must come from an approved hardware baseline and measured prototypes under DEC-018. Java and Bedrock may have different technical budgets while preserving shared gameplay outcomes.

## 7. Deterministic resolution and snapshots

At the start of each simulation interval:
1. Resolve the applicable configuration layers for the world/region.
2. Validate types, units, ranges, dependencies and cross-parameter constraints.
3. Freeze an immutable configuration snapshot and calculate its canonical digest.
4. Evaluate the interval using the snapshot.
5. Commit state changes and cursor advancement through the persistence transaction contract.
6. Publish presentation events only after commit.

A retry uses the same snapshot and interval identity. A new configuration revision applies only at a defined next-interval boundary. Replaying an interval cannot duplicate harvesting, consumption, growth, migration, damage or rewards.

## 8. Versioning, migration and rollback

- Configuration schema version and gameplay balance revision are distinct.
- Every world stores the configuration schema version and effective configuration digest for its last committed interval.
- A schema migration must be explicit, tested and recoverable.
- A balance update does not silently rewrite historical records.
- Rollback is allowed only when the previous configuration remains compatible with current persistent state.
- If a required parameter becomes invalid or missing, the affected domain fails closed and reports a clear diagnostic; it must not invent a replacement value.

## 9. First-playable profile boundary

The first playable abandoned-town scenario receives a minimal named configuration profile containing only approved first-slice systems. Long-term features—full seasons, advanced climate exposure, global ecology, building aging, giant forests, glacier travel and living ships—remain in the product design but are not activated in the first slice unless their exact feature IDs and dependencies are approved.

The profile must be generated from the approved manifest revision, not from an independent hand-maintained list.

## 10. Balance and approval workflow

1. Define the parameter and its owner.
2. Identify dependent parameters and expected gameplay effect.
3. Produce a bounded candidate range, not an unqualified single guess.
4. Create deterministic fixtures for boundary and interaction cases.
5. Run isolated target prototypes and measure performance.
6. Compare Java/Bedrock canonical outcomes.
7. Present the resulting balance proposal for explicit owner approval.
8. Version and freeze the approved profile with a reproducible digest.

No numeric value is approved merely because it appears in a draft file or test fixture.

## 11. Proposed acceptance gates

All gates start as **not_run**:
- **CFG-01:** Every tunable parameter has a unique ID, owner, unit/type and approval state.
- **CFG-02:** Layer precedence is deterministic and unauthorized overrides are rejected.
- **CFG-03:** Invalid/missing values fail closed with actionable diagnostics.
- **CFG-04:** One immutable config snapshot governs each committed interval.
- **CFG-05:** Replay/retry with the same config digest is idempotent.
- **CFG-06:** Configuration schema migration and rollback preserve persistent state.
- **CFG-07:** Difficulty/scenario modifiers cannot alter protected invariants.
- **CFG-08:** First-playable profile contains only manifest-approved features.
- **CFG-09:** Java and Bedrock share gameplay parameters and compare canonical outcomes.
- **CFG-10:** Per-target performance budgets are measured on named hardware and enforced.

## 12. Open decisions and dependencies

Open items include exact calendar and offline policy, world preset roster, difficulty profile definitions, climate/season numeric curves, ecology rates, resource yields, hazard parameters, ship consumption/capacities, first-playable profile, hardware baseline, target scheduler limits and configuration migration strategy. These remain tied to DEC-018, DEC-019, DEC-020, DEC-021 and DEC-024 through DEC-027. This document does not close those decisions.

## 13. Implementation boundary

Design specification only. No runtime configuration service, balance values, gameplay code, target build, test run or performance measurement is claimed. Manifest revision and feature catalog remain unchanged.
