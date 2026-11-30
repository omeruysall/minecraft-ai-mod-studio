# Zombie Invasion — Java/Bedrock Persistence Adapter Technical Feasibility Review v1

**Document ID:** ZI-PERSISTENCE-ADAPTER-REVIEW-001  
**Version:** 1.0  
**Review date:** 2026-11-30  
**Status:** OFFICIAL-DOCUMENTATION REVIEW + PROTOTYPE PLAN — NOT RUNTIME PROVEN  
**Targets:** Java 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Decision:** DEC-016 remains `design_resolution_required`  
**Parent design:** `docs/ZOMBIE_INVASION_PERSISTENCE_SAVE_MIGRATION_AND_RECOVERY_DESIGN_V1.md`  
**Record catalog:** `docs/ZOMBIE_INVASION_PERSISTENCE_RECORD_CATALOG_AND_FAULT_INJECTION_MATRIX_V1.md`  
**Machine-readable review:** `schemas/zombie-invasion-persistence-adapter-review.v1.json`

## 1. Executive conclusion

Official platform documentation provides viable candidate primitives for durable mod data on both targets, but it does not prove the transaction, crash-consistency, capacity or corruption-recovery guarantees required by Zombie Invasion.

**Java candidate direction**
- Use Minecraft's level/server-scoped Saved Data mechanism (NBT + Codec + dirty tracking) as the primary world-owned store for canonical global records, checkpoint metadata and transaction/recovery metadata.
- Use Fabric persistent Data Attachments only for data naturally owned by an Entity, Block Entity, Level or Chunk. Persistent attachments require a Codec. Do not duplicate canonical facts between attachments and the global store without a clear ownership rule.
- The documentation confirms data is saved to disk and reloaded between sessions, and that changes must mark SavedData dirty. It does not promise per-operation fsync, multi-file atomicity, WAL semantics or crash-proof ordering.

**Bedrock candidate direction**
- Use stable World Dynamic Properties in `@minecraft/server` 2.11.0 as the primary candidate for world-owned metadata and bounded serialized records.
- The stable API exposes get/set operations, enumeration of property IDs and total byte count. It supports boolean, number, string and Vector3 values; JSON serialization to a string is shown in official documentation.
- `World.setDynamicProperties` accepts multiple values, but the documentation does not define this as a durable atomic transaction, nor does it publish a safe per-value or aggregate capacity guarantee in the reviewed API reference.
- Use versioned, bounded records and a staged-generation/manifest-pointer protocol only as a prototype hypothesis. It must not be called crash-safe until ordering and reopen behavior are empirically proven.

**Cross-edition result:** both targets have a plausible durable storage primitive. Neither target has yet proven the required multi-record atomicity, interrupted-write recovery, measured capacity envelope or fault-injection coverage. Do not begin production persistence implementation on this evidence alone.

## 2. Java 26.3 + Fabric

### 2.1 Minecraft Saved Data — primary world-store candidate

The current Fabric 26.3 documentation describes Saved Data as Minecraft's built-in solution for data saved to disk and reloaded when the world is reopened. It is generally scoped to a level and serialized as NBT using Codecs.

Documented mechanics:
- implement the SavedData value type;
- define a Codec for serialization/deserialization;
- register a SavedDataType with a stable namespaced ID;
- obtain data from the server's DimensionDataStorage or a Level's data storage;
- call `setDirty()` when authoritative data changes so Minecraft knows it must be saved.

Recommended Zombie Invasion ownership:
- server/world header, schema and content revision;
- canonical map/region/POI index metadata;
- global loot/reward ledger and transaction journal metadata;
- checkpoint manifest and migration state;
- bounded world-level progression and scenario state.

Use logical record partitions inside the canonical data model, even if the initial physical store is one SavedData root. Split physical SavedData files only after measured size, load-time and save-order tests establish that cross-file recovery remains safe.

**Important limitation:** the documentation's normal save/reload example is not proof of atomic writes or immediate durability. Dirty tracking is a save request signal, not a transaction commit guarantee. Multi-file state can be saved independently. The adapter must not claim WAL or atomic multi-record behavior until fault-injection tests prove an equivalent protocol.

### 2.2 Fabric persistent Data Attachments — scoped candidate

The Fabric 26.3 documentation states that Data Attachments can be associated with Entities, Block Entities, Levels and Chunks. Persistent attachments serialize through a Codec; the API also exposes server-wide GlobalAttachments.

Potential use:
- player/entity-local durable state that naturally follows that entity;
- chunk-local region metadata only when chunk lifecycle and migration behavior are proven;
- block-entity-local workstation/structure metadata;
- avoid syncing large authoritative datasets to clients.

Constraints:
- attachment registration must execute during mod initialization; the docs warn that an uninitialized registration class can break persistence;
- `createPersistent` or a builder's `persistent(codec)` is required; ordinary `create()` is cleared on restart;
- `copyOnDeath` changes attachment lifecycle semantics and must only be used where the gameplay contract explicitly requires it;
- attachments are not a substitute for the central transaction journal;
- attachment data and SavedData must not both claim ownership of the same canonical fact.

### 2.3 Java recommended ownership layout

| Data | Candidate storage | Rationale | Proof needed |
|---|---|---|---|
| World header/checkpoint/migration | SavedData | World-scoped authoritative metadata | load/save lifecycle, old checkpoint preservation |
| POI discovery and loot ledger | SavedData initially | Global one-time state and reward deduplication | save/reload, duplicate replay, corruption |
| Region-level durable index | SavedData initially; chunk attachment only if proven | Stable region identity independent of loaded chunks | unload/reload and chunk migration |
| Player/entity-local injury metadata | Persistent Entity Attachment or player-owned SavedData partition | Entity-scoped ownership | player reconnect, death/respawn, UUID continuity |
| Block/workstation local state | Persistent Block Entity Attachment or native block entity data | Natural block-entity ownership | block break/place, chunk unload/reload |
| Chunk-local modifications | Persistent Chunk Attachment only if required | Chunk lifecycle alignment | chunk unload/reload, copy/upgrade behavior |
| Transaction/recovery journal | SavedData | Central replay/idempotency authority | interruption and atomicity proof |

This is a candidate layout, not an approved implementation split. First prototype the simplest central SavedData route and only introduce attachments where lifecycle ownership provides a measurable benefit.

## 3. Bedrock 26.60 + stable Script API 2.11.0

### 3.1 World Dynamic Properties — primary candidate

The reviewed stable `World` API exposes:
- `getDynamicProperty(identifier)`;
- `setDynamicProperty(identifier, value)`;
- `setDynamicProperties(record)`;
- `getDynamicPropertyIds()`;
- `getDynamicPropertyTotalByteCount()`.

The documented value types are boolean, number, string and Vector3. The official API example serializes a structured object using JSON.stringify and parses it after reading. The documentation warns that serialized JSON must not exceed limits, but the reviewed reference does not provide a numeric safe capacity that can be adopted without target measurement.

Recommended ownership:
- use world-scoped properties for canonical world metadata and records that must survive player/entity unload;
- reserve a stable namespace prefix for this pack;
- include record type, ID, schema version, revision and integrity metadata in each serialized envelope;
- enumerate existing property IDs at load for diagnostics and controlled migrations;
- sample total byte count as telemetry, not as a substitute for a hard capacity guarantee.

### 3.2 Proposed storage layout for prototype

Prototype a logical layout such as:
- one small world header property;
- one active-generation/manifest pointer;
- bounded record/chunk properties with immutable generation and sequence identifiers;
- a migration/quarantine index;
- a small transaction journal segment.

A candidate write protocol:
1. Read and validate the currently committed generation.
2. Construct the complete next generation or transaction segment in memory.
3. Validate canonical IDs, schema, byte budget and domain invariants.
4. Write staged record properties under a new generation prefix.
5. Read staged values back and validate their serialized content.
6. Update the manifest/commit pointer last.
7. On load, read only the generation referenced by a valid committed manifest; ignore uncommitted staging data.
8. Retain the previous committed generation until the new generation has been reopened and validated in a separate test cycle.

**Critical caveat:** this protocol depends on write persistence ordering and the durability of the final pointer update. The stable API documentation does not promise atomic multi-property writes or crash-ordering semantics. A single `setDynamicProperties` call must not be treated as a database transaction. The pointer protocol is a test hypothesis only. If interruption/reopen tests cannot prove it, reduce the transaction boundary, use a different supported architecture, or mark the feature blocked.

### 3.3 Bedrock storage constraints

Do not assume:
- unlimited string length;
- unlimited property count;
- a fixed aggregate world storage quota;
- atomicity across `setDynamicProperties`;
- synchronous disk flush when a setter returns;
- ordering between independent property writes;
- durability at player leave or script shutdown;
- that entity-scoped properties remain available when entities unload or are removed.

The adapter must measure:
- maximum successful string payload for the pinned 26.60 runtime;
- maximum safe aggregate bytes under realistic world content;
- property identifier constraints and collision behavior;
- behavior at/near the API's out-of-bounds errors;
- write/read latency and property enumeration cost;
- close/reopen and abrupt termination behavior;
- script reload, player disconnect/reconnect and entity unload behavior;
- whether chunked records plus a manifest can be safely recovered.

The API's total byte count is useful for measuring current usage; it does not itself define the maximum safe budget.

### 3.4 Bedrock prohibited shortcuts

- No experimental `minecraft:entity_storage`.
- No beta/preview Script API dependency.
- No external file-system assumptions.
- No use of scoreboard text as the canonical general-purpose database.
- No large monolithic JSON blob without size accounting and recovery design.
- No silent fallback to volatile in-memory state when property writes fail.
- No claiming transaction durability based only on setter calls succeeding.

## 4. Shared contract mapping

The common persistence contract remains independent of physical storage:
- canonical IDs and record envelopes;
- state classification;
- transaction identity and idempotency;
- snapshot/checkpoint and migration manifests;
- explicit supported schema migration graph;
- smallest-safe-unit quarantine;
- normalized recovery report;
- fail-closed handling of unknown versions and missing references.

The Java SavedData and Bedrock Dynamic Property adapters must expose equivalent logical results. They are not required to share storage layout or implementation code.

## 5. Prototype sequence — isolated proof, not production implementation

### JP-01 — Java SavedData baseline
- create a disposable 26.3 Fabric test world and minimal isolated mod;
- persist one namespaced world record with a Codec;
- mark dirty after a mutation;
- close and reopen the world;
- compare exact record ID, schema version, revision and payload;
- record target/toolchain versions and artifact hash.

### JP-02 — Java corruption and migration
- use copied test worlds only;
- test supported v1-to-v2 migration;
- interrupt staged migration before/after commit where reproducible;
- corrupt one test record and observe load failure boundaries;
- verify original fixture remains preserved;
- do not experiment on the only copy of a user world.

### JP-03 — Java scoped attachment
- test persistent Entity, Block Entity, Level and Chunk attachments only if the first-slice ownership map requires them;
- test restart, chunk unload/reload, player death/respawn and entity removal separately;
- verify that attachment state does not become a duplicate source of truth.

### BP-01 — Bedrock World Dynamic Property baseline
- create a disposable 26.60 world with stable Script API 2.11.0 only;
- write/read scalar and bounded JSON-string records;
- enumerate property IDs and record total byte count;
- close and reopen the world normally;
- compare exact record envelope and payload.

### BP-02 — Bedrock measured bounds
- test payload sizes with a documented incremental test schedule;
- test aggregate growth and near-boundary writes;
- capture thrown error class/message, property count and total byte count;
- identify safe operational headroom from repeated tests, not a guessed fraction;
- do not present one device's measurement as a universal platform quota.

### BP-03 — Bedrock interrupted commit and recovery
- write staged generation and manifest pointer using the candidate protocol;
- interrupt at each available reproducible boundary;
- reopen and classify old generation, new generation, staging leftovers and pointer state;
- verify no missing or duplicated item/loot/POI mutation;
- if hard interruption or flush ordering cannot be tested, mark those guarantees blocked.

### X-01 — Semantic parity
- execute the same canonical fixture against each adapter;
- compare normalized state, not native property/NBT representation;
- require explicit evidence from both target runtimes;
- no parity status is awarded from documentation-only review.

## 6. Acceptance gates and status

| Gate | Evidence required | Current status |
|---|---|---|
| Java durable baseline | 26.3 world close/reopen exact-state test | not_run |
| Java SavedData migration | staged migration + interruption + source preservation | not_run |
| Java attachment lifecycle | scoped attachment tests for any selected attachment use | not_run |
| Java transaction recovery | multi-record crash injection, no duplicate/lost mutation | not_run |
| Bedrock durable baseline | 26.60 close/reopen exact-state test | not_run |
| Bedrock capacity envelope | measured per-value and aggregate boundaries | not_run |
| Bedrock interrupted commit | staged generation/pointer crash and reopen evidence | not_run |
| Bedrock transaction recovery | no duplicate/lost mutation across failure points | not_run |
| Cross-edition parity | both target evidence sets pass same fixtures | not_run |

A documentation-supported API is only a candidate primitive. The relevant acceptance gate remains not_run until exact runtime evidence is attached.

## 7. Updated architecture recommendation

**Recommended candidate, pending proof:**
- Java: SavedData as the primary world-level canonical store; persistent Data Attachments only for narrowly scoped entity/block/chunk state where required.
- Bedrock: World Dynamic Properties as the primary world-level canonical store, using bounded versioned records and a staged-generation/manifest protocol only if crash ordering is proven.
- Shared engine: one canonical record/transaction/migration/recovery contract, with separate physical adapters.
- If either platform cannot meet the same critical durability invariant with stable supported APIs, do not lower the invariant on that platform. Mark the affected feature blocked or redesign the gameplay/storage boundary.

## 8. Decision boundary and unresolved risks

DEC-016 remains open. The following are not established:
- Java SavedData crash consistency, multi-file ordering and recovery atomicity;
- Fabric attachment lifecycle for every selected entity/chunk case;
- Bedrock per-value and aggregate dynamic-property capacity;
- Bedrock write ordering and crash durability;
- hard process-kill fault injection availability on target devices;
- exact record/chunk sizing and checkpoint cadence;
- parity under corruption, migration and interrupted transactions.

No numeric capacity, maximum record size, save interval or performance budget is approved by this review.

## 9. Sources reviewed

- Fabric 26.3 Saved Data: https://docs.fabricmc.net/develop/serialization/saved-data
- Fabric 26.3 Data Attachments: https://docs.fabricmc.net/develop/serialization/data-attachments
- Microsoft Learn stable World API: https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/world?view=minecraft-bedrock-stable
- Microsoft Learn stable `@minecraft/server` module: https://learn.microsoft.com/minecraft/creator/scriptapi/minecraft/server/minecraft-server?view=minecraft-bedrock-stable

The API documentation establishes available interfaces and ordinary intended usage. It does not substitute for runtime fault-injection evidence.

## 10. No-claim boundary

This document records a candidate technical architecture and an isolated proof plan. It does not implement a storage adapter, journal, checkpoint, migration engine, corruption recovery or tests. No 26.3 Fabric world or 26.60 Bedrock world was created or tested in this review. All eight gates above remain `not_run`; DEC-016 remains open.


## 11. Detailed execution protocol

The nine prototype gates are now expanded into exact setup, procedure, pass/fail/blocked criteria and evidence-bundle requirements in `docs/ZOMBIE_INVASION_PERSISTENCE_ADAPTER_PROTOTYPE_EXECUTION_PROTOCOL_V1.md` and `schemas/zombie-invasion-persistence-prototype-protocol.v1.json`. All nine gates remain `not_run`; this is a protocol definition, not an execution report.
