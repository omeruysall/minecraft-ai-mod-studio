# Zombie Invasion — External Dependency Closure Review v1

**Status:** Proposal; not approved  
**Date:** 2026-11-29  
**Machine-readable edge register:** `schemas/zombie-invasion-external-dependency-closure.v1.json`  
**Source:** `schemas/zombie-invasion-first-slice-scope-map.v1.json`

## 1. Audit result

The 84-feature candidate set (proposed Tier A 72 / Tier B 12) has 25 incoming dependency edges from 13 prerequisite feature IDs outside that candidate set. This review gives every edge a proposed disposition and a bounded acceptance condition.

| Proposed disposition | Count |
|---|---:|
| Studio pipeline requirement (not a generated mod feature) | 4 |
| Bounded sub-capability | 12 |
| Split/bounded sub-capability | 3 |
| Non-applicable or conditional for first slice | 6 |
| Approved dispositions | 0 |

These are recommendations only. They do not promote or approve any feature ID, alter the manifest or authorize implementation.

## 2. Edge-by-edge proposed disposition

| Edge | Prerequisite → dependent feature | Proposed disposition |
|---|---|---|
| DEP-BASE-003-011 | BASE-003 → BASE-011 | `bounded_sub_capability` |
| DEP-BASE-005-012 | BASE-005 → BASE-012 | `bounded_sub_capability` |
| DEP-BASE-005-TO-QA-003 | BASE-005 → QA-003 | `studio_pipeline_requirement` |
| DEP-BASE-006-TO-QA-003 | BASE-006 → QA-003 | `studio_pipeline_requirement` |
| DEP-BASE-006-TO-QA-004 | BASE-006 → QA-004 | `studio_pipeline_requirement` |
| DEP-BASE-010-TO-QA-005 | BASE-010 → QA-005 | `studio_pipeline_requirement` |
| DEP-BASE-005-TO-SHIP-006 | BASE-005 → SHIP-006 | `bounded_sub_capability` |
| DEP-ITEM-002-TO-CRAFT-001 | ITEM-002 → CRAFT-001 | `bounded_sub_capability` |
| DEP-ITEM-013-TO-CRAFT-004 | ITEM-013 → CRAFT-004 | `split_bounded_sub_capability` |
| DEP-ITEM-002-TO-CRAFT-010 | ITEM-002 → CRAFT-010 | `bounded_sub_capability` |
| DEP-BASE-003-TO-ENT-007 | BASE-003 → ENT-007 | `bounded_sub_capability` |
| DEP-PLY-008-TO-COM-012 | PLY-008 → COM-012 | `non_applicable_unless_skill_scaling_selected` |
| DEP-WORLD-001-TO-WORLD-010 | WORLD-001 → WORLD-010 | `split_bounded_sub_capability` |
| DEP-WORLD-001-TO-WORLD-012 | WORLD-001 → WORLD-012 | `bounded_sub_capability` |
| DEP-WORLD-001-TO-WORLD-013 | WORLD-001 → WORLD-013 | `bounded_sub_capability` |
| DEP-WORLD-001-TO-STRUCT-001 | WORLD-001 → STRUCT-001 | `bounded_sub_capability` |
| DEP-ITEM-011-TO-STRUCT-001 | ITEM-011 → STRUCT-001 | `non_applicable_unless_required` |
| DEP-ITEM-011-TO-STRUCT-003 | ITEM-011 → STRUCT-003 | `non_applicable_unless_required` |
| DEP-STRUCT-002-TO-STRUCT-010 | STRUCT-002 → STRUCT-010 | `bounded_sub_capability` |
| DEP-ITEM-013-TO-UI-003 | ITEM-013 → UI-003 | `split_bounded_sub_capability` |
| DEP-BASE-010-TO-UI-003 | BASE-010 → UI-003 | `bounded_sub_capability` |
| DEP-VEH-006-TO-UI-004 | VEH-006 → UI-004 | `non_applicable_for_first_slice` |
| DEP-ENT-014-TO-UI-008 | ENT-014 → UI-008 | `non_applicable_for_first_slice` |
| DEP-ITEM-011-TO-ASSET-002 | ITEM-011 → ASSET-002 | `bounded_sub_capability` |
| DEP-VEH-001-TO-ASSET-008 | VEH-001 → ASSET-008 | `non_applicable_for_first_slice` |

### DEP-BASE-003-011 — BASE-003 → BASE-011

**Prerequisite:** Runtime platform: client, dedicated server, integrated server, Realm, or hosted server

**Dependent:** Environment detection and unsupported-platform warnings

**Proposed bounded scope:** Runtime compatibility limited to selected Java integrated/single-player runtime and Bedrock local world; no dedicated server, Realm or hosted-server claim.

**Closure acceptance:** The first-slice build/import and single-player runtime pass on both targets; no unselected hosting profile is packaged.

### DEP-BASE-005-012 — BASE-005 → BASE-012

**Prerequisite:** Required and optional dependencies

**Dependent:** Licensing, attribution, third-party asset register

**Proposed bounded scope:** Resolve and pin only required dependencies for the two selected target profiles; optional integrations remain absent unless approved.

**Closure acceptance:** Clean dependency resolution with exact versions and no undeclared/transitive dependency drift.

### DEP-BASE-005-TO-QA-003 — BASE-005 → QA-003

**Prerequisite:** Required and optional dependencies

**Dependent:** Dependency graph and cycle detection

**Proposed bounded scope:** Keep dependency graph and cycle detection as Minecraft AI Mod Studio generation-pipeline validation, not a player-facing mod feature.

**Closure acceptance:** Studio rejects missing dependencies and cycles in the approved project manifest before generation.

### DEP-BASE-006-TO-QA-003 — BASE-006 → QA-003

**Prerequisite:** Dependency version resolution and conflict detection

**Dependent:** Dependency graph and cycle detection

**Proposed bounded scope:** Keep dependency version resolution and cycle checks in the Studio project analyzer; do not include a generic runtime dependency manager in the mod.

**Closure acceptance:** Conflicting or cyclic dependency graph is rejected deterministically.

### DEP-BASE-006-TO-QA-004 — BASE-006 → QA-004

**Prerequisite:** Dependency version resolution and conflict detection

**Dependent:** Version and loader compatibility checks

**Proposed bounded scope:** Limit compatibility validation to the two exact approved targets and pinned APIs; no broad loader matrix in this mod slice.

**Closure acceptance:** The selected Java and Bedrock target profiles are checked and incompatible versions fail closed.

### DEP-BASE-010-TO-QA-005 — BASE-010 → QA-005

**Prerequisite:** Client/server feature split and distribution

**Dependent:** Static analysis and code quality

**Proposed bounded scope:** Keep static analysis and code-quality checks in the Studio generation/build pipeline, not as an in-game mod subsystem.

**Closure acceptance:** Both generated target artifacts pass configured static checks before packaging.

### DEP-BASE-005-TO-SHIP-006 — BASE-005 → SHIP-006

**Prerequisite:** Required and optional dependencies

**Dependent:** Dependency and installation instructions

**Proposed bounded scope:** Provide install and dependency instructions only for Java 26.3 + Fabric and Bedrock 26.60 stable packs.

**Closure acceptance:** A clean user can install the correct target package from exact instructions.

### DEP-ITEM-002-TO-CRAFT-001 — ITEM-002 → CRAFT-001

**Prerequisite:** Raw materials, ores, drops, processed materials

**Dependent:** Crafting recipes and recipe categories

**Proposed bounded scope:** Include only raw/processed materials actually consumed by the approved first-slice recipes; do not pull in full ore/refining progression.

**Closure acceptance:** Every first-slice recipe ingredient has a source or deterministic loot acquisition path.

### DEP-ITEM-013-TO-CRAFT-004 — ITEM-013 → CRAFT-004

**Prerequisite:** Functional blocks with inventories or interfaces

**Dependent:** Custom workstations and interfaces

**Proposed bounded scope:** Tier A uses vanilla Crafting Table plus only the minimum functional block interaction required by the slice. Specialist custom workstations remain Tier B/deferred unless explicitly promoted.

**Closure acceptance:** No custom workstation is assumed by Tier A recipes; any included functional block passes both-target interaction and persistence tests.

### DEP-ITEM-002-TO-CRAFT-010 — ITEM-002 → CRAFT-010

**Prerequisite:** Raw materials, ores, drops, processed materials

**Dependent:** Loot tables, drops, rewards, weighted outcomes

**Proposed bounded scope:** Loot tables may award only catalogued first-slice materials/items; exclude the complete long-term material economy.

**Closure acceptance:** Fixed seed and version yield deterministic expected item distributions; no unsupported item IDs.

### DEP-BASE-003-TO-ENT-007 — BASE-003 → ENT-007

**Prerequisite:** Runtime platform: client, dedicated server, integrated server, Realm, or hosted server

**Dependent:** Navigation, pathfinding, obstacle handling

**Proposed bounded scope:** Navigation is validated only in the selected local single-player world and authored town fixture.

**Closure acceptance:** Walker/Runner/Brute navigation passes defined town lanes on both targets; no dedicated-server pathfinding claim.

### DEP-PLY-008-TO-COM-012 — PLY-008 → COM-012

**Prerequisite:** Skills, levels, experience, skill trees

**Dependent:** Balance configuration and difficulty scaling

**Proposed bounded scope:** Do not include skill-based combat/difficulty scaling in Tier A unless player skill progression is explicitly promoted; use a fixed approved baseline difficulty.

**Closure acceptance:** Combat outputs are independent of an absent skill tree; no hidden skill dependency.

### DEP-WORLD-001-TO-WORLD-010 — WORLD-001 → WORLD-010

**Prerequisite:** World type and dimension plan

**Dependent:** Day/night cycle and time rules

**Proposed bounded scope:** The first-slice world uses one Overworld. If day/night is Tier B, its clock/time rules are separately bounded and must not require multi-dimension support.

**Closure acceptance:** P-08 town world loads in one dimension; day/night remains deferred until separately approved and tested.

### DEP-WORLD-001-TO-WORLD-012 — WORLD-001 → WORLD-012

**Prerequisite:** World type and dimension plan

**Dependent:** World border, safe zones, protected areas

**Proposed bounded scope:** World bounds, safehouse and protected POIs are defined only for the compact authored Overworld map; no dimension framework.

**Closure acceptance:** Spawn, protected zones and boundary behavior work within the declared map bounds.

### DEP-WORLD-001-TO-WORLD-013 — WORLD-001 → WORLD-013

**Prerequisite:** World type and dimension plan

**Dependent:** Prepared map integration and spawn placement

**Proposed bounded scope:** Prepared-map integration is limited to the authored abandoned town fixture and its stable POI IDs.

**Closure acceptance:** Both editions load the authored map/placement and preserve spawn and POI identity.

### DEP-WORLD-001-TO-STRUCT-001 — WORLD-001 → STRUCT-001

**Prerequisite:** World type and dimension plan

**Dependent:** Structure templates and placement rules

**Proposed bounded scope:** Structure placement is limited to authored templates for the Market, Hospital, Police Station and necessary safehouse; no general city-generation framework.

**Closure acceptance:** Required landmark templates place/load consistently and do not overwrite protected player data.

### DEP-ITEM-011-TO-STRUCT-001 — ITEM-011 → STRUCT-001

**Prerequisite:** Custom block families and block states

**Dependent:** Structure templates and placement rules

**Proposed bounded scope:** Use vanilla blocks for authored structure templates unless a specific first-slice interaction requires a custom block; custom block families are not a blanket prerequisite.

**Closure acceptance:** Every custom block used by a required structure is listed explicitly; otherwise this edge is removed from the approved graph.

### DEP-ITEM-011-TO-STRUCT-003 — ITEM-011 → STRUCT-003

**Prerequisite:** Custom block families and block states

**Dependent:** Houses, shops, workshops, public buildings

**Proposed bounded scope:** Required shops and public buildings can use vanilla block geometry plus explicit interaction entities/logic; do not pull all custom block states into scope.

**Closure acceptance:** Each required building interaction has a bounded stable implementation; unused custom block families remain excluded.

### DEP-STRUCT-002-TO-STRUCT-010 — STRUCT-002 → STRUCT-010

**Prerequisite:** Villages, settlements, towns, cities

**Dependent:** POI discovery, map markers, exploration rewards

**Proposed bounded scope:** POI discovery is limited to three named locations inside one authored abandoned town; no settlement/city procedural generation.

**Closure acceptance:** Market, Hospital and Police Station IDs and discovery state persist; no generic settlement system required.

### DEP-ITEM-013-TO-UI-003 — ITEM-013 → UI-003

**Prerequisite:** Functional blocks with inventories or interfaces

**Dependent:** Inventory and container interfaces

**Proposed bounded scope:** Inventory UI scope is limited to player inventory, approved backpack storage and the required container interactions; specialist machine/vehicle interfaces excluded.

**Closure acceptance:** P-03 conservation and usability pass on both targets using stable Bedrock APIs.

### DEP-BASE-010-TO-UI-003 — BASE-010 → UI-003

**Prerequisite:** Client/server feature split and distribution

**Dependent:** Inventory and container interfaces

**Proposed bounded scope:** UI distribution is limited to target-native inventory/container surfaces with the same authoritative item semantics; visual parity is not required.

**Closure acceptance:** No client-only UI mutation; inventory actions remain authoritative and consistent.

### DEP-VEH-006-TO-UI-004 — VEH-006 → UI-004

**Prerequisite:** Seats, passengers, driver controls

**Dependent:** Crafting, machine, vehicle interfaces

**Proposed bounded scope:** Vehicle seat/passenger UI is excluded while vehicles are outside the proposed first playable scope.

**Closure acceptance:** No vehicle interface is included in Tier A; edge reopens only if a vehicle feature is promoted.

### DEP-ENT-014-TO-UI-008 — ENT-014 → UI-008

**Prerequisite:** NPC dialogue, schedules, relationships, reputation

**Dependent:** Tooltips, prompts, contextual help

**Proposed bounded scope:** NPC dialogue/contextual-help UI is excluded unless survivor NPC interaction is promoted into the first slice; static control help may be documented separately.

**Closure acceptance:** No NPC dialogue subsystem is required to satisfy Tier A help text.

### DEP-ITEM-011-TO-ASSET-002 — ITEM-011 → ASSET-002

**Prerequisite:** Custom block families and block states

**Dependent:** Item and block textures/models

**Proposed bounded scope:** Create textures/models only for custom blocks that survive the approved first-slice feature list; use vanilla assets elsewhere.

**Closure acceptance:** Every included custom block has a target-specific resource asset and clean-pack validation.

### DEP-VEH-001-TO-ASSET-008 — VEH-001 → ASSET-008

**Prerequisite:** Vehicle base framework and ownership

**Dependent:** Item, block, entity, weapon, vehicle sounds

**Proposed bounded scope:** Vehicle sounds are excluded with vehicle base framework from the first playable slice; weapon/zombie/interaction sounds remain in their own scoped assets.

**Closure acceptance:** No vehicle audio asset or runtime hook is required by Tier A.


## 3. Important scope interpretations

### Runtime profile is not a hosting platform commitment

The first playable target is single-player. Runtime platform support should be bounded to Java integrated/local runtime and Bedrock local world. Dedicated server, Realm, hosted multiplayer and cross-platform network play remain outside this first slice unless separately approved.

### Studio QA is not an in-game feature

Dependency graph validation, version conflict checks and static analysis belong to Minecraft AI Mod Studio's project analysis/build pipeline. They should not be pulled into the generated mod as player-facing systems merely because a traceability edge points to them.

### Crafting does not imply a complete materials economy

Tier A should include only materials consumed by its approved recipes and obtainable through a defined loot or scavenging path. Vanilla Crafting Table remains the first crafting stage. Specialist custom workstations remain separately gated.

### The authored town does not imply a full procedural settlement engine

The first-slice map requires a compact authored town with Market, Hospital, Police Station and safehouse. POI discovery and structure placement can be bounded to those authored landmarks without including a general settlement/city generator.

### Vehicle and NPC dependencies remain conditional

Vehicle seating, vehicle UI and vehicle sound assets should not be pulled into Tier A if vehicles are excluded from the first playable. NPC dialogue help is similarly conditional on survivor NPC interaction being included.

## 4. Required next action

The proposed dispositions must be reviewed against the user's exact first-slice scope decision. Once scope is approved, the scope-map machine register can be revised so every edge has an approved disposition and the 25-edge unresolved count becomes zero. Until then, keep the manifest at revision 1 and `not_approved`.
