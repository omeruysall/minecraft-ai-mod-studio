# Zombie Invasion — Persistence Record Catalog and Fault-Injection Matrix v1

**Document ID:** ZI-PERSISTENCE-CATALOG-001  
**Version:** 1.0  
**Date:** 2026-11-29  
**Status:** DESIGN — PROPOSED, NOT APPROVED, NOT IMPLEMENTED  
**Parent design:** `docs/ZOMBIE_INVASION_PERSISTENCE_SAVE_MIGRATION_AND_RECOVERY_DESIGN_V1.md`  
**Machine-readable catalog:** `schemas/zombie-invasion-persistence-record-catalog.v1.json`

## 1. Purpose

Turn the persistence architecture into an auditable record inventory and failure-injection plan. This catalog defines what is stored, which record owns each fact, how records relate, and which logical operations must commit together.

It does not select a native Java or Bedrock storage API and does not set numeric size limits. All record size, count, write-frequency and aggregate storage budgets remain measurement-driven technical proof items.

## 2. Record partitioning principles

- Partition by durable domain and bounded ownership, not by one monolithic world blob.
- A record has one authoritative owner. Derived copies are caches and may be discarded/rebuilt.
- Stable IDs identify records; list order, runtime entity handles and coordinates are not primary keys.
- High-churn records (e.g. scenario clock or simulation counters) must not force unrelated static map data to be rewritten.
- Related changes use a transaction group even when their records are stored separately.
- Region partitioning is logical. It must not imply that every region is loaded or simulated continuously.
- A platform adapter may pack several logical records into one native property/container only if it preserves independent validation, bounded recovery and transaction semantics.
- No record is split across platform storage boundaries without an explicit reconstruction contract.

## 3. Canonical record catalog

| Record family | Stable key | Authoritative contents | Consistency group | Recovery scope |
|---|---|---|---|---|
| World header | `world_id` | Save identity, contract/schema versions, map ID, content revision, checkpoint pointer | World metadata | World metadata |
| Map definition reference | `map_id` + revision | Authored map identity and immutable content revision reference | Map metadata | Map metadata |
| Region state | `region_id` | Durable region flags, generation lineage, player modifications index | Region mutation | One region or affected transaction |
| Player profile | `player_id` | Canonical identity, progression, durable survival/injury state | Player state | One player |
| Player inventory | `player_id` + inventory ID | Item stacks/instances, equipment, ammo and durability | Inventory transfer/craft/combat | Affected inventory transaction |
| Backpack container | `container_id` | Owner, storage profile, contained item references/quantities | Inventory transfer | Container and counterpart inventory |
| POI state | `poi_id` | Discovery, interaction flags, durable local state | POI discovery/interaction | One POI transaction |
| Loot source | `loot_source_id` | Loot table revision, deterministic seed lineage, depleted/claimed state | Loot claim | Loot source plus reward destination |
| NPC profile | `npc_id` | Identity, durable needs/profession/recruitment state, schedule revision | NPC state | One NPC |
| Faction state | `faction_id` | Membership, relations, durable faction progression | Faction mutation | Faction plus affected membership records |
| Structure | `structure_id` | Owner, canonical blueprint/revision, placement and damage state | Structure placement/damage | Structure and region index |
| Claim | `claim_id` | Claim owner, boundaries, access policy | Claim mutation | Claim and ownership indexes |
| Utility network | `network_id` | Connected nodes, topology revision, durable resource buffers | Infrastructure topology/resource transfer | Affected network transaction |
| Vehicle | `vehicle_id` | Ownership, durable condition, installed parts, cargo reference | Vehicle/cargo mutation | Vehicle plus cargo records |
| Scenario clock | `world_id` + clock ID | Canonical mod-time progression and pause/time-skip policy state | Scenario time checkpoint | Clock record |
| Encounter director | `world_id` + region ID | Durable encounter pressure/seed lineage only where approved | Encounter checkpoint | Region encounter state |
| Progression/campaign | `campaign_id` | Milestones, unlocks, quest flags and branch decisions | Campaign mutation | Campaign transaction |
| Transaction journal | `transaction_id` | Prepared/committed transaction metadata and mutation references | Transaction lifecycle | One transaction |
| Checkpoint manifest | `checkpoint_id` | Included record revisions, journal high-water mark and integrity metadata | Checkpoint commit | Checkpoint candidate |
| Migration manifest | `migration_id` | Source/target versions, staged output references, commit status | Migration lifecycle | Migration staging set |
| Quarantine record | `quarantine_id` | Corrupt source reference, diagnostic class, safe recovery disposition | Recovery operation | Smallest safe corrupt unit |

The catalog is a logical inventory, not a commitment to enable every family in the first playable. Records for seasons, factions depth, vehicles, utility networks, campaign and advanced simulation remain conditional on approved feature scope.

## 4. Ownership and derived data

A fact must have exactly one source of truth. Examples:
- Item quantity belongs to the authoritative inventory/container record, not the HUD or loot UI.
- POI discovery belongs to POI/world progression state, not map marker visibility.
- Loot depletion belongs to the loot-source state, not the chest's current visual appearance alone.
- Structure ownership belongs to the structure/claim records, not block placement inferred from coordinates.
- Utility connectivity is derived from durable topology; transient path/flow caches are rebuildable.
- Encounter pressure may be persisted only if the approved scenario requires it to survive restart; transient target selection and pathfinding caches are not durable facts.

If the same fact is duplicated for performance, the duplicate carries a source revision and can be invalidated. Conflicting copies must not be merged by “latest timestamp wins” unless a deterministic conflict rule is explicitly specified.

## 5. Required consistency groups

| Operation | Records that commit together | Invariant |
|---|---|---|
| Backpack transfer | Source inventory, backpack container, destination inventory | Total canonical item quantity conserved |
| Crafting | Player inventory, output inventory/container, crafting station state if consumable | Ingredients consumed once; output created once |
| Loot claim | Loot source, player/container destination, one-time reward ledger | Source depleted and reward granted exactly once |
| POI discovery | POI state, player discovery/reward state | Discovery and reward cannot diverge |
| Weapon shot | Weapon/inventory durability and ammo, target health/entity state, normalized event identity | One accepted shot causes one canonical mutation |
| Reload | Magazine/equipment state, reserve inventory, reload transaction | Ammo transfer is conserved and cannot duplicate |
| Structure placement | Structure record, region mutation index, inventory cost | Cost and structure placement commit together |
| Claim change | Claim record, ownership/access indexes | No orphaned or contradictory ownership |
| Vehicle cargo transfer | Vehicle cargo, player inventory/container | Cargo transfer is conserved |
| Utility resource transfer | Source buffer, destination buffer, transfer event/sequence | Resource cannot be created by interrupted transfer |
| NPC recruitment | NPC profile, player/settlement membership, faction membership where enabled | One NPC cannot be recruited into conflicting owners/factions |
| Migration | Staged record set, migration manifest, world header version | Header advances only after complete validated migration |

Any new gameplay action that mutates more than one authoritative record must declare its consistency group before implementation.

## 6. Fault-injection matrix

The following matrix refines existing P-03/P-05 tests. It does not add case IDs or change the 62-case suite count.

| Injection point | Fixture/action | Expected durable result | Failure classification |
|---|---|---|---|
| Before transaction prepare | Submit valid transfer, stop before prepare | No state mutation | Passed only if state unchanged |
| After prepare | Stop before applying mutations | Transaction safely aborted or resumed once | Recovery assertion |
| Between source debit and destination credit | Interrupt transfer | No item loss/duplication; recover to one complete outcome | Critical invariant |
| After mutations, before commit | Interrupt crafting/loot | Journal resolves to committed or aborted state, never partial | Critical invariant |
| After commit, before event publication | Interrupt POI discovery | Event may publish on recovery once; reward not duplicated | Idempotency |
| During snapshot serialization | Interrupt checkpoint | Previous checkpoint remains valid | Recovery |
| During snapshot commit marker | Corrupt/incomplete newest candidate | Previous valid checkpoint selected | Recovery |
| During journal compaction | Interrupt compaction | Old journal or new verified snapshot remains sufficient | Recovery |
| During migration staging | Interrupt before migration commit | Source schema remains authoritative | Migration |
| After migration commit | Restart before cleanup | Target schema loads; migration not repeated | Migration idempotency |
| Corrupt one player field | Malform one isolated record | Record quarantined; unrelated player/world records preserved | Corruption isolation |
| Corrupt transaction metadata | Break one transaction's integrity | Entire affected transaction quarantined; no partial mutation accepted | Atomicity |
| Duplicate transaction replay | Replay committed ID | No second mutation | Idempotency |
| Remove referenced record | Delete a referenced test fixture record | Diagnostic; no silent rebinding/default fabrication | Referential integrity |
| Unknown future schema | Load a record with a higher unsupported version | Safe read-only/blocked result; no downgrade | Version safety |
| Exhaust measured storage boundary | Exceed proven test fixture boundary | Explicit bounded failure; no partial overwrite | Capacity safety |

A test must specify the exact injection boundary and whether the platform can reliably reproduce it. If a platform cannot inject a particular failure, mark that assertion blocked and provide an alternative test method; do not infer success from a normal shutdown test.

## 7. Target-specific measurement sheet

For every platform/runtime profile, record measured values rather than guessed limits:

- maximum accepted value size for each relevant storage primitive;
- practical aggregate storage limit and behavior at the boundary;
- key count/name constraints and collision behavior;
- write latency distribution and save ordering;
- maximum safe journal/snapshot batch size;
- behavior under world close, process interruption, disconnect and script reload;
- memory/tick cost of serialization, validation, replay and migration;
- maximum supported record count tested;
- exact toolchain/runtime, fixture revision, device profile and logs.

The measurement report must distinguish documented platform limits from empirically measured practical limits. A measured limit is valid only for the exact target/runtime and test conditions recorded.

## 8. First-playable record subset

Subject to approved first-slice scope, the minimum persistence subset to prove is:
1. world header and map identity;
2. player profile and survival state;
3. player inventory and one backpack representation;
4. Market/Hospital/Police Station POI state;
5. loot-source depletion and reward transaction;
6. transaction journal/checkpoint metadata;
7. migration and quarantine metadata.

NPC/faction/structure/claim/utility/vehicle/campaign families are designed for expansion but must not be silently treated as first-slice deliverables without the relevant scope approval.

## 9. Evidence record requirements

Each fault-injection attempt captures:
- test case ID and sub-assertion ID;
- target edition and exact game/API/loader versions;
- platform adapter revision;
- world/save fixture ID and seed;
- record family and stable IDs (redacted where needed);
- injection point and termination method;
- pre-state and recovered post-state;
- transaction/checkpoint/migration status;
- quarantined record references and recovery report;
- logs, artifact hashes and evidence-integrity result;
- status: `passed`, `failed`, `blocked`, `skipped` or `not_run`.

No evidence may be marked passed if the recovered state is incomplete, the target version is unknown, or the original save cannot be shown to remain preserved.

## 10. Open decisions

- Which record families are required by the approved first-slice manifest.
- Exact Java and Bedrock physical storage layouts.
- Measured size/count/write-frequency limits and checkpoint cadence.
- Conflict policy for future multiplayer concurrent writers (out of first-slice single-player scope).
- Backup retention and recovery UX.
- Whether durable NPC/vehicle/utility state requires a separate region snapshot strategy.

## 11. Status and no-claim boundary

This catalog and matrix are proposed design artifacts. They do not implement record serializers, storage adapters, transaction journals, snapshots, fault injection or recovery UI. No target limits have been measured, no save was corrupted or restored, and no P-03/P-05 case has run. DEC-016 remains open.
