# Zombie Invasion — Persistence Adapter Prototype Execution Protocol v1

**Document ID:** ZI-PERSISTENCE-PROTOTYPE-PROTOCOL-001  
**Version:** 1.0  
**Date:** 2026-11-30  
**Status:** DESIGN — PROPOSED, NOT EXECUTED  
**Parent review:** `docs/ZOMBIE_INVASION_PERSISTENCE_JAVA_BEDROCK_ADAPTER_TECHNICAL_FEASIBILITY_REVIEW_V1.md`  
**Machine-readable protocol:** `schemas/zombie-invasion-persistence-prototype-protocol.v1.json`  
**Decision gate:** DEC-016

## 1. Execution rules

1. Every prototype runs in a disposable, separately named test world. Never run corruption or interruption tests on the only copy of a user world.
2. Pin and record Minecraft version, loader/API version, pack/mod build, device/OS/runtime, fixture revision and test harness revision.
3. Capture the pristine fixture before every destructive test. Compute and retain a source fixture hash where the environment permits.
4. Each gate is independent. A pass in one gate cannot imply a pass in another.
5. A normal world close/reopen test proves only ordinary persistence behavior. It does not prove abrupt-crash durability.
6. A successful setter/API call does not prove the data reached durable storage.
7. Any unrepeatable failure boundary is `blocked`, not `passed`.
8. Any unavailable target runtime is `not_run`, not a substitute result from the other edition.
9. Never change a production manifest, first-slice tier, or catalog status as a side effect of prototype testing.
10. Preserve all raw logs, test inputs, pre/post normalized state and failure reports.

## 2. Common fixture

Use a deterministic disposable world with:
- one stable world ID and map revision;
- one player fixture with a stable test identity;
- three canonical POIs representing Market, Hospital and Police Station;
- two independent inventory containers and one backpack container;
- one loot source with a fixed seed and a one-time reward;
- one weapon/ammunition fixture;
- one migration source record at the declared prior schema version;
- one deliberately corruptible record that is not referenced by the other fixtures;
- one known-good checkpoint and a committed transaction journal prefix.

Fixture IDs and expected payloads must be generated from the approved fixture catalog. Do not invent IDs ad hoc during a test run.

## 3. Gate protocol — Java 26.3 + Fabric

### JP-01 — SavedData durable baseline

**Objective:** Prove the selected Java 26.3 SavedData implementation survives ordinary world close/reopen.

**Preconditions:** Isolated minimal Fabric 26.3 project; selected compatible Loom/Gradle/JDK combination recorded; disposable world; one namespaced SavedData record with a Codec.

**Procedure:**
1. Create the test world and write a record with known stable ID, schema version and payload.
2. Mutate one field and call `setDirty()`.
3. Close the world through the normal supported lifecycle.
4. Reopen the same world.
5. Load the record and compare every canonical field with the expected fixture.
6. Repeat with a second mutation and verify monotonic revision handling.

**Pass:** Exact canonical record survives both reopen cycles; no default replacement, duplicate record or revision rollback; logs identify the exact target and build.

**Fail:** Record missing, malformed, reset, duplicated or silently defaulted.

**Does not prove:** Abrupt crash consistency, multi-file atomicity, storage capacity, corruption recovery or migration.

### JP-02 — Java migration and corruption isolation

**Objective:** Prove supported version migration and bounded corruption handling on copied test worlds.

**Procedure:**
1. Load a fixture containing a declared supported source schema.
2. Stage the target schema output without overwriting source data.
3. Validate all domain invariants and references.
4. Commit migration and reopen the world.
5. Re-run loader to confirm migration is not applied twice.
6. Repeat with interruption before migration commit and verify source remains authoritative.
7. Repeat with one malformed isolated record and verify it is quarantined without resetting unrelated valid records.
8. Preserve and compare original fixture copy.

**Pass:** Supported migration is deterministic and idempotent; pre-commit interruption retains source; corrupt isolated record is reported and does not destroy unrelated healthy data; no silent downgrade or world reset.

**Fail:** Partial migration becomes authoritative, migration repeats, unrelated state disappears, or corrupt data is silently replaced.

**Blocked:** The runtime does not expose a reproducible safe interruption/corruption boundary.

### JP-03 — Java persistent Data Attachment lifecycle

**Objective:** Determine whether any selected first-slice data needs scoped persistent attachments.

**Procedure:**
1. Register a minimal persistent Entity Attachment with a Codec during mod initialization.
2. Verify entity state after normal world reopen.
3. Separately test player death/respawn and entity replacement; do not enable copy-on-death unless that behavior is the explicit test.
4. If required by the selected ownership map, repeat independently for Block Entity, Level and Chunk attachments.
5. For chunk data, unload/reload the chunk and reopen the world.
6. Verify no attachment and SavedData copy both claim the same canonical field.

**Pass:** Only the selected scoped lifecycle is proven, stable IDs and ownership are preserved, and no duplicate source of truth exists.

**Fail:** Attachment disappears unexpectedly, follows the wrong entity lifecycle, duplicates canonical state or causes inconsistent references.

**Not applicable:** If the approved first slice has no use case for a given attachment scope, record it as not applicable with rationale; do not implement it speculatively.

### JP-04 — Java transaction recovery

**Objective:** Prove logical atomicity for a multi-record mutation using the chosen SavedData layout.

**Procedure:**
1. Begin with known inventory, backpack, loot and POI fixture states.
2. Execute one logical transfer or loot-claim transaction with a stable transaction ID.
3. Inject interruption before prepare, after prepare, between mutations, after mutation but before commit marker, and after commit before event publication wherever the harness can reliably control the boundary.
4. Reopen and run recovery.
5. Replay the same transaction ID.
6. Compare normalized pre/post state and event count.

**Pass:** Each attempt resolves to one complete committed outcome or one complete aborted outcome; item totals are conserved; reward and event occur at most once; previous checkpoint remains valid.

**Fail:** Partial transfer, lost/duplicated items, duplicated loot reward, duplicate event or unrecoverable world state.

**Blocked:** Internal save ordering or crash boundary cannot be reproduced; ordinary shutdown is not a substitute.

## 4. Gate protocol — Bedrock 26.60 + stable Script API 2.11.0

### BP-01 — World Dynamic Property durable baseline

**Objective:** Prove ordinary close/reopen persistence of stable World Dynamic Properties.

**Preconditions:** Bedrock 26.60; manifest pins `@minecraft/server` 2.11.0; experimental APIs disabled; disposable world.

**Procedure:**
1. Write scalar values and a bounded JSON-string record using a pack-owned namespaced key.
2. Read each value back and verify type and payload.
3. Enumerate property IDs and record `getDynamicPropertyTotalByteCount()`.
4. Close the world normally and reopen it.
5. Repeat reads and compare exact canonical record fields.
6. Verify no unowned key is modified or cleared.

**Pass:** Values and exact payload survive reopen; types remain correct; namespace is isolated.

**Fail:** Values are missing, coerced, malformed, reset or overwritten.

**Does not prove:** Maximum capacity, atomic multi-key writes, interruption ordering or crash durability.

### BP-02 — Bedrock measured capacity envelope

**Objective:** Empirically measure usable per-value and aggregate dynamic-property boundaries on the exact target runtime.

**Procedure:**
1. Begin with an empty disposable fixture.
2. Increase serialized string payload sizes using a recorded deterministic step schedule.
3. For each attempt, record payload byte length, key length, property count, total byte count before/after, success/error and readback integrity.
4. Test aggregate growth with multiple independently versioned keys.
5. Repeat boundary attempts on a fresh world to assess repeatability.
6. Record the maximum successful observed size separately from the conservative operational budget.
7. Test enumeration and readback cost at each measured scale.

**Pass:** Repeatable measured envelope and conservative operational budget are documented for the exact runtime/device profile, including failure behavior.

**Fail:** Silent truncation, partial/corrupt readback, unexpected key collision or unbounded failure behavior.

**Important:** The result is an empirical profile, not a universal Minecraft quota. Do not infer a global limit from one device or one run.

### BP-03 — Bedrock staged generation and interrupted commit

**Objective:** Determine whether a staged record generation plus manifest pointer can survive interruptions.

**Procedure:**
1. Write and validate a known-good generation A and its manifest.
2. Stage generation B under distinct immutable keys.
3. Read back and validate every staged record.
4. Update the candidate active-generation pointer only after staging validation.
5. Interrupt at each reproducible boundary: before staging, during staging, after staging before pointer update, immediately after pointer update, and after cleanup begins.
6. Reopen the world and classify the active pointer, generation A, generation B and orphaned staging records.
7. Repeat under normal close/reopen and any supported abrupt-stop method.
8. Do not delete generation A until the test explicitly proves the replacement generation remains recoverable.

**Pass:** Every interruption loads either complete A or complete B; no mixed generation; no missing references; old generation remains recoverable until the new commit is proven.

**Fail:** Pointer references incomplete data, writes appear out of order, or the world loads a mixed/partial generation.

**Blocked:** If the environment cannot reproduce hard interruption or establish write persistence ordering, the protocol remains unproven. A successful normal reopen is insufficient.

### BP-04 — Bedrock transaction recovery

**Objective:** Prove item/loot/POI consistency across the selected dynamic-property transaction protocol.

**Procedure:**
1. Use the common inventory, backpack, loot and POI fixture.
2. Execute a multi-record transfer or one-time loot claim with a stable transaction ID.
3. Inject interruption at the same logical boundaries as JP-04 where reproducible.
4. Reopen, recover and replay the transaction ID.
5. Verify total item conservation, reward uniqueness, POI discovery and event uniqueness.
6. Compare state to the normalized shared contract.

**Pass:** Complete committed or complete aborted outcome; no duplicated/lost mutation; all recovery records are valid and diagnosable.

**Fail:** Partial mutation, duplicate reward, data loss or unresolvable commit ambiguity.

**Blocked:** No reliable way to establish interruption boundary or durable write ordering.

## 5. Cross-edition gate

### X-01 — Normalized semantic parity

**Objective:** Compare the same canonical fixtures after each edition independently passes its relevant persistence gates.

**Procedure:**
1. Execute the same fixture revision and seed on Java and Bedrock.
2. Capture normalized state before and after each operation.
3. Compare canonical IDs, record versions, inventory quantities, ammo, durability, loot depletion, POI discovery, checkpoint/migration state and recovery disposition.
4. Ignore native NBT/property representation and platform runtime IDs.
5. Apply only explicit fixture-approved tolerances.
6. Attach both target evidence bundles.

**Pass:** All exact authoritative invariants match; all bounded tolerances are explicit; no missing target evidence.

**Fail:** Any exact invariant differs or one platform loses/duplicates durable state.

**Blocked:** Either target's prerequisite evidence is incomplete.

## 6. Evidence bundle contract

Each gate execution must emit:
- `run_id`, `gate_id`, status and UTC timestamp;
- exact Minecraft, loader/API, pack/mod, JDK/Gradle/Loom and OS/device versions as applicable;
- source commit and built artifact SHA-256;
- fixture ID, fixture revision and deterministic seed;
- world copy identity and pristine fixture hash;
- test step and injected failure boundary;
- raw API error/log output;
- serialized record/property inventory and measured byte counts where relevant;
- normalized before/after state;
- recovery report and quarantined record references;
- pass/fail/blocked rationale;
- operator/tooling identity and repeat-run link.

No evidence bundle may include private user-world data. Test worlds must contain synthetic fixtures only.

## 7. Status rules

- `passed`: every required assertion has complete evidence on the exact target.
- `failed`: a required invariant was violated.
- `blocked`: the target/runtime/tooling cannot execute or observe a required assertion.
- `not_run`: no attempt was made.
- `not_applicable`: the case is outside the approved scope, with a recorded rationale.

Do not convert blocked to passed through a documentation citation, code inspection, or normal close/reopen test. Do not convert one edition's pass into a cross-edition pass.

## 8. Current execution state

All gates JP-01, JP-02, JP-03, JP-04, BP-01, BP-02, BP-03, BP-04 and X-01 are `not_run`. This document is an execution protocol only. No source code, test harness, disposable world or evidence bundle has been created by this document update. DEC-016 remains open.
