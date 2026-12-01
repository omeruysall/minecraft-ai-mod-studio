# Zombie Invasion — Automated Test Execution and Evidence Pipeline Specification v1

**Document ID:** ZI-TEST-AUTOMATION-001  
**Version:** 1.0  
**Date:** 2026-11-29  
**Status:** DESIGN — PROPOSED  
**Parent:** Minecraft AI Mod Studio / Zombie Invasion  
**Related test plan:** `docs/ZOMBIE_INVASION_PROTOTYPE_TEST_PLAN_AND_CROSS_EDITION_ACCEPTANCE_V1.md`  
**Related contracts:** `docs/ZOMBIE_INVASION_SHARED_GAMEPLAY_CONTRACTS_AND_PLATFORM_ADAPTER_INTERFACE_V1.md`

> This document specifies a future test system. It does not claim that runners, workflows, game adapters, source code, builds, or tests currently exist.

## 1. Purpose and non-negotiable rules

Define a reproducible pipeline that executes the 62 prototype test cases independently against:
- Java Edition 26.3 + Fabric;
- Bedrock Edition 26.60 + stable `@minecraft/server` 2.11.0, with experimental APIs disabled.

The pipeline MUST:
1. preserve one platform-neutral test intent and canonical fixture format;
2. use separate Java and Bedrock execution adapters;
3. capture exact game, loader/API, toolchain, project revision and artifact hashes;
4. distinguish `passed`, `failed`, `blocked`, `skipped` and `not_run`;
5. never convert missing evidence, unsupported APIs, timeouts or unavailable runtimes into a pass;
6. preserve logs and failure artifacts even when a job fails;
7. test packaged artifacts, not only source workspaces;
8. avoid mutating production saves or a user's real world;
9. make test retries explicit and retain every attempt;
10. require separate evidence before asserting Java/Bedrock semantic parity.

## 2. Architecture

The pipeline has six logical layers:

| Layer | Responsibility | Authority |
|---|---|---|
| Test catalog | Stable case IDs, tags, severity, target applicability | Version-controlled JSON |
| Fixture registry | Deterministic initial world/player/item states | Version-controlled fixtures |
| Orchestrator | Select cases, schedule targets, collect results | Studio test service / CI |
| Target runners | Build, launch, install and invoke edition-specific tests | Java runner; Bedrock runner |
| Normalizer | Convert target observations to shared contract records | Platform-neutral test library |
| Evidence store | Immutable run records, logs, hashes and reports | Artifact storage / GitHub CI artifacts |

The orchestrator must not contain gameplay rules. Gameplay state remains authoritative in the game runtime. Test adapters request actions and observe outcomes; they do not directly forge successful game state.

## 3. Execution model

### 3.1 Run identity

Every execution receives:
- `run_id` (UUID);
- `suite_id` and suite revision;
- `case_id`;
- `attempt` (1-based);
- `target_edition`;
- `project_revision` and manifest revision/digest;
- `fixture_id` and deterministic seed;
- exact toolchain/runtime profile;
- start/end timestamps and runner identity.

A retry creates a new attempt linked to the same logical run group. It never overwrites a previous failed result.

### 3.2 Case lifecycle

`not_run → queued → running → passed | failed | blocked | skipped`

- `passed`: all mandatory assertions and evidence checks completed.
- `failed`: an assertion, invariant, crash, or evidence-integrity check failed.
- `blocked`: environment, target runtime, dependency or required capability prevented execution.
- `skipped`: an explicit, reviewed applicability decision exists.
- `not_run`: no execution has occurred.

A timeout, missing log, incomplete final state, invalid artifact hash, unknown version, or runner crash is never a pass. An infrastructure failure may be `blocked` only when the test itself did not reach a valid execution; a reproducible product crash is `failed`.

## 4. Shared test contract

Each case is expressed as:
1. preconditions;
2. fixture reference;
3. requested action sequence;
4. observation points;
5. required assertions;
6. invariant checks;
7. expected normalized state;
8. evidence requirements;
9. target-specific adapter mapping;
10. cleanup and isolation rules.

Shared assertions compare semantic values, not implementation details. Examples:
- accepted shot decrements exactly one round;
- rejected duplicate shot does not apply damage twice;
- a backpack transfer conserves item quantity;
- a discovered POI remains discovered after reload;
- no experimental Bedrock API is required.

Target-specific UI layout, model geometry and input mapping may differ, but user-visible behavior and canonical state transitions must satisfy the same declared contract.

## 5. Java Edition runner

### 5.1 Proposed runner responsibilities

The Java runner should:
- resolve the pinned JDK/Gradle/Fabric toolchain;
- validate Gradle wrapper and dependency locks;
- compile the mod and test sources;
- run unit and pure-logic tests without launching Minecraft where possible;
- run Fabric/Minecraft integration or GameTest scenarios for entity, world, inventory and persistence behavior;
- launch an isolated test world for packaged-artifact smoke tests;
- capture server and client logs, crash reports, test output and artifact hashes.

GameTest is a candidate integration mechanism, not a confirmed implementation choice until the selected Minecraft 26.3/Fabric toolchain is experimentally validated. The exact Loom-compatible Gradle wrapper and test-runner integration remain a toolchain pinning gate.

### 5.2 Java test stages

| Stage | Checks | Failure effect |
|---|---|---|
| J0 | JSON/schema, source formatting, static checks | Stop target pipeline |
| J1 | Unit/domain contract tests | Stop target pipeline |
| J2 | Compile against pinned Java/Fabric dependencies | Stop target pipeline |
| J3 | Headless/server integration and GameTest candidate | Fail or block with reason |
| J4 | Clean install of built JAR in isolated profile | Stop target pipeline |
| J5 | Save/reload and packaged smoke tests | Gate result |
| J6 | Evidence manifest and hash verification | No pass without completion |

No stage may silently substitute a different Minecraft, Loader, Fabric API, JDK or Gradle version.

## 6. Bedrock Edition runner

### 6.1 Proposed runner responsibilities

The Bedrock runner should:
- validate behavior/resource pack JSON and manifest dependencies;
- type-check and compile TypeScript against the pinned stable Script API;
- reject beta/experimental module dependencies;
- install the exact BP/RP pair into an isolated test profile/world;
- run script-level contract tests for deterministic domain logic;
- use a dedicated in-world harness for behaviors that require actual Bedrock runtime observation;
- collect content-log output, script errors, pack import/load evidence and normalized state snapshots.

The exact automation interface for launching a licensed Bedrock client/server and controlling an in-world test world is an unresolved infrastructure decision. The design must not pretend that a JSON validator or TypeScript unit test proves in-game behavior.

### 6.2 Bedrock test stages

| Stage | Checks | Failure effect |
|---|---|---|
| B0 | JSON syntax/schema and pack manifest validation | Stop target pipeline |
| B1 | TypeScript type-check and lint | Stop target pipeline |
| B2 | Stable API allowlist and experimental dependency scan | Stop target pipeline |
| B3 | Domain/contract unit tests | Stop target pipeline |
| B4 | Import and load BP/RP in clean target profile | Fail or block with reason |
| B5 | In-world script/entity/UI/persistence harness | Gate result |
| B6 | Save/reopen and packaged smoke tests | Gate result |
| B7 | Evidence manifest and hash verification | No pass without completion |

If a stable API cannot provide a required interaction, the test must record a blocker and trigger a product/design decision. Do not replace a missing capability with an unapproved experimental API.

## 7. Shared fixture and deterministic seed design

Fixtures are edition-neutral data records containing:
- fixture ID and schema version;
- seed and seed derivation rule;
- starting player/world state;
- item and inventory records;
- entity archetype and location;
- POI IDs and discovery state;
- expected action sequence;
- expected normalized outcomes.

Adapters translate the fixture into target-native entities, blocks, components, inventories and world state. Fixture translation must be versioned and testable.

Randomness must be controlled for test scenarios. If a target cannot provide deterministic randomness for a subsystem, the adapter must record the limitation and use a controlled fixture or explicit outcome range. It must not claim deterministic parity without equivalent repeatability evidence.

## 8. Target-specific requirements by prototype gate

| Gate | Java runner | Bedrock runner | Shared assertions |
|---|---|---|---|
| P-01 Zombies | Entity AI, navigation, damage and persistence integration | Entity behavior components plus stable script hooks where needed | Archetype, target selection, attack outcome, death/drop and persistence |
| P-02 Combat | Server-side hit validation, ammo, durability and noise events | Server/world-side script validation and supported input path | Shot/melee outcomes, ammo conservation, idempotency, noise |
| P-03 Backpack | Inventory/container API and save serialization | Native container or approved UI/storage adapter feasibility gate | Capacity, transfer conservation, no nesting, save/reload |
| P-04 Craft/loot | Recipe/loot integration and vanilla table preservation | Recipe/loot tables and stable script support as applicable | Ingredient accounting, deterministic reward, one-time claim |
| P-05 Persistence/POI | World/player saved data and migration | Dynamic properties/pack persistence and migration | Stable IDs, discovery idempotency, reload consistency |
| P-06 HUD | Client presentation and input integration | Stable UI/input capability test | Correct displayed semantic values; UI pixels need not match |
| P-07 Packaging | Fabric JAR dependency and clean-profile smoke test | BP/RP manifest/dependency/import smoke test | Exact versions, no missing assets, hashes, no experimental API |
| P-08 Landmarks | World structure and interaction integration | Structure/world content and interaction harness | Market, Hospital and Police Station exist, function and persist |

Backpack UI/storage and firearm input/aiming remain explicit feasibility gates for Bedrock. A test harness must not conceal a missing player-facing interaction.

## 9. Evidence package

Each target attempt must produce a self-contained evidence package:
- run manifest JSON;
- test result JSON;
- exact source commit and manifest digest;
- artifact SHA-256 and artifact filename/type;
- Minecraft and loader/API versions;
- JDK/Gradle/Node/TypeScript versions where applicable;
- fixture ID, seed and initial/final normalized state;
- stdout/stderr, game logs, crash reports and content logs;
- import/load result;
- screenshots/video as supplementary evidence only;
- runner identity, timestamps and environment metadata;
- failure diagnostics and retry linkage.

Screenshots or video alone cannot prove ammo conservation, persistence integrity, idempotency or absence of duplication. Those require machine-readable state/log assertions.

Evidence must be immutable after finalization. Corrections create a superseding evidence record; they do not rewrite historical attempts.

## 10. Cross-edition parity evaluation

Parity is evaluated per case and per semantic field:
- `equivalent`: both targets satisfy the same contract;
- `different_by_design`: documented presentation/input difference with equivalent gameplay outcome;
- `not_equivalent`: observed behavior violates the shared contract;
- `not_assessed`: one or both target results are absent or blocked.

A parity pass requires:
1. valid Java evidence;
2. valid Bedrock evidence;
3. matching fixture and scenario intent;
4. all required semantic assertions pass;
5. documented allowed presentation differences;
6. no unresolved critical discrepancy.

One target passing while the other is blocked is not parity.

## 11. Performance and load testing

Performance thresholds must be defined only after baseline measurements on named reference hardware and target runtimes. Until then:
- collect tick duration, script duration, entity counts, memory where available, chunk activity and save duration;
- record active/near/distant simulation populations separately;
- use bounded fixtures and repeatable load profiles;
- do not invent universal numeric limits;
- block performance acceptance until numeric budgets and hardware profiles are approved.

Remote entities must not be simulated with unbounded per-tick work. Test cases must verify that distant simulation uses bounded/aggregated updates where the design requires it.

## 12. CI and artifact retention

Proposed CI workflow:
1. validate schemas and test catalog;
2. build Java target in pinned environment;
3. run Java unit/integration tests;
4. build and validate Bedrock BP/RP;
5. run Bedrock script tests;
6. run in-world suites where a licensed/automated runtime is available;
7. verify evidence manifests and hashes;
8. publish a combined report with separate target statuses.

CI may report `partially_verified` when only one target or only non-runtime stages completed. It must never label the full cross-edition prototype `passed` until required in-world gates and both target artifacts pass.

Retention policy, artifact size limits, licensed runtime availability and secrets management are operational decisions still to be approved. Test worlds must be disposable and isolated; no user credentials or private world saves may be placed in public artifacts.

## 13. Failure taxonomy and triage

Use stable categories:
- `BUILD`, `DEPENDENCY`, `SCHEMA`, `API_UNSUPPORTED`, `IMPORT_LOAD`, `RUNTIME_CRASH`, `ASSERTION`, `STATE_CORRUPTION`, `DUPLICATION`, `LOSS`, `PARITY`, `PERFORMANCE`, `INFRASTRUCTURE`, `EVIDENCE_INTEGRITY`.

Every failure includes first failing stage, case ID, target, reproduction fixture, expected/actual values, relevant log excerpts and whether it blocks the gate. Critical invariant failures block release regardless of aggregate pass percentage.

## 14. Gate exit policy

A prototype gate may be marked:
- `passed`: every critical case passes on both applicable targets; major/minor cases satisfy the test plan's exit policy; artifacts and evidence validate;
- `failed`: one or more product assertions/invariants fail;
- `blocked`: required target runtime/toolchain/capability is unavailable;
- `not_run`: no valid attempt exists.

No weighted average can hide a critical failure. Exceptions require a recorded decision, owner, rationale, affected targets, expiry/retest condition and explicit approval. An exception cannot waive item loss/duplication, unauthorized state mutation or evidence integrity without a separately approved risk decision.

## 15. Open decisions before implementation

1. Pin exact Gradle wrapper and confirm Fabric test integration for 26.3.
2. Select licensed/automatable Bedrock runtime and in-world harness.
3. Decide evidence storage/retention and maximum artifact sizes.
4. Approve reference hardware profiles and performance budgets.
5. Confirm Bedrock backpack storage/UI design and firearm input/aiming path.
6. Approve runner isolation, concurrency and retry limits.
7. Decide whether CI uses hosted runners, self-hosted runners or a hybrid.
8. Define signing/provenance policy for downloadable artifacts.

## 16. Current status and implementation boundary

- Automation architecture: designed, proposed.
- Java runner: not implemented.
- Bedrock runner: not implemented.
- Shared fixture engine: not implemented.
- CI workflows: not implemented.
- Evidence store: not implemented.
- Prototype test cases: 62 designed, 0 executed.
- Java runtime evidence: 0.
- Bedrock runtime evidence: 0.
- Cross-edition parity evidence: 0.
- Manifest revision 1: unapproved; approval records 0.
- No game build, pack import, in-world run or performance benchmark is claimed.

This specification is a design artifact and does not authorize code entry by itself.


## 17. Machine-readable evidence record

The draft record schema is `schemas/zombie-invasion-test-execution-evidence.v1.schema.json`. It describes one immutable test-case attempt on one target edition, including run identity, fixture/seed, exact runtime profile, assertion outcomes, normalized state snapshots, artifact hashes, failure taxonomy, retry linkage and evidence-integrity checks.

The schema was parsed as JSON after creation. This is not a formal JSON Schema validator run, and it does not validate any real execution record. The schema is a draft pending review and formal validation.


## 10. Deterministic fixture catalog integration

The 62-case prototype plan is supplemented by `docs/ZOMBIE_INVASION_PROTOTYPE_FIXTURE_CATALOG_V1.md` and `schemas/zombie-invasion-prototype-fixtures.v1.json`. The catalog provides eight isolated gate profiles, per-case fixture IDs and deterministic seed inputs. Each case runs independently on both targets, for 124 nominal target executions.

The runner must block rather than guess when a fixture depends on an unresolved value. Current unresolved inputs include zombie/weapon numeric tuning, backpack capacity and Bedrock UX, recipe/loot tables, POI coordinates, HUD thresholds, Java Gradle/Loom pinning and the Bedrock runtime harness. Fixture creation does not count as test execution; all cases remain `not_run` and evidence count remains zero.


## 11. Bedrock stable API allowlist enforcement

The runner's API allowlist must implement the exclusions in `docs/ZOMBIE_INVASION_BEDROCK_STABLE_API_CONSTRAINT_AUDIT_V1.md`. At minimum it must reject beta `world.beforeEvents.playerItemAttackEntity`, beta `BlockRecipeProcessingComponent`, experimental `minecraft:entity_storage`, experimental container-title support and experimental collision-box syntax. It must validate entity/AI JSON against the exact 26.60 schemas before attempting import.

A static allowlist check is necessary but insufficient: P-01, P-02, P-03 and P-06 still require actual clean-world runtime tests. The audit does not create a runner or evidence record.


## 12. Java toolchain resolver precondition

Before the Java runner can be implemented, its toolchain resolver must consume a reviewed exact profile. Current official Fabric sources identify the selector candidates and modern plugin ID, but do not pin the Gradle wrapper for the current Loom 1.19-SNAPSHOT/Fabric API 0.166.0+26.3 combination. The stable Loom 1.19 release must also be compared. The runner must not silently choose `latest` at execution time; the exact Gradle/JDK/Loom/Loader/API set must be frozen and hashed before a reproducible test run.


## 13. Feature-level platform decision input

Before a runner schedules a case, it must read `docs/ZOMBIE_INVASION_FEATURE_LEVEL_JAVA_BEDROCK_COMPATIBILITY_DECISIONS_V1.md` and `schemas/zombie-invasion-feature-platform-decisions.v1.json`. A feature marked `blocked_unverified` or `alternative_required` requires an explicit approved prototype path for that target. A `supported_candidate` label is not permission to skip the corresponding test. Tier B entries are not scheduled in the first-playable suite unless the scope revision is approved.


## 14. Persistence fault-injection and recovery evidence

The platform-neutral persistence proposal is defined in `docs/ZOMBIE_INVASION_PERSISTENCE_SAVE_MIGRATION_AND_RECOVERY_DESIGN_V1.md` with machine-readable companion `schemas/zombie-invasion-persistence-design.v1.json`. The logical record families, consistency groups and fault-injection boundaries are cataloged in `docs/ZOMBIE_INVASION_PERSISTENCE_RECORD_CATALOG_AND_FAULT_INJECTION_MATRIX_V1.md` and `schemas/zombie-invasion-persistence-record-catalog.v1.json`. The test runners must eventually support isolated failure injection at transaction prepare/apply/commit, snapshot write, journal compaction and migration staging/commit boundaries. They must verify all-or-nothing item/loot/POI mutations, duplicate replay rejection, preservation of the previous valid checkpoint, quarantine of the smallest safe corrupt record, and recovery without unrelated data loss.

These are refinements of existing P-03/P-05 cases, not additional executed cases. The current 62-case count and all `not_run` statuses remain unchanged. Java and Bedrock storage behavior and fault-injection capabilities remain technical proof obligations under DEC-016; unavailable injection/runtime must be reported as `blocked` or `not_run`, never `passed`.


## 15. Target persistence adapter proof sequence

The target-specific candidate primitives and prototype plan are recorded in `docs/ZOMBIE_INVASION_PERSISTENCE_JAVA_BEDROCK_ADAPTER_TECHNICAL_FEASIBILITY_REVIEW_V1.md` and `schemas/zombie-invasion-persistence-adapter-review.v1.json`.

- Java 26.3: prototype SavedData (NBT/Codec/dirty tracking); test persistent Data Attachments only for the entity/block/level/chunk ownership cases actually selected.
- Bedrock 26.60: prototype stable World Dynamic Properties using bounded versioned records; measure `getDynamicPropertyTotalByteCount()` and property boundaries. Do not interpret `setDynamicProperties` as an atomic transaction without fault-injection proof.
- Both: isolate disposable worlds, capture exact runtime and adapter versions, and retain original fixtures. Normal close/reopen is not a substitute for abrupt-interruption tests.

Nine prototype gates JP-01..JP-04, BP-01..BP-04 and X-01 are currently `not_run`. Documentation review does not satisfy the persistence gate, and no production storage adapter may claim parity before both runtime evidence sets pass.


## 16. Persistence prototype evidence contract

The detailed JP-01..JP-04, BP-01..BP-04 and X-01 execution protocol is in `docs/ZOMBIE_INVASION_PERSISTENCE_ADAPTER_PROTOTYPE_EXECUTION_PROTOCOL_V1.md` and `schemas/zombie-invasion-persistence-prototype-protocol.v1.json`. It defines disposable-world preconditions, exact steps, normalized-state checks, failure injection boundaries and evidence bundles. All nine gates remain `not_run`; do not claim pass from ordinary close/reopen alone.


## 10. World simulation prototype suite

The world simulation suite adds ten proposed cases, WS-01 through WS-10, covering logical clock persistence, calendar parity, region lifecycle, interrupted catch-up, aggregate hordes, unloaded NPC/settlement progression, resource conservation, bounded scheduling, cross-edition semantic comparison and offline clock manipulation. The detailed procedures and required evidence are defined in `docs/ZOMBIE_INVASION_WORLD_SIMULATION_PROTOTYPE_EXECUTION_PROTOCOL_V1.md` and `schemas/zombie-invasion-world-simulation-prototype-protocol.v1.json`. All cases remain `not_run`; they do not alter the existing 62-case first-playable suite or imply implementation.
