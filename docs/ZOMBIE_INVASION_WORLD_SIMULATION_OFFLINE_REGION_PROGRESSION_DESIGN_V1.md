# Zombie Invasion — World Simulation, Offline Region Progression and Resource-Time Architecture v1

**Document ID:** ZI-WORLD-SIM-001  
**Version:** 1.0  
**Date:** 2026-12-01  
**Status:** DESIGN PROPOSAL — NOT APPROVED, NOT IMPLEMENTED  
**Targets:** Java Edition 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Machine-readable design record:** `schemas/zombie-invasion-world-simulation.v1.json`  
**Prototype protocol:** `docs/ZOMBIE_INVASION_WORLD_SIMULATION_PROTOTYPE_EXECUTION_PROTOCOL_V1.md` and `schemas/zombie-invasion-world-simulation-prototype-protocol.v1.json`  
**Related decisions:** DEC-016 (persistence), DEC-018 (performance budgets), DEC-023 (long-term scope), DEC-024 (world simulation contract)

> This document defines a proposed shared simulation contract. It does not claim that either target currently supports the proposed workload, that offline simulation has been implemented, or that performance/capacity limits have been measured.

## 1. Goals and governing rules

The world should continue to evolve when the player leaves a region or closes the game, without requiring every distant entity to run as a live Minecraft entity. The simulation must be deterministic enough to test, bounded enough to run on target devices, and conservative enough to avoid inventing player-visible outcomes that cannot be reconstructed from authoritative state.

Governing rules:

1. The shared World Clock is the sole authority for in-game time. System wall-clock time is not gameplay authority.
2. Region simulation is state-transition based. Loaded and unloaded regions use the same canonical rules, but may use different execution detail.
3. A region has one authoritative simulation owner at a time. Java and Bedrock adapters cannot independently mutate the same logical world.
4. Persistent outcomes are committed through the shared transaction/persistence contract. Simulation never bypasses DEC-016.
5. Unloaded simulation is aggregate-first. Do not spawn thousands of distant live mobs or NPC entities to represent abstract activity.
6. Random outcomes derive from stable world/region/event seed lineage, not frame order or runtime entity IDs.
7. Catch-up is bounded and resumable. A long absence must not cause an unbounded single tick or silently skip required state transitions.
8. No free resources, duplicated loot, instant travel, or unearned production may be introduced by simulation shortcuts.
9. Player-built structures, claims, named NPCs, unique vehicles, unique loot and campaign-critical events retain stable identity across region unload/reload.
10. Java/Bedrock parity is judged on canonical gameplay outcomes and evidence, not identical internal scheduling or presentation.

## 2. Simulation domains and authoritative ownership

| Domain | Canonical owner | State produced | Primary consumers |
|---|---|---|---|
| World Clock and Calendar | World Time | logical tick, day, season, weather phase, elapsed simulation interval | all time-dependent systems |
| Region Registry | World/Region | stable region ID, topology, load state, simulation cursor, region revision | navigation, POIs, ecology, settlements |
| Threat and Horde | Encounter/Threat Director | threat budget, aggregate groups, routes, pressure, last resolved interval | zombies, alarms, base defense, radio |
| NPC and Settlement | NPC/Settlement Simulation | NPC identity/state, needs, jobs, stock, settlement services | dialogue, trade, quests, defense |
| Resource Cycles | Resource/Infrastructure owners | water, power, fuel, food, crops, storage and production balances | survival, crafting, settlement |
| Environment and Hazards | Environment/Hazard | weather, fire, disease, ecology, contamination and recovery state | regions, NPCs, resources |
| Persistence and Event Ledger | Persistence | committed snapshots, journals, cursors, transactions, recovery metadata | all durable domains |

A consumer may request a state transition from its owner but may not directly write another domain's canonical records. For example, a Horde event can request damage to a settlement defense; the Base/Defense owner validates and commits that mutation.

## 3. World Clock and calendar

### 3.1 Logical time

Use a monotonic logical world-time counter with an explicitly versioned unit and conversion policy. Calendar labels (day, season, year) are derived from a versioned calendar configuration. The exact tick-to-minute ratio, day length, season length, starting date and weather probabilities remain unresolved; no numeric values are set here.

The clock must support:
- pause/resume semantics for single-player sessions;
- deterministic advancement by simulation intervals;
- event ordering for equal logical timestamps;
- save/reload without time moving backwards;
- migration when calendar configuration changes;
- explicit handling of a world-time reset only through a versioned migration, never an implicit reset.

System time may be recorded as diagnostic metadata, but must not silently advance gameplay while the application is closed. Offline progress is calculated from the saved logical cursor and a separately approved elapsed-time policy. This avoids device clock changes creating free production, spoilage, travel or horde movement.

### 3.2 Calendar and seasons

The calendar is a shared data contract. Season definitions may affect temperature bands, precipitation, daylight, crop growth, wildlife activity, water availability and travel risk. Each effect is owned by its relevant domain and reads the calendar/weather state; the calendar does not directly mutate crops, NPCs or infrastructure.

Seasonal content remains a long-term system until DEC-023 and first-slice scope are explicitly resolved. Day/night is a user-requested requirement, but exact first-slice depth still follows the approved manifest rather than this proposal.

## 4. Region model and loading tiers

Each region has a stable ID, map/content revision, simulation cursor, state revision, neighboring region IDs and a declared simulation profile.

Proposed execution tiers:

- **Tier 0 — Active region:** player-nearby entities and interactions run through the normal target runtime. Only this tier may require high-frequency entity behavior.
- **Tier 1 — Nearby unloaded region:** coarse interval simulation preserves visible consequences and transitions likely to affect the active region (noise propagation, route movement, nearby threat pressure).
- **Tier 2 — Distant region:** aggregate simulation updates population, resource balances, settlement summaries and event queues without materializing every actor.
- **Tier 3 — Dormant/archived region:** no routine per-interval work; on reactivation, bounded catch-up processes its elapsed cursor and queued causal events.

Tier names are conceptual profiles, not a commitment to fixed distances or radii. The region selector must use explicit, versioned policy inputs (distance, player activity, event importance, route links, settlement/POI importance) and avoid oscillating load/unload decisions.

A region may not be regenerated merely because it is unloaded. Authored landmarks, player changes, loot depletion, claims, roads, unique actors and resource-node depletion remain bound to stable IDs and persisted revisions.

## 5. Offline and unloaded-region catch-up

### 5.1 Cursor model

Each region stores:
- last fully simulated logical time;
- last committed event sequence;
- simulation ruleset revision;
- pending causal event IDs;
- state revision and checkpoint reference;
- catch-up status (current, pending, processing, blocked, recovery-required).

Catch-up processes a bounded interval and commits its result with an idempotent transaction. If interrupted, the same interval can resume without double-consuming resources, moving a horde twice or repeating an NPC task reward.

### 5.2 Elapsed-time policy

The exact offline elapsed-time policy is a user decision, not inferred. Candidate policies for later approval:
- **Logical-only:** world advances only while the game session runs; closed-game time is ignored.
- **Capped offline:** elapsed wall time is considered but capped by an approved maximum and guarded against clock rollback/jump.
- **Explicit sleep/skip:** the player chooses a known in-game duration through a validated sleep/wait action; only that duration advances the world.

No candidate is selected by this document. The implementation must not combine policies implicitly. If a wall-clock-based option is chosen, it needs tamper detection, maximum catch-up, negative/implausible delta handling, and a clear player-facing rule.

### 5.3 Bounded scheduler

Catch-up work is divided into deterministic chunks. Each chunk has a stable interval ID derived from world, region, start/end logical time and ruleset revision. It records input revision, output revision and committed event IDs. A scheduler may defer low-priority regions, but it may not mark a region current until all required intervals are committed.

Priority order proposal:
1. recovery and integrity validation;
2. events that can immediately threaten the player or their claimed settlement;
3. route-connected horde/NPC events approaching active regions;
4. settlement survival and essential utility balance;
5. resource decay/production;
6. low-priority ecology and ambient summaries.

Priority affects scheduling latency only, not the canonical result for the same ordered inputs and ruleset.

## 6. Horde and zombie progression outside loaded regions

Distant zombies are represented as aggregate groups, not individual live entities. An aggregate group has a stable group ID, source region, current region/route segment, archetype composition, size, threat state, last update time, target/interest reference, and deterministic seed lineage.

The aggregate model must not invent exact individual identities, equipment or loot that have not been generated. When a group approaches a region requiring detailed interaction, the adapter materializes a bounded encounter roster using a deterministic selection rule and records the mapping from aggregate group/event to spawned actor IDs.

Required invariants:
- aggregate population is conserved across movement, splitting, merging and materialization, except for explicit births/deaths/conversions supported by approved rules;
- one group cannot occupy two regions at once;
- route movement requires a valid traversable edge or an explicit off-road movement rule;
- barriers, noise, weather, terrain and defenses affect movement only through versioned rules;
- horde damage to structures is a committed defense/structure transaction;
- a region reload cannot respawn a previously resolved group or duplicate its loot;
- boss identities and campaign-critical threats use unique persistent records, not generic aggregate substitution.

Exact movement speed, group size, spawn count, detection radius, event cadence and threat budgets remain open.

## 7. NPC, faction and settlement simulation away from the player

NPCs are divided into:
- **Named/unique NPCs:** stable identity, explicit durable state, quest/dialogue relevance; preserve individual records even when unloaded.
- **Routine NPCs:** individual identity may be retained while routine movement/work is represented by schedule transitions.
- **Abstract population:** aggregate counts and service capacity only where no individual identity or player-facing promise exists.

An unloaded NPC simulation advances schedule/task state, needs, injuries, inventory/stock and faction events only when those systems are enabled and their prerequisites are present. It must not run a full pathfinding loop for every distant NPC. Use schedule checkpoints and route-segment transitions; when the NPC becomes relevant to the active region, resolve a bounded local state before rendering interaction.

NPC state must be grounded in authoritative records. Dialogue may describe a fracture, missing item, job completion or faction event only if the corresponding state/event is committed. If data is missing or quarantined, NPC dialogue must not fabricate it.

Settlement simulation uses aggregate demand, supply, service availability, population and threat summaries. Individual stock transfers and unique goods still use item transaction invariants. Abstract population changes must have explicit causes and must not generate free inventory.

## 8. Time-dependent resource cycles

Each resource domain exposes an interval transition function with explicit inputs, outputs, loss terms, capacity constraints and event IDs.

| Resource/process | Offline transition model | Integrity requirements |
|---|---|---|
| Food and drinks | expiry/quality decay and storage-specific preservation | no negative stock; no duplicate spoilage; refrigeration requires committed power |
| Water | source replenishment, treatment, storage, consumption and contamination | quality and quantity separate; capacity and pipe loss explicit |
| Electricity | generation, storage, fuel use, demand and outage | no energy creation; batteries bounded; fuel consumed once |
| Crops/farming | growth stage, water/nutrient/weather inputs, harvest readiness | no instant harvest; seed/input and plot identity persist |
| Fuel and factories | recipe cycles, input reservations, output capacity, worker/power availability | atomic input/output; blocked machines do not consume uncommitted inputs |
| Disease/fire/ecology | spread, severity, containment and recovery intervals | causal events and exposure sources recorded; no unexplained state jumps |
| Vehicle/convoy travel | route progress, fuel, damage and arrival events | valid route, fuel conservation, no teleportation |
| NPC needs | hunger, thirst, rest, health and task effects | needs advance only under approved time policy; no invisible free resupply |

Resource calculations should use deterministic fixed-point or integer units where feasible. Floating-point rounding policy, unit scales and per-domain precision require explicit contracts before implementation. All transfers and conversions are transactions; derived summaries may be recomputed from authoritative ledgers.

## 9. Event ordering and deterministic resolution

A simulation interval consumes a stable, ordered input set. Proposed ordering keys:
1. logical timestamp;
2. causal parent/event sequence;
3. domain priority from a versioned ruleset;
4. canonical event ID as deterministic tie-breaker.

Events must declare source, target, region, causal parent, ruleset revision, idempotency key and expected state revision. A stale event is rejected or re-evaluated; it is never applied blindly.

Random selection uses deterministic seeds derived from world ID, region ID, interval ID, domain and stable event ID. Do not seed from system time, runtime entity UUID, frame count or iteration order.

Java and Bedrock adapters may batch work differently, but they must produce the same approved canonical result for the same fixture and input ledger. Any tolerance must be declared in the relevant feature fixture and approved under the semantic parity policy.

## 10. Persistence integration and crash recovery

The world simulation is a client of the persistence design, not an alternative save system.

Required durable records (exact record schemas remain subject to DEC-016):
- world clock/calendar revision and logical cursor;
- region simulation cursor, profile and ruleset revision;
- pending/committed simulation interval;
- aggregate horde groups and unique boss records;
- named NPC durable state and settlement aggregate snapshots;
- resource ledgers/reservations and infrastructure state;
- causal event IDs, transaction IDs and checkpoint lineage.

For each interval:
1. read a consistent input snapshot and expected revisions;
2. compute a pure proposed transition set;
3. validate conservation, capacity, route and identity invariants;
4. persist prepared interval/transaction state;
5. apply all domain mutations through their authoritative owners;
6. commit the interval marker and event sequence;
7. publish presentation/notification events only after commit.

If the target adapter cannot prove the required atomicity/recovery behavior, the affected simulation feature remains blocked; do not weaken the invariant silently. Recovery must resume from the last committed interval and must not reapply completed intervals.

## 11. Performance and scalability model

No numeric performance budget is invented. DEC-018 must define target hardware, world size, active-region limits, entity budgets, frame-time, memory, save-time and catch-up-time acceptance.

Proposed controls:
- active-region entity cap and encounter budget;
- bounded number of regions processed per scheduler slice;
- bounded catch-up interval size and total work per session;
- aggregate simulation for distant populations;
- cached derived summaries with revision invalidation;
- event coalescing only when it preserves canonical outcomes;
- backpressure and deferral for non-critical ecology;
- telemetry for queue depth, oldest pending cursor, interval duration, entity count, save latency and recovery count.

A performance safeguard may defer work but cannot discard durable events or mark incomplete regions current. If a region accumulates too much backlog, expose a recoverable pending state rather than performing unbounded work during load.

## 12. Java/Bedrock adapter boundary

Shared contract responsibilities:
- logical time and calendar rules;
- region IDs, simulation cursors and interval identities;
- deterministic event ordering and seed derivation;
- aggregate horde/NPC/resource state transitions;
- conservation and transaction invariants;
- canonical evidence and semantic parity comparisons.

Target adapter responsibilities:
- scheduling hooks and lifecycle;
- reading/writing through the target persistence adapter;
- loaded entity materialization and despawn/reconciliation;
- target navigation/world queries and local actor presentation;
- packaging, runtime limits and target-specific test harness.

No shared contract may depend on Fabric-only classes or Bedrock-only API types. Experimental Bedrock APIs remain prohibited. A target-specific capability gap blocks or replaces that feature through an explicit reviewed alternative; it does not justify silently changing the shared gameplay contract.

## 13. Prototype and acceptance gates (proposal)

| Gate | Required proof |
|---|---|
| WS-01 | World logical clock advances, saves and reloads without rollback or duplicate advancement |
| WS-02 | Calendar/day-night derivation is deterministic across both targets |
| WS-03 | Region unload/reload preserves stable IDs, player edits, depleted loot and simulation cursor |
| WS-04 | Catch-up interrupted before/after commit resumes exactly once |
| WS-05 | Aggregate horde moves across a route and materializes one bounded encounter without population/loot duplication |
| WS-06 | Named NPC and abstract settlement state advance while unloaded; dialogue reflects only committed facts |
| WS-07 | Food/water/power/fuel/crop interval transitions conserve inputs and respect capacity |
| WS-08 | Long catch-up is bounded, resumable and does not freeze the active world beyond approved budgets |
| WS-09 | Same fixtures produce canonical Java/Bedrock outcomes and evidence |
| WS-10 | Wall-clock manipulation, clock rollback, large elapsed delta and interrupted session follow the selected offline policy |

All gates are proposed and `not_run`. No runtime, performance, parity or persistence proof is claimed. Exact fixture values and performance thresholds remain open.

## 14. Unresolved decisions and dependencies

- Offline progression policy: logical-only, capped offline, or explicit sleep/skip.
- Tick-to-minute ratio, day length, season length, starting calendar and weather model.
- Region dimensions, topology resolution, active radius and unload thresholds.
- Horde aggregate composition, route speed, group caps, materialization rules and threat budgets.
- NPC needs rates, schedule semantics, population abstraction thresholds and settlement update cadence.
- Resource units, fixed-point precision, spoilage rates, conversion loss and machine cycle semantics.
- Performance hardware, memory/frame/save/catch-up budgets.
- Which simulation domains are in first playable versus later phases.
- Exact target lifecycle hooks and stable API feasibility for both editions.
- Atomic interval commit/recovery proof under DEC-016.

## 15. Recommended dependency order

1. Close shared logical time, canonical units, event envelope and region identity.
2. Prove persistence interval commits and idempotent recovery (DEC-016).
3. Prove region unload/reload and bounded catch-up on each target.
4. Add day/night and simple region-level weather transitions.
5. Add aggregate horde movement and deterministic encounter materialization.
6. Add named NPC schedule checkpoints and settlement aggregates.
7. Add resource interval transitions with conservation tests.
8. Add seasonal ecology, advanced hazards, long-distance transport and full economy only after their dependencies and scope are approved.

This is a design sequence, not authorization to implement. It must be reconciled with the manifest and first-playable scope before code entry.

## 16. Status

- Design artifact: proposed.
- User approval: not recorded.
- Manifest revision/digest: unchanged.
- Feature catalog and Tier A/Tier B assignments: unchanged.
- Prototype gates WS-01..WS-10: not_run.
- Java/Bedrock implementation: none claimed.
- Runtime, performance and parity evidence: none.


## 17. Environmental succession and whole-tree forestry

Time-dependent building weathering/collapse, moss/lichen and vegetation succession, large species-specific trees, dense forests and one-action whole-tree felling are specified in `docs/ZOMBIE_INVASION_ENVIRONMENTAL_SUCCESSION_BUILDING_AGING_AND_WHOLE_TREE_FORESTRY_DESIGN_V1.md`, with machine-readable contract `schemas/zombie-invasion-environmental-succession.v1.json`.

These processes consume the shared logical World Clock and region cursors. They use sparse object records, region summaries, deterministic interval transitions and active-region batched materialization; they must not introduce per-tick world-wide block scans or per-leaf/per-moss entities. Ten environmental/forestry prototype gates ES-01..ES-10 are proposed and remain `not_run`. DEC-025 records the detailed design closure requirements. No first-slice scope, manifest or implementation status is changed.

## 18. World simulation configuration and balance registry

Shared calendar, climate, ecology, environmental succession, forest-floor, hazard, water, ship and performance parameters are governed by `docs/ZOMBIE_INVASION_WORLD_SIMULATION_CONFIGURATION_AND_BALANCE_REGISTRY_V1.md` and `schemas/zombie-invasion-world-configuration.v1.json`. The registry defines authoritative parameter owners, typed units, override layers, immutable per-interval snapshots, canonical digests, deterministic application boundaries and fail-closed validation. It does not set numeric values or choose an offline progression policy. Configuration snapshots must commit through the persistence transaction contract; a replay uses the same interval identity and digest. CFG-01..CFG-10 remain not_run, and DEC-028 records the open design closure. WS-01..WS-10 remain not_run.
