# Zombie Invasion — Shared Gameplay Contracts and Platform Adapter Interface v1

**Status:** Architecture proposal; not approved or implemented  
**Date:** 2026-11-29  
**Targets:** Java 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Related assessment:** `docs/ZOMBIE_INVASION_JAVA_BEDROCK_TECHNICAL_FEASIBILITY_MATRIX_V1.md`  
**Machine-readable contract:** `schemas/zombie-invasion-shared-gameplay-contracts.v1.schema.json`

## 1. Purpose

This document defines the edition-neutral data and event contracts that sit between the Zombie Invasion gameplay design and the two Minecraft-specific implementations.

It is intended to prevent:
- Java and Bedrock from developing different weapon balance or zombie behavior by accident;
- UI/client code from becoming authoritative for damage, ammo, loot or persistence;
- items, POIs, entities and events from acquiring incompatible identifiers;
- save migrations from silently discarding state;
- platform-specific API limitations from leaking into the shared rules layer.

The contract is a design boundary, not a promise that every feature is equally expressible on both editions. Platform adapters may use different native APIs and presentation, but they must produce equivalent outcomes for the same accepted scenario fixtures.

## 2. Required package boundaries

| Package | Responsibility | Forbidden dependency |
|---|---|---|
| `shared-contracts` | Canonical IDs, definitions, state models, event envelope, balance profiles, validation rules and scenario fixtures | Minecraft/Fabric/Bedrock classes |
| `shared-rules` | Pure state transitions: ammo, reload, durability, loot selection, POI discovery, stamina/survival rules when enabled | World access, rendering, direct item/entity mutation |
| `java-fabric-adapter` | Registries, entities, items, recipes, world data, menus, payloads, rendering and Java packaging | Bedrock runtime types |
| `bedrock-addon-adapter` | BP/RP JSON, stable Script API handlers, entities, items, structures, forms and Bedrock packaging | Fabric/Minecraft Java classes |
| `parity-fixtures` | Shared input sequences and expected normalized results | Platform-specific screenshots as the only pass criterion |
| `evidence` | Test logs, target versions, artifact hashes, limitations and reproducibility metadata | Unsupported success claims |

No shared compiled binary is expected. The shared layer may be represented as generated JSON/TypeScript/Java source or manually maintained equivalent definitions, but there must be one authoritative source for canonical values.

## 3. Identifier and version rules

1. All custom IDs use a stable namespace, e.g. `zombie_invasion:walker`, `zombie_invasion:9mm_round`, `zombie_invasion:market`.
2. IDs are immutable after public release. Renames require an alias/migration entry.
3. Human-readable names are localization keys, never primary identifiers.
4. Contract documents carry `contract_version`; persisted records also carry `schema_version`.
5. Additive optional fields may be backward-compatible. Changing units, semantics, required fields or enum meaning requires a schema version increment and migration.
6. Unknown fields are preserved where safe or rejected with a diagnostic; they must not be silently reinterpreted.
7. Every gameplay value declares its unit. Examples: health points, blocks, ticks, item count, normalized noise class.
8. Random outcomes use an explicit deterministic seed derived from a stable event context. Do not rely on Java and Bedrock PRNG streams matching.

## 4. Authority and event processing

The logical server / world-authoritative runtime owns all gameplay mutations. Client-side input is a request, not proof that an action succeeded.

Required processing order:

1. Receive a player action or native game event.
2. Resolve the acting player, held item, target and world context.
3. Validate range, line-of-sight, cooldown, state, inventory and permissions.
4. Run the shared state transition using canonical definitions.
5. Apply the accepted result through the target adapter.
6. Emit a normalized event with a stable event ID and world tick.
7. Persist durable state and send presentation feedback.
8. Record diagnostics/test evidence when the action is part of a test scenario.

Duplicate action requests must be idempotent or rejected. An action must not consume ammo twice, award loot twice, or apply the same discovery twice.

## 5. Canonical contract definitions

The machine-readable schema defines the base object shapes. The following semantic constraints also apply.

### 5.1 ZombieArchetypeDefinition

Required fields:
- `id`, `display_key`, `health`, `movement_speed`, `melee_damage`;
- normalized `senses` and `behavior_profile`;
- `asset_refs` and optional tuning profile.

Walker, Runner and Brute use the same schema. Their actual numeric balance remains open and must be stored in one canonical balance file, not separately hardcoded in two adapters.

Native AI parameters can differ between editions. The shared contract specifies expected outcomes and normalized behavior classes, not identical internal pathfinding.

### 5.2 WeaponDefinition

Required fields:
- stable ID and weapon category;
- damage class/value, attack interval, range/projectile profile;
- ammunition type, magazine capacity, reload duration;
- durability policy and normalized noise class;
- optional attachments/modifier slots for future expansion.

Ammo and durability are authoritative resources. A reload transition must reserve/consume ammunition atomically. A shot that fails validation consumes neither ammo nor durability unless an explicit failure rule says otherwise.

### 5.3 ItemDefinition

Defines stack limits, tags, category, durability and storage policy. Backpack definitions refer to a storage profile; they do not contain nested backpack contents. Recursive container nesting is rejected.

Backpack capacity and storage UX remain a cross-platform prototype gate, especially on Bedrock stable UI.

### 5.4 PlayerSurvivalState

Stores canonical player-owned state:
- health adjuncts and stamina;
- hunger/thirst fields only when their approved tier is enabled;
- injury records and treatment metadata as optional future extension;
- state timestamps and schema version.

The shared contract must not assume the Java and Bedrock HUDs are visually identical. It only defines normalized values and thresholds.

### 5.5 WorldScenarioState

Stores world-level scenario metadata:
- map/world ID and schema version;
- canonical scenario clock and encounter pressure;
- active spawn budgets and configuration revision;
- discovered POI IDs;
- deterministic random seed lineage.

The mod scenario clock is distinct from raw Minecraft world time. Pause, sleep/time skip, restart and migration behavior must be explicitly defined.

### 5.6 POIRecord

Every major landmark has a stable ID, type, coordinates, discovery state and interaction state. Market, Hospital and Police Station must each have a record and at least one functional interaction in the first playable map.

The map presentation can differ by edition; the underlying discovery state cannot.

### 5.7 GameplayEvent

Every meaningful mutation or world signal uses a normalized event envelope:
- stable event ID and schema version;
- event type;
- source and optional target actor;
- world position/dimension;
- authoritative world tick;
- deterministic seed when randomness is involved;
- typed payload for event-specific fields.

Examples include `weapon_fired`, `weapon_reloaded`, `noise_emitted`, `entity_damaged`, `loot_awarded`, `poi_discovered`, `player_state_changed`, `zombie_spawned`.

The event is a record of an accepted result, not a request. A rejected action can emit a separate diagnostic event but must not be confused with a successful gameplay mutation.

### 5.8 EvidenceRecord

Evidence must bind a result to exact edition, Minecraft version, loader/API version, mod/pack revision, scenario fixture, test result, log reference and artifact hash. A document review or schema inspection is not an in-game test.

## 6. Platform adapter interface

Each target adapter must implement the following conceptual ports:

| Port | Input | Output | Authority |
|---|---|---|---|
| `EntityPort` | archetype ID, spawn context, target state | native entity handle, normalized entity events | Server |
| `CombatPort` | validated attack/shot intent | damage result, ammo/durability changes, noise event | Server |
| `InventoryPort` | item transfer/craft/consume request | atomic inventory result | Server |
| `WorldPort` | POI/map/clock/spawn request | normalized world state | Server |
| `PersistencePort` | versioned records | loaded/migrated records or diagnostic | Server |
| `PresentationPort` | normalized state/event | HUD, sound, animation, prompt | Client/presentation only |
| `PackagingPort` | target project definition | JAR or Bedrock pack/world artifact | Build pipeline |
| `EvidencePort` | test execution result | immutable evidence record | Test pipeline |

A target adapter may reject a request it cannot safely implement. It must return a typed unsupported/invalid result rather than silently approximating a critical gameplay action.

## 7. Cross-edition parity protocol

For each feature marked parity-required:

1. Define one platform-neutral scenario fixture.
2. Run it on Java and Bedrock using their own adapters.
3. Capture normalized state before and after.
4. Compare expected outcome fields, not raw engine internals.
5. Record allowed presentation differences separately.
6. Store both logs and artifact hashes.
7. Mark parity as verified only after both target results pass.

Example firearm fixture:
- initial magazine = 5; reserve ammo = 20;
- fire one validated shot at a target in range;
- expected magazine = 4; reserve = 20; target health reduced by canonical damage; one noise event emitted;
- repeat the same action request ID;
- expected result: duplicate rejected, no second ammo deduction, no second damage event.

Example POI fixture:
- player enters the Market discovery radius for the first time;
- expected: Market POI changes undiscovered → discovered exactly once;
- save/reload;
- expected: POI remains discovered and no duplicate reward is granted.

## 8. Persistence and recovery invariants

- Every durable record includes schema version and stable ID.
- Writes that affect multiple records must be atomic where the platform allows; otherwise use a journal/transaction marker and recovery procedure.
- Item transfer between player and backpack must never create or delete items on partial failure.
- A corrupt record must be quarantined with diagnostics; do not reset the entire world.
- Migration must be tested from the previous supported schema and from a deliberately malformed record.
- The Java attachment/save mechanism and Bedrock dynamic-property mechanism are implementation details behind the same PersistencePort.
- Durable fields are classified as authoritative durable, authoritative checkpointed, derived/cache, ephemeral or diagnostic/evidence.
- Multi-record mutations use a recoverable prepare/validate/apply/commit protocol with idempotency; snapshot plus committed journal is the proposed logical model.
- Migration is staged, versioned, restart-safe and preserves the last known-good source until validation and commit.
- Corruption is isolated at the smallest safe unit; no automatic world reset or fabricated gameplay state is allowed.
- Full proposal and platform-specific proof obligations: `docs/ZOMBIE_INVASION_PERSISTENCE_SAVE_MIGRATION_AND_RECOVERY_DESIGN_V1.md` and `schemas/zombie-invasion-persistence-design.v1.json`.

The persistence proposal refines DEC-016 but does not close it. Exact Java/Bedrock storage primitives, quotas, record bounds, atomicity and recovery behavior remain unproven; no runtime test has run.

## 9. First prototype sequence

The technical feasibility matrix defines eight gates. The recommended execution order is:

1. P-01 zombie entity and AI baseline.
2. P-04 one recipe and one loot table.
3. P-05 persistent player state and POI discovery.
4. P-02 firearm, ammo, reload and noise event.
5. P-03 backpack storage and save/reload.
6. P-06 minimal HUD and contextual prompt.
7. P-08 functional three-landmark world.
8. P-07 clean packaging/import for both editions.

The order is proposed. A failed Bedrock backpack or firearm gate must trigger a design revision before the final first-slice scope is frozen.

## 10. Open decisions

- Whether the first playable requires a custom backpack slot-grid on Bedrock, or accepts a native-container fallback.
- Exact firearm input/aiming/recoil behavior on Bedrock stable APIs.
- Whether semantic HUD parity is sufficient.
- Whether POI discovery uses in-world markers or a richer UI on Bedrock.
- Exact balance values and deterministic loot distributions.
- Exact persistence transaction/recovery design for each adapter.
- Which future injury/survival fields are enabled in Tier A vs Tier B.

## 11. No-claim boundary

This contract design does not create Java source, TypeScript source, pack JSON, models, textures, sounds or a playable world. It does not prove a Fabric build, Bedrock pack import, runtime behavior or cross-edition parity. The source manifest remains revision 1 and unapproved. All prototype gates remain unrun.


## 12. Cross-edition parity policy reference

The proposed five-class semantic parity policy is recorded in `docs/ZOMBIE_INVASION_CROSS_EDITION_SEMANTIC_PARITY_POLICY_V1.md` and `schemas/zombie-invasion-cross-edition-semantic-parity-policy.v1.json`. It formalizes exact authoritative state comparison, fixture-defined tolerances, temporal behavior assertions, presentation-only differences and platform alternatives. This supplements the protocol above but does not close DEC-021 or imply runtime parity evidence.
