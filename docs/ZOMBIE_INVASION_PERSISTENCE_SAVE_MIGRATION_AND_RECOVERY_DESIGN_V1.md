# Zombie Invasion — Persistence, Save Migration and Recovery Design v1

**Document ID:** ZI-PERSISTENCE-001  
**Version:** 1.0  
**Date:** 2026-11-29  
**Status:** DESIGN — PROPOSED, NOT APPROVED, NOT IMPLEMENTED  
**Targets:** Java 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Related decision:** DEC-016 — Persistence schema bounds, migration and corruption recovery  
**Related contracts:** `docs/ZOMBIE_INVASION_SHARED_GAMEPLAY_CONTRACTS_AND_PLATFORM_ADAPTER_INTERFACE_V1.md`  
**Machine-readable design record:** `schemas/zombie-invasion-persistence-design.v1.json`

> This is a platform-neutral persistence design and a set of proof requirements. It is not a claim that either edition currently implements this design. No save format, record-size limit, storage quota, runtime API capability or recovery behavior is considered proven until tested on the pinned target versions.

## 1. Purpose

Define how durable Zombie Invasion state is identified, written, loaded, migrated, validated, backed up and recovered without losing unrelated world data.

The design must protect:
- player identity, survival state, injuries and inventory;
- backpack contents and item durability;
- zombie/world scenario state where persistence is required;
- POI discovery, interaction and depleted-loot state;
- player-built structures, ownership, claims and defenses;
- NPC identity, recruitment, faction and durable task state;
- water, power, storage, production and other enabled infrastructure;
- world/map identity, region identity, authored landmarks and stable coordinates;
- campaign and progression state when those systems are enabled.

The persistence layer must not serialize transient presentation details as authoritative gameplay facts.

## 2. Non-negotiable invariants

1. **No silent reset.** A failed load or migration must never silently create a fresh world over the only existing save.
2. **No unrelated data loss.** A damaged record must not invalidate independent healthy records unless an explicit integrity dependency requires quarantine of the containing transaction.
3. **Stable identity.** Durable entities and records use canonical IDs, not runtime object handles or display names.
4. **Versioned records.** Every durable envelope identifies its record type, schema version, stable ID and integrity metadata.
5. **Atomic gameplay mutations.** A multi-record operation is either fully applied or recoverably completed/rolled back; partial item creation/deletion is forbidden.
6. **Idempotent replay.** Replaying a committed event or transaction cannot award loot, consume ammo, transfer items or discover a POI twice.
7. **Migration is explicit.** Only declared source-to-target migration paths are accepted. Unknown future versions are not guessed.
8. **Backup before destructive transformation.** Migration never overwrites the last known-good source until the new state has passed validation and a commit marker is durable.
9. **Fail closed.** Missing, contradictory or unverifiable state is surfaced as blocked/quarantined, not treated as a pass or as zero/default gameplay state.
10. **Edition parity is semantic.** Java and Bedrock may use different storage mechanisms, but durable canonical outcomes must match the approved contract.

## 3. State classification

Every persisted field must be classified before implementation.

| Class | Meaning | Save policy | Examples |
|---|---|---|---|
| Authoritative durable | Changes future gameplay and must survive restart | Persist | inventory, ammo, durability, health, injuries, POI discovery, loot depletion, ownership |
| Authoritative checkpointed | Durable state that can be reconstructed from a committed journal/checkpoint | Persist through snapshot and/or journal | accepted crafting, item transfers, structure placement, faction changes |
| Derived/cache | Recomputable from authoritative records | Do not treat as source of truth; rebuild or invalidate | nearby POI cache, navigation cache, rendered map labels |
| Ephemeral | Exists only during a live session and has no approved restart meaning | Do not persist by default | open menu, camera interpolation, temporary particles, local UI focus |
| Diagnostic/evidence | Supports audit, recovery and tests | Retain under separate evidence/diagnostic policy | migration report, corrupt-record quarantine metadata, transaction journal |

A field may not move between classes without a schema/design revision. If an ephemeral event changes durable gameplay, the resulting accepted state transition must be persisted.

## 4. Canonical identity and record envelope

### 4.1 Stable identity

Use immutable canonical IDs for:
- `world_id`, `map_id`, `region_id`, `poi_id`;
- `player_id`, `npc_id`, `faction_id`;
- `structure_id`, `claim_id`, `vehicle_id`;
- `item_instance_id` where individual identity matters;
- `transaction_id`, `event_id`, `checkpoint_id`.

Minecraft runtime entity IDs, object references, array positions, localized names and coordinates alone are not stable identities. Coordinates remain attributes and may be validated against the map revision; they are not a substitute for a POI ID.

### 4.2 Common envelope

Each durable record should contain:
- `record_type`;
- `record_id` (canonical stable ID);
- `schema_version`;
- `world_id`;
- `created_at` and `updated_at` in a documented logical-time representation;
- `revision` or monotonic record sequence;
- `payload`;
- `integrity` metadata over a canonical serialization;
- optional `last_transaction_id`.

The exact serialization, digest algorithm, timestamp representation and canonicalization rules are unresolved until DEC-019 is closed. Do not invent a checksum format independently in each adapter.

### 4.3 Referential integrity

Records that reference another durable record must identify the referenced canonical ID and define deletion/orphan behavior. Missing references produce a diagnostic and a bounded recovery action. The loader must not silently bind an orphaned record to a different entity that happens to occupy the same runtime slot or coordinates.

## 5. Transaction and write model

### 5.1 Logical transaction

All state-changing operations pass through a shared transaction contract:

1. Validate request, actor authority, expected record revisions and preconditions.
2. Derive a stable transaction ID and idempotency key.
3. Construct the complete intended mutation set.
4. Validate invariants (item conservation, capacity, ownership, one-time loot, etc.).
5. Write a prepared transaction record or equivalent platform-safe marker.
6. Apply all mutations.
7. Persist a commit marker / committed revision.
8. Publish normalized gameplay events only for the committed outcome.
9. Mark the transaction as finalized when safe.

A crash between steps must be recoverable from durable evidence. The exact native implementation may differ by edition.

### 5.2 Snapshot plus journal proposal

Recommended logical model:
- periodic validated snapshots provide bounded load time;
- an append-only transaction/event journal records durable changes after the snapshot;
- a checkpoint identifies the last fully incorporated journal sequence;
- replay accepts only valid committed transactions;
- duplicate transaction IDs are ignored after the first committed application;
- journal compaction occurs only after a new snapshot is validated and safely committed.

This is a logical design, not a requirement that both editions expose a literal filesystem write-ahead log. If a platform cannot provide the required primitive, its adapter must implement and prove an equivalent recoverable protocol or report the capability as unsupported.

### 5.3 Multi-record examples

**Backpack transfer:** remove from source and add to destination under one transaction. If destination capacity validation fails, neither side changes. If a crash interrupts application, recovery resolves the transaction exactly once.

**Loot claim:** mark the loot source depleted and grant its contents in the same logical transaction. The reward must not be granted twice if the player exits or the world closes between interaction and persistence.

**Crafting:** consume ingredients and create output as one transaction. A failed output insertion must not destroy ingredients.

**POI discovery:** commit the discovery state and any one-time discovery reward together. Re-entry and reload cannot repeat the reward.

**Weapon shot:** accepted shot, ammo decrement, durability mutation and normalized combat event share a single transaction identity. A rejected or duplicate request has no second mutation.

## 6. Checkpoints and bounded recovery

A checkpoint records:
- world and map IDs;
- checkpoint ID and sequence;
- record-set revision;
- last included committed transaction sequence;
- snapshot integrity metadata;
- target edition/runtime metadata;
- migration lineage;
- creation logical time.

A checkpoint is valid only after all required records and its commit marker are readable and pass integrity checks. The loader must not select a newer incomplete checkpoint merely because its timestamp is later.

Recovery precedence:
1. newest fully committed and validated checkpoint;
2. replayable committed journal entries after that checkpoint;
3. previous known-good checkpoint if the newest candidate fails validation;
4. quarantined partial/corrupt records with explicit diagnostics.

No automatic destructive repair is allowed. When no safe checkpoint exists, the world is marked recovery-required and the user receives a clear explanation. A new empty world may only be created as a separate world ID after explicit user action; it must not overwrite the damaged save.

## 7. Migration policy

### 7.1 Version model

Maintain separate versions for:
- overall world-save container;
- individual record types;
- shared gameplay contract;
- map/content definition revision;
- migration engine.

A world container version does not imply every record has the same schema version.

### 7.2 Migration chain

Migrations are explicit directed transformations, for example `record/v1 -> record/v2`. A migration must declare:
- source and target schema versions;
- preconditions and accepted source range;
- deterministic transformation;
- fields preserved, derived, deprecated or intentionally removed;
- post-migration invariants;
- rollback/recovery strategy;
- migration implementation revision and test fixture references.

Do not jump over a required migration unless a separately tested direct migration is declared. Unknown newer schema versions are read-only/unsupported, not downgraded automatically.

### 7.3 Idempotence and interruption

Migration must be restart-safe:
- a migration step has a stable migration ID and source/target revision;
- its output is staged separately from the source;
- rerunning the same step cannot apply it twice;
- the new record set is validated before the migration commit marker is written;
- the previous known-good state remains recoverable until commit completion;
- a crash before commit resumes or discards the staged output without changing the source;
- a crash after commit recognizes the target version and does not rerun the transformation.

### 7.4 Rollback boundary

Rollback restores the last known-good save snapshot/record set; it does not attempt to reverse arbitrary gameplay history by guessing. If new gameplay changes have been committed after the migration snapshot, rollback must report which changes would be lost and require an explicit recovery choice. No silent rollback.

## 8. Corruption detection and isolation

Corruption categories:
- invalid serialization or malformed payload;
- missing required field;
- unsupported schema version;
- integrity mismatch;
- duplicate stable ID;
- dangling reference;
- impossible domain invariant (e.g. negative item count, duplicate unique item);
- incomplete transaction;
- incompatible content/map revision.

Recovery behavior:
1. Stop applying the affected record/transaction.
2. Preserve raw bytes or platform-equivalent recoverable representation where possible.
3. Record record ID, type, version, failure category and source location without exposing private player content in general logs.
4. Quarantine the smallest safe unit: record first; transaction if its atomic mutation set is inconsistent; larger save segment only if integrity boundaries require it.
5. Continue loading independent valid records only when referential and gameplay invariants remain safe.
6. Mark dependent features unavailable if their required state is quarantined.
7. Present a recovery report and preserve the original save.
8. Never fabricate inventory, ownership, NPC identity or POI state to make the world appear healthy.

A quarantined item record must not be converted into a free item or silently deleted. A quarantined POI/loot transaction must not regenerate rewards automatically.

## 9. Platform adapter requirements

### 9.1 Java 26.3 + Fabric

The Java adapter must identify the supported world-save attachment/storage mechanism only after a minimal isolated prototype. It must prove:
- lifecycle hooks and save ordering;
- crash/interruption behavior;
- serialization bounds and practical record sizing;
- compatibility with world backup/restore;
- safe handling of dimension/world unload and shutdown;
- no blocking main-thread work beyond an approved measured budget;
- migration and quarantine persistence.

Do not assume a particular Fabric API or Minecraft attachment mechanism is available until verified against the pinned toolchain.

### 9.2 Bedrock 26.60 + stable Script API 2.11.0

The Bedrock adapter must use stable APIs only; experimental APIs remain disabled. It must empirically prove:
- supported dynamic-property types and persistence behavior;
- key naming/namespace rules;
- practical value-size and aggregate storage limits;
- behavior during world close/reopen, disconnect and script reload;
- write ordering and recoverability under interruption;
- migration of existing keys and cleanup of obsolete keys;
- whether a journal/snapshot strategy can fit within proven constraints.

No numeric quota or per-property size limit is asserted here. Official documentation and an isolated in-world test must establish exact limits for the pinned runtime. If the stable API cannot support the required atomicity or storage scale, the feature must be redesigned or marked blocked; it must not fall back silently to experimental APIs.

### 9.3 Shared adapter contract

Both adapters expose equivalent logical operations:
- load world metadata and records;
- validate record envelope and references;
- begin/commit/recover transaction;
- create/validate checkpoint;
- enumerate supported migration path;
- stage/commit migration;
- quarantine record/transaction;
- export recovery diagnostics;
- report capability and storage constraints.

The shared layer defines semantics; each adapter proves its own durability guarantees.

## 10. Save lifecycle and failure matrix

| Failure point | Required recovery |
|---|---|
| Before transaction preparation | No mutation; request may be retried |
| After prepare, before mutation | Detect uncommitted transaction; safely abort or resume |
| During multi-record mutation | Recover all-or-nothing logical outcome; no partial item delta |
| After mutation, before commit marker | Resolve using transaction journal; never guess |
| After commit, before event publication | Publish committed event idempotently after reload |
| During snapshot write | Keep previous valid checkpoint |
| During journal compaction | Keep old journal until new checkpoint is validated |
| During migration staging | Keep source authoritative; resume or discard staging |
| After migration commit | Load target schema; do not repeat migration |
| Corrupt isolated record | Quarantine record; preserve independent valid records |
| No valid checkpoint | Recovery-required; preserve original; no automatic world reset |

## 11. Privacy, security and operational boundaries

- Save data is untrusted input: validate all lengths, IDs, enum values, numeric ranges and references before use.
- Never execute serialized content as code or interpret arbitrary text as commands.
- Diagnostic logs should minimize personal/player data and should not dump full inventories or private narrative content by default.
- A checksum detects accidental corruption; it is not authentication. Any tamper-resistance requirement needs a separate threat model and cryptographic design.
- Backups and exported recovery bundles must be clearly labeled with world ID, schema version and timestamp/revision.
- Recovery must not overwrite the original source; export/copy operations should be explicit and auditable.

## 12. Test and evidence mapping

The existing 62-case prototype plan remains unchanged in count and status. Persistence-specific assertions refine existing P-03 and P-05 cases; they do not create extra executed cases.

Required evidence scenarios:
- P-05 save/reload of player identity, health and canonical state;
- P-05 POI discovery persists across close/reopen;
- P-05 migration from every declared supported source schema;
- P-05 interrupted migration before and after commit;
- P-05 malformed record quarantine with unrelated records preserved;
- P-05 invalid checksum/integrity metadata;
- P-05 duplicate transaction replay;
- P-05 incomplete multi-record transaction recovery;
- P-05 one-time loot remains depleted and reward is not duplicated;
- P-03 backpack transfer conservation and save/reopen;
- P-03 capacity rejection leaves source/destination unchanged;
- P-03 two independent backpacks remain isolated;
- P-03 nested backpack rejection survives reload;
- clean world backup/restore and recovery export.

Each execution must record target version, adapter revision, save fixture, source and target schema versions, failure injection point, initial/final normalized state, logs, artifact hash where applicable, and recovery report. Both editions run independently. Missing runtime, unavailable fault injection, incomplete logs or unknown storage constraints are blocked/not_run, never passed.

## 13. Open technical proof items

- Exact Java save attachment/storage API and lifecycle guarantees.
- Exact Bedrock stable dynamic-property constraints and tested practical storage limits.
- Atomicity implementation or proven equivalent for both editions.
- Canonical serialization and integrity algorithm (also related to DEC-019).
- Maximum record and snapshot sizes based on measured limits, not guessed values.
- Checkpoint cadence and journal compaction thresholds based on measured save-time/performance budgets (DEC-018).
- Backup retention and user-facing recovery UX.
- Whether any enabled first-slice feature needs durable NPC/entity state beyond P-03/P-05 fixtures.
- Test-runner ability to inject process termination and storage corruption on both platforms.

## 14. Decision and approval boundary

This proposal refines DEC-016 but does not close it. DEC-016 remains `design_resolution_required` until:
1. record classes, envelope and migration policy are reviewed;
2. exact size/limit policy is grounded in target measurements;
3. Java and Bedrock adapter capabilities are proven;
4. recovery and migration fault-injection tests pass on both targets;
5. the user explicitly approves the resulting persistence contract.

No manifest revision, first-slice feature tier, catalog status or implementation status is changed by this document.

## 15. No-claim boundary

No Java or TypeScript source, save adapter, migration runner, journal, snapshot writer, recovery UI or automated test has been implemented by this design update. No build, world import, save/reload, corruption recovery or parity test has been run. All target-specific persistence guarantees remain unproven.


## 16. Record catalog and fault-injection companion

The logical record families, consistency groups, first-playable candidate subset and 16 fault-injection boundaries are enumerated in `docs/ZOMBIE_INVASION_PERSISTENCE_RECORD_CATALOG_AND_FAULT_INJECTION_MATRIX_V1.md` and `schemas/zombie-invasion-persistence-record-catalog.v1.json`. This companion refines the persistence proposal without selecting physical storage layouts or changing any target proof status. All fault-injection evidence remains `not_run`.


## 17. Target adapter technical review

The current official-documentation review and isolated prototype sequence are recorded in `docs/ZOMBIE_INVASION_PERSISTENCE_JAVA_BEDROCK_ADAPTER_TECHNICAL_FEASIBILITY_REVIEW_V1.md` and `schemas/zombie-invasion-persistence-adapter-review.v1.json`.

Candidate direction: Java 26.3 uses Minecraft Saved Data (NBT + Codec + dirty tracking) as the initial world-level store; Fabric persistent Data Attachments are reserved for entity/block/level/chunk-owned state only where lifecycle proof supports them. Bedrock 26.60 uses stable `@minecraft/server` 2.11.0 World Dynamic Properties as a candidate world-level store, with bounded versioned records. A staged-generation/manifest-pointer protocol is only a test hypothesis because the API documentation does not promise atomic multi-property writes or crash-flush ordering.

The reviewed documentation establishes API availability and ordinary save/reload intent, not crash consistency, atomicity, numeric capacity or recovery. Java and Bedrock prototype gates remain `not_run`; no physical storage layout or numeric budget is approved. DEC-016 remains open.


## 14. World simulation integration boundary

The companion proposal `docs/ZOMBIE_INVASION_WORLD_SIMULATION_OFFLINE_REGION_PROGRESSION_DESIGN_V1.md` defines how the persistence contract is consumed by world-clock, region, horde, NPC, settlement and resource-cycle simulation. Its machine-readable record is `schemas/zombie-invasion-world-simulation.v1.json`.

Simulation intervals are durable logical transactions. Each interval must read a consistent revision, compute a proposed transition, validate domain invariants, commit through the persistence/event-ledger contract, and publish presentation events only after commit. Region cursors advance only after the corresponding interval is fully committed. Catch-up must be bounded and resumable; replaying an interval must not repeat movement, consumption, production, loot or rewards.

This integration does not resolve DEC-016. If target storage cannot prove required atomicity/recovery, affected offline simulation remains blocked. Offline wall-clock policy, interval size, calendar parameters and performance budgets remain open under DEC-024/DEC-018.

## 15. Configuration snapshot persistence integration

The world configuration registry `docs/ZOMBIE_INVASION_WORLD_SIMULATION_CONFIGURATION_AND_BALANCE_REGISTRY_V1.md` requires each committed simulation interval to retain the effective configuration revision and canonical digest used for its evaluation. This metadata is part of the interval's consistency boundary: the state transition and cursor cannot commit while losing the snapshot identity. Replaying an interval must use the same snapshot; a later balance revision applies only at an approved safe boundary. This requirement does not prove atomic storage on either target and does not close DEC-016 or DEC-028.
