# Zombie Invasion — Master Design Closure Register v1

**Date:** 2026-11-29  
**Status:** Open; design closure in progress; not approved  
**Machine-readable register:** `schemas/zombie-invasion-design-closure-register.v1.json`  
**Manifest:** revision 1, `not_approved`

## 1. Purpose and control rules

This register consolidates the remaining decisions and proof obligations that prevent a safe first-playable scope freeze and production implementation. It distinguishes user decisions from technical proof and design-resolution work.

The register does not narrow the overall game vision. It only identifies what must be decided or proven for the first playable slice. No unspecified value is silently invented. Bedrock experimental APIs remain disabled. A documentation-level `supported_candidate` is not runtime proof.

## 2. Current closure summary

| Type | Count |
|---|---:|
| Total open decisions | 24 |
| User decision required | 12 |
| Technical proof required | 7 |
| Design resolution required | 5 |
| Closed | 0 |

## 3. Decision register

| ID | Subject | Type | Blocking gate |
|---|---|---|---|
| DEC-001 | Exact first-slice feature scope (84 IDs; Tier A 72 / Tier B 12) | `user_decision_required` | manifest_scope |
| DEC-002 | 25 incoming dependencies outside candidate scope | `design_resolution_required` | scope_dependency_closure |
| DEC-003 | Bedrock backpack storage representation | `technical_proof_required` | P-03 |
| DEC-004 | Backpack capacity and slot semantics | `user_decision_required` | P-03 |
| DEC-005 | Bedrock firearm input, aim and authoritative hit validation | `technical_proof_required` | P-02 |
| DEC-006 | Canonical combat balance values | `user_decision_required` | P-01/P-02 |
| DEC-007 | Zombie archetype numeric tuning | `user_decision_required` | P-01 |
| DEC-008 | First-slice recipe and loot fixture | `user_decision_required` | P-04 |
| DEC-009 | Market/Hospital/Police Station map coordinates and geometry | `design_resolution_required` | P-05/P-08 |
| DEC-010 | Hospital/medical interaction and loot outputs | `user_decision_required` | P-08 |
| DEC-011 | Critical HUD information and native Bedrock fallback | `user_decision_required` | P-06 |
| DEC-012 | Fabric Loom and exact Gradle/JDK pin | `technical_proof_required` | P-07 |
| DEC-013 | Bedrock BP/RP pack formats, dependencies and minimum engine | `technical_proof_required` | P-07 |
| DEC-014 | Licensed Bedrock runtime and automated in-world harness | `technical_proof_required` | P-01..P-08 |
| DEC-015 | Fabric GameTest/integration test mechanism | `technical_proof_required` | P-01..P-08 |
| DEC-016 | Persistence schema bounds, migration and corruption recovery | `design_resolution_required` | P-03/P-05 |
| DEC-017 | Death/drop/restart policy | `user_decision_required` | Gameplay scope |
| DEC-018 | Performance hardware baseline and budgets | `user_decision_required` | All gates |
| DEC-019 | Formal JSON Schema validation and canonicalization | `technical_proof_required` | Manifest/test contracts |
| DEC-020 | Manifest revision 2 approval and component ownership | `user_decision_required` | Manifest governance |
| DEC-021 | Java/Bedrock semantic parity acceptance thresholds | `design_resolution_required` | All gates |
| DEC-022 | Runner isolation, CI hosting and evidence retention | `user_decision_required` | Automation pipeline |
| DEC-023 | Long-term systems excluded from first playable | `user_decision_required` | Scope boundary |

## 4. Closure requirements

### DEC-001 — Exact first-slice feature scope (84 IDs; Tier A 72 / Tier B 12)

**Required action:** User must approve, remove or promote exact feature IDs; preserve 232-feature catalog status.

**Closure evidence:** Manifest revision 2 contains only the explicitly approved feature IDs and rationale; all IDs trace to requirements and tests.

**Blocks:** Production generation and implementation

### DEC-002 — 25 incoming dependencies outside candidate scope

**Required action:** For each edge, promote the source feature or define a bounded sub-capability with explicit exclusions.

**Closure evidence:** Every incoming edge has one approved disposition and a test proving no hidden dependency.

**Blocks:** Manifest approval

### DEC-003 — Bedrock backpack storage representation

**Required action:** Prototype stable 2.11.0 representation without entity_storage or experimental APIs; compare native container, script-backed records and UI alternatives.

**Closure evidence:** Two distinct backpacks; capacity; partial/full transfer; item identity; no loss/duplication; disconnect; save/reopen; corruption recovery.

**Blocks:** P-03 and Bedrock first-slice approval

### DEC-004 — Backpack capacity and slot semantics

**Required action:** Choose capacity model and exact first-slice parameter C after UI/storage prototype; nested backpacks remain rejected.

**Closure evidence:** C slots accept; C+1 rejected/retained; conservation tests pass on both targets.

**Blocks:** Fixture exact-value lock

### DEC-005 — Bedrock firearm input, aim and authoritative hit validation

**Required action:** Prototype stable-only input/projectile/damage path; exclude beta playerItemAttackEntity and experimental APIs.

**Closure evidence:** Accepted/rejected shots; range/LOS/cooldown/ammo/action id; no duplicate damage; normalized outcome parity.

**Blocks:** P-02 and Bedrock first-slice approval

### DEC-006 — Canonical combat balance values

**Required action:** Approve minimal first-slice damage, health, reach, cooldown, reload, noise and durability values; do not set long-term balance globally.

**Closure evidence:** Versioned balance fixture with exact expected states and reproducible outcomes.

**Blocks:** P-01/P-02 executable fixtures

### DEC-007 — Zombie archetype numeric tuning

**Required action:** Approve Walker, Runner and Brute health, damage, movement, detection and attack cadence for first slice.

**Closure evidence:** Each archetype has deterministic spawn/AI/attack/death expected state and target-specific acceptance.

**Blocks:** P-01 executable fixtures

### DEC-008 — First-slice recipe and loot fixture

**Required action:** Select one vanilla-table regression and one mod recipe plus a deterministic loot container/table with exact item outcomes.

**Closure evidence:** Same seed and same version produce exact outputs; one-time loot and failed grant behavior proven.

**Blocks:** P-04 executable fixture

### DEC-009 — Market/Hospital/Police Station map coordinates and geometry

**Required action:** Freeze compact map bounds, POI IDs, coordinates, route dimensions, spawn/safehouse and navigation lanes.

**Closure evidence:** All three POIs load and interact; navigation route is traversable; coordinates and stable IDs survive save/reload.

**Blocks:** P-05/P-08 fixture lock

### DEC-010 — Hospital/medical interaction and loot outputs

**Required action:** Define minimum first-slice medical interaction and exact fixture outputs; broader medicine system remains separate.

**Closure evidence:** Repeatable interaction changes authoritative player state and grants exactly defined items.

**Blocks:** P-08 fixture lock

### DEC-011 — Critical HUD information and native Bedrock fallback

**Required action:** Approve minimum critical information/actions; use stable Bedrock native surfaces where required, not experimental custom container/HUD assumptions.

**Closure evidence:** Keyboard/mouse and touch/controller acceptance; stale state and accessibility checks; no hidden gameplay disadvantage.

**Blocks:** P-06 executable fixture

### DEC-012 — Fabric Loom and exact Gradle/JDK pin

**Required action:** Compare official Loom 1.19 stable and 1.19-SNAPSHOT; verify exact Gradle wrapper and JDK patch in isolated minimal project.

**Closure evidence:** Clean reproducible compile with exact versions and artifact hash; no floating latest dependencies.

**Blocks:** Java P-07

### DEC-013 — Bedrock BP/RP pack formats, dependencies and minimum engine

**Required action:** Resolve exact manifest format versions, UUID/dependency declarations and 26.60 minimum engine compatibility from official docs and clean import.

**Closure evidence:** Clean 26.60 import with experiments disabled; zero blocking content errors; hashes/logs retained.

**Blocks:** Bedrock P-07

### DEC-014 — Licensed Bedrock runtime and automated in-world harness

**Required action:** Determine available licensed runtime, supported automation interface and CI runner isolation; do not assume a headless server can execute full client gameplay.

**Closure evidence:** Repeatable in-world tests can spawn actors, issue inputs, inspect authoritative state and export logs on 26.60.

**Blocks:** Bedrock test execution

### DEC-015 — Fabric GameTest/integration test mechanism

**Required action:** Verify exact GameTest integration against selected Fabric/Loom/Gradle combination; identify client-only tests requiring manual/GUI harness.

**Closure evidence:** Clean test execution and evidence export for required cases; unsupported cases explicitly marked manual.

**Blocks:** Java test execution

### DEC-016 — Persistence schema bounds, migration and corruption recovery

**Required action:** Review the proposed durable/derived/ephemeral state classes, versioned record envelope, recoverable transaction model, snapshot/journal checkpoints, staged idempotent migration, last-known-good preservation and smallest-safe-unit corruption quarantine. Resolve measured record/storage bounds and prove Java and Bedrock adapter capabilities; do not invent limits.

**Closure evidence:** User-reviewed persistence contract; measured target-specific limits; Java and Bedrock save/reload, supported migration, interrupted migration before/after commit, duplicate transaction replay, multi-record atomicity, malformed/integrity-invalid record quarantine and recovery tests pass without unrelated data loss. All evidence is target/version/fixture-bound.

**Design artifacts:** `docs/ZOMBIE_INVASION_PERSISTENCE_SAVE_MIGRATION_AND_RECOVERY_DESIGN_V1.md`; `schemas/zombie-invasion-persistence-design.v1.json`; `docs/ZOMBIE_INVASION_PERSISTENCE_RECORD_CATALOG_AND_FAULT_INJECTION_MATRIX_V1.md`; `schemas/zombie-invasion-persistence-record-catalog.v1.json`.

**Blocks:** Persistence contract freeze. DEC-016 remains open; the proposal does not authorize implementation or claim a runtime proof.

### DEC-017 — Death/drop/restart policy

**Required action:** Choose what persists, drops, resets or is recoverable on death; keep current scenario proposal unapproved.

**Closure evidence:** Deterministic death/restart tests match the approved policy across both editions.

**Blocks:** If included in first slice

### DEC-018 — Performance hardware baseline and budgets

**Required action:** Name target devices/world scale and approve measurable frame-time, memory, entity-count and save-time budgets.

**Closure evidence:** Benchmark evidence records hardware/runtime and meets explicit thresholds; no arbitrary budget.

**Blocks:** Performance acceptance

### DEC-019 — Formal JSON Schema validation and canonicalization

**Required action:** Run declared JSON Schema dialect validator; define canonical serialization and digest generation; fix schema errors before digest.

**Closure evidence:** All machine-readable contracts validate; canonical digest reproducible; negative fixtures rejected.

**Blocks:** Manifest/contract freeze

### DEC-020 — Manifest revision 2 approval and component ownership

**Required action:** After scope/dependency and platform alternatives close, review exact requirements/components/owners/dependencies and approve digest.

**Closure evidence:** Approval record references exact immutable manifest revision/digest and authorized decision.

**Blocks:** Code entry

### DEC-021 — Java/Bedrock semantic parity acceptance thresholds

**Required action:** Define which differences are presentation-only and which gameplay outcomes must normalize identically.

**Closure evidence:** Parity comparator covers authoritative state/events and reports accepted tolerances explicitly.

**Blocks:** Cross-edition acceptance

### DEC-022 — Runner isolation, CI hosting and evidence retention

**Required action:** Choose hosted/self-hosted/hybrid runner, concurrency, storage retention and access controls after Bedrock runtime feasibility.

**Closure evidence:** Isolated reproducible jobs, immutable evidence, retention policy and no cross-run state leakage.

**Blocks:** Automation deployment

### DEC-023 — Long-term systems excluded from first playable

**Required action:** Confirm which broad systems (seasons, advanced vehicles, multiplayer, factions depth, trains/boats/helicopters, economy, campaign) remain later-phase.

**Closure evidence:** Explicit phase map prevents accidental Tier B/long-term scope creep.

**Blocks:** First-slice scope freeze


## 5. Recommended closure order

1. **Scope and dependency boundary:** DEC-001, DEC-002, DEC-023. Confirm the actual first-playable feature IDs and resolve all 25 incoming dependency edges.
2. **Critical cross-edition feasibility:** DEC-003, DEC-005, DEC-011, DEC-012, DEC-013, DEC-014, DEC-015. Prove the stable Bedrock alternatives and exact Java/Bedrock build/test environments.
3. **Minimum gameplay fixture values:** DEC-004, DEC-006, DEC-007, DEC-008, DEC-009, DEC-010. Lock only the values required by P-01 through P-08.
4. **Data and acceptance contracts:** DEC-016, DEC-019, DEC-021. Freeze migration, schema validation and parity semantics.
5. **Governance and operational readiness:** DEC-017, DEC-018, DEC-022, DEC-020. Approve only the decisions relevant to the selected first-slice scope, then approve the exact manifest digest.

## 6. Code-entry gate

Production mod implementation remains blocked until all applicable requirements below are satisfied:

- Exact first-slice feature IDs and all incoming dependencies have approved dispositions.
- Bedrock backpack, combat and UI paths work using stable APIs with experiments disabled.
- Java toolchain and Bedrock pack/runtime profiles are pinned and reproducible.
- Required prototype cases have executable fixtures and expected normalized states.
- All critical P-01 to P-08 cases have passed on both editions, or an explicit, documented scope revision removes a case.
- Persistence, packaging, security and evidence integrity checks are accepted.
- Manifest revision 2 is structurally valid, canonicalized and explicitly approved against its digest.
- The user explicitly authorizes the production code phase.

A passed static JSON validation, a successful package build, or a documentation review alone does not satisfy the gameplay runtime gate.

## 7. Current non-claims

- No decision in this register is marked closed.
- No manifest approval exists.
- No Java mod or Bedrock add-on has been built.
- No Bedrock stable-API prototype has been run.
- No target game tests have passed.
- No Java/Bedrock semantic parity is proven.
- The overall feature catalog remains 232 planned records; this register does not upgrade implementation or platform status.


## 67. External dependency closure proposal

The 25 incoming dependency edges have now been individually reviewed in `docs/ZOMBIE_INVASION_EXTERNAL_DEPENDENCY_CLOSURE_REVIEW_V1.md` and `schemas/zombie-invasion-external-dependency-closure.v1.json`. Proposed dispositions: 4 Studio pipeline requirements, 12 bounded sub-capabilities, 3 split/bounded sub-capabilities and 6 conditional/non-applicable first-slice edges.

This is not approval. DEC-002 remains open until the user approves/revises the exact scope and each edge is recorded in a revised scope map. Manifest revision 1 is unchanged and unapproved.


## 5.1 DEC-021 — Semantic parity policy proposal

A five-class policy has been drafted: exact authoritative, bounded numeric, temporal behavior, presentation-only and platform capability. It requires exact equality for canonical IDs, item/resource counts, combat outcomes, loot, POI state and persistence; timing/continuous tolerances must be explicitly fixture-defined; presentation can differ only without gameplay disadvantage. Missing evidence is blocked, not passed. See `docs/ZOMBIE_INVASION_CROSS_EDITION_SEMANTIC_PARITY_POLICY_V1.md` and `schemas/zombie-invasion-cross-edition-semantic-parity-policy.v1.json`. This is a proposal only; DEC-021 remains open pending explicit approval and no parity tests have run.


## 68. DEC-016 — Persistence target adapter feasibility review

Official documentation supports candidate primitives, not durability proof. Java 26.3 candidate: Minecraft Saved Data (NBT + Codec + dirty tracking) for world-level records; persistent Fabric Data Attachments only for narrowly scoped entity/block/level/chunk ownership. Bedrock 26.60 candidate: stable `@minecraft/server` 2.11.0 World Dynamic Properties; a staged-generation/manifest-pointer write protocol remains an unproven hypothesis because atomic multi-property writes and crash-flush ordering are not documented. See `docs/ZOMBIE_INVASION_PERSISTENCE_JAVA_BEDROCK_ADAPTER_TECHNICAL_FEASIBILITY_REVIEW_V1.md` and `schemas/zombie-invasion-persistence-adapter-review.v1.json`.

Nine prototype gates are defined (JP-01..JP-04, BP-01..BP-04, X-01); all remain `not_run`. No numeric storage limit, atomicity guarantee or platform parity is asserted. DEC-016 remains `design_resolution_required`; no implementation or test authorization is implied.


## 69. DEC-016 — Persistence prototype execution protocol

The nine target-specific persistence prototype gates have exact preconditions, steps, pass/fail/blocked rules and evidence requirements in `docs/ZOMBIE_INVASION_PERSISTENCE_ADAPTER_PROTOTYPE_EXECUTION_PROTOCOL_V1.md` and `schemas/zombie-invasion-persistence-prototype-protocol.v1.json`. Every gate remains `not_run`. Normal close/reopen is explicitly not treated as crash-consistency proof; no user world may be used for destructive corruption testing. DEC-016 remains open.

| DEC-024 | World clock, offline progression and unloaded-region simulation contract | `design_resolution_required` | World simulation and persistence |

### DEC-024 — World clock, offline progression and unloaded-region simulation contract

**Required action:** Review the proposed logical clock/calendar, region simulation tiers, offline progression policy, aggregate horde movement, NPC/settlement catch-up, resource interval transitions, deterministic event ordering and bounded resumable scheduler. Select an explicit offline progression policy and resolve exact calendar/region/rate/performance parameters only when supported by target prototypes. Preserve the user-requested broad systems; do not silently move long-term features into the first playable slice.

**Closure evidence:** Approved versioned world-simulation contract; target-specific WS-01..WS-10 prototype evidence; interrupted interval replay without duplicate mutations; region unload/reload preservation; aggregate population and resource conservation; bounded catch-up performance on named hardware; Java/Bedrock canonical outcome comparison. Offline policy and first-slice applicability explicitly approved.

**Design artifacts:** `docs/ZOMBIE_INVASION_WORLD_SIMULATION_OFFLINE_REGION_PROGRESSION_DESIGN_V1.md`; `schemas/zombie-invasion-world-simulation.v1.json`.

**Blocks:** World simulation contract freeze and dependent implementation.
