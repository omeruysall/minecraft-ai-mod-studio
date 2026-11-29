# Zombie Invasion — First-Slice Two-Tier Scope and Gates v1

**Status:** Design proposal; not approved  
**Date:** 2026-11-29  
**Source manifest:** `schemas/zombie-invasion.project-manifest.v2.draft.json` revision 1  
**Source catalog:** `catalogs/feature-traceability-matrix.v1.json` v1.3.0  
**Source candidate set:** 84 feature IDs  
**Scope rule:** Tier A and Tier B are sequencing proposals only. Neither tier is approved, implemented, built, or runtime-tested.

## 1. Purpose and governing rule

This document decomposes the existing 84 first-slice candidate feature IDs into two delivery gates:

- **Tier A — Minimum playable vertical slice:** proves a complete, repeatable gameplay loop in a small authored town for both selected editions.
- **Tier B — Expanded first release:** adds the confirmed project-level survival/time requirements and additional interface, workstation, balance, hardening, and release-management coverage.

Tier B is still part of the proposed first release, not a cancellation or long-term-only bucket. Features outside these 84 candidates remain in the broader 232-feature project catalog and are not silently pulled into the first release.

The split preserves the selected targets: Java Edition 26.3 + Fabric and Bedrock 26.60 + stable `@minecraft/server` 2.11.0 only where required; experimental Bedrock APIs remain disabled. Each edition needs its own implementation, build, import/load, gameplay, and evidence track. Shared gameplay contracts do not mean shared binaries.

## 2. Tier A — Minimum playable vertical slice

### 2.1 Gameplay outcome

A fresh single-player world must allow the player to:

1. Load into the authored abandoned town at a defined safehouse/spawn point.
2. Explore and scavenge the Market, Hospital, and Police Station; each landmark must have a meaningful, testable gameplay purpose rather than being a decorative shell.
3. Find and use the agreed baseline consumables, weapons, ammunition, equipment, and varied backpack types.
4. Fight all three approved zombie archetypes — Walker, Runner, and Brute — using melee and firearm combat.
5. Trigger the agreed gunfire/noise response so shots can attract nearby zombies through the entity threat/aggro system.
6. Experience item/weapon durability and finite ammunition.
7. Return to a safe location, save, leave/reload, and retain the supported player/world/entity state.
8. Complete the loop independently on Java and Bedrock, with target-specific packages and evidence.

This is a testable core loop, not a promise of every long-term survival or simulation feature.

### 2.2 Tier A feature IDs

- **BASE (8):** BASE-001, BASE-002, BASE-004, BASE-007, BASE-008, BASE-009, BASE-011, BASE-012
- **PLY (3):** PLY-001, PLY-002, PLY-003
- **ITEM (6):** ITEM-001, ITEM-003, ITEM-005, ITEM-007, ITEM-009, ITEM-016
- **CRAFT (2):** CRAFT-001, CRAFT-010
- **ENT (8):** ENT-001, ENT-003, ENT-006, ENT-007, ENT-008, ENT-012, ENT-016, ENT-017
- **COM (5):** COM-001, COM-002, COM-003, COM-004, COM-010
- **WORLD (2):** WORLD-012, WORLD-013
- **STRUCT (4):** STRUCT-001, STRUCT-003, STRUCT-008, STRUCT-010
- **UI (4):** UI-001, UI-002, UI-003, UI-008
- **ASSET (7):** ASSET-001, ASSET-002, ASSET-003, ASSET-005, ASSET-008, ASSET-011, ASSET-012
- **QA (13):** QA-001, QA-002, QA-003, QA-004, QA-005, QA-006, QA-007, QA-008, QA-010, QA-011, QA-013, QA-017, QA-018
- **SHIP (10):** SHIP-001, SHIP-002, SHIP-003, SHIP-004, SHIP-005, SHIP-006, SHIP-008, SHIP-010, SHIP-011, SHIP-012

### 2.3 Tier A acceptance gates

**A-G1 — Project and target integrity**
- The manifest and all identifiers validate.
- Java 26.3/Fabric and Bedrock 26.60 profiles resolve independently.
- Unsupported platform/runtime combinations fail clearly.
- License and attribution records exist for shipped assets.
- No experimental Bedrock API is enabled.

**A-G2 — World and landmark integrity**
- A clean world can be created/imported and loaded.
- Spawn and safe-zone placement are deterministic.
- The authored town contains functional Market, Hospital, and Police Station landmarks.
- The bounded first-slice map has clear world limits/safe areas; no claim of infinite procedural generation is made.

**A-G3 — Player, inventory, and equipment**
- Player health/state and stamina are coherent with damage and combat.
- Item identifiers, stack rules, containers, backpacks, and persistence are consistent.
- Backpack variants have distinct capacities and cannot be nested to create infinite storage.
- Weapons and ammunition are finite; durability and repair rules are deterministic.
- Food, drinks, medicine, and other consumables may exist as items/loot in this tier, but the full hunger/thirst/temperature/fatigue/hygiene simulation is Tier B.

**A-G4 — Combat and zombie behavior**
- Walker, Runner, and Brute are distinct, registered, targetable, damageable, and persistent according to the agreed rules.
- Navigation, obstacle handling, threat selection, and spawn caps are bounded.
- Melee and firearm/projectile paths are independently testable.
- Firing a weapon emits a gameplay noise event; eligible zombies can react through the threat/aggro system. Visual/audio effects alone do not satisfy this rule.
- Durability, ammunition consumption, combat feedback, and loot outcomes are testable.

**A-G5 — Crafting and loot**
- Vanilla Minecraft Crafting Table remains the first/basic crafting stage; it is not replaced.
- Tier A uses only the approved baseline recipes and loot tables.
- Specialist workstations and their dedicated interfaces are Tier B.
- Loot sources and weighted outcomes are deterministic under a fixed test seed/configuration.

**A-G6 — Assets and user-facing information**
- Required custom item/block/entity models, textures, animations, sounds, and UI assets are target-compatible.
- Weapons and the three zombie archetypes have the required custom visual treatment; 3D models must not be represented by flat icons as a substitute.
- HUD, menus, inventory/container surfaces, contextual prompts, and pack fallback work on each target.
- Asset provenance, formats, optimization, and resource-pack compatibility are checked.

**A-G7 — Build, play, save, and evidence**
- Schema, identifiers, dependency graph, compatibility, static analysis, unit, integration, and deliverable build checks pass.
- Both target worlds can be created/imported and loaded.
- In-game acceptance tests cover the complete loop.
- Save/reload tests preserve the required state.
- Test logs and reproducibility information are retained.
- The output includes editable sources, target-specific playable packages/worlds, installation instructions, checksums, clean-install verification, and a final acceptance checklist.
- The known limitations register is maintained; no test is reported as passed without evidence.

## 3. Tier B — Expanded first release

### 3.1 Added gameplay and product outcome

Tier B completes the first release beyond the minimum loop:

- Full first-release hunger/thirst/temperature/fatigue/hygiene module, with food/drink consumption and recovery rules.
- Day/night rules and zombie/NPC reactions to time and other supported environment events.
- Specialist workstations and their interfaces, while preserving the vanilla Crafting Table as the initial stage.
- Expanded death-drop, loot, repair, balance, and difficulty policies.
- Additional player-facing settings, localization fallback, and contextual polish.
- Performance/memory and crash/exploit/duplication/abuse hardening.
- Versioned release notes/changelog.

### 3.2 Tier B feature IDs

- **PLY (1):** PLY-004
- **CRAFT (1):** CRAFT-004
- **ENT (1):** ENT-011
- **COM (2):** COM-011, COM-012
- **WORLD (1):** WORLD-010
- **UI (3):** UI-004, UI-006, UI-012
- **QA (2):** QA-014, QA-015
- **SHIP (1):** SHIP-009

### 3.3 Tier B acceptance gates

**B-G1 — Survival/time module**
- Hunger and thirst are separate, understandable state variables.
- Food and drink items have explicit effects, consumption rules, and spoilage/availability constraints where specified.
- The first-release thirst/hunger rates, recovery, warnings, and failure thresholds are configured and testable.
- Temperature, fatigue, and hygiene are included only to the exact approved depth; they must not be implied by a generic survival toggle.
- Day/night timing is deterministic and persists correctly; zombie/event reactions are tied to actual world time.

**B-G2 — Crafting progression and interfaces**
- Specialist stations unlock only through explicit recipes/progression.
- No advanced item can bypass required production stages through the vanilla table.
- Workstation interfaces are target-specific and expose valid recipes, costs, requirements, and failure reasons.

**B-G3 — Combat and balance completion**
- Death-drop, repair, and expanded loot rules are explicit and do not duplicate or destroy items.
- Difficulty/balance settings have bounded values and reproducible test cases.
- Any unresolved death/restart policy remains clearly disclosed rather than silently assumed.

**B-G4 — UX and localization**
- Settings and localization fallback behave correctly on both targets.
- Unsupported UI capabilities are surfaced as target limitations, not simulated as working controls.

**B-G5 — Release hardening**
- Performance and memory tests cover representative combat, entity density, and world load.
- Crash, exploit, duplication, and abuse tests cover the first-release systems.
- Version, changelog, and release notes identify exact target builds and known limitations.

## 4. Dependency closure audit — blocking issue

The candidate split has been checked against the catalog's proposed dependency edges. The 84 candidates partition cleanly into Tier A and Tier B, and no selected Tier A feature depends on a Tier B feature after the split. However, the catalog also declares prerequisites whose source feature IDs are **outside** the 84-candidate list. These must not be ignored.

The following external prerequisites are present in dependency edges touching the proposed first-slice candidates:

- `BASE-003`, `BASE-005`, `BASE-006`, `BASE-010`
- `ITEM-002`, `ITEM-011`, `ITEM-013`
- `PLY-008`
- `WORLD-001`
- `STRUCT-002`
- `ENT-014`
- `VEH-001`, `VEH-006`

The relevant candidate-facing dependency edges include:
- `BASE-003 → BASE-011`; `BASE-003 → ENT-007`
- `BASE-005 → BASE-012`; `BASE-005 → QA-003`; `BASE-005 → SHIP-006`
- `BASE-006 → QA-003`; `BASE-006 → QA-004`
- `BASE-010 → QA-005`; `BASE-010 → UI-003`
- `ITEM-002 → CRAFT-001`; `ITEM-002 → CRAFT-010`
- `ITEM-013 → CRAFT-004`; `ITEM-013 → UI-003`
- `PLY-008 → COM-012`
- `WORLD-001 → WORLD-010`; `WORLD-001 → WORLD-012`; `WORLD-001 → WORLD-013`; `WORLD-001 → STRUCT-001`
- `ITEM-011 → STRUCT-001`; `ITEM-011 → STRUCT-003`; `ITEM-011 → ASSET-002`
- `STRUCT-002 → STRUCT-010`
- `VEH-006 → UI-004`; `ENT-014 → UI-008`; `VEH-001 → ASSET-008`

**Required closure action before scope approval:** for each external prerequisite, either (a) promote its exact feature ID into the revisioned first-slice scope, or (b) document and approve a bounded sub-capability under a selected candidate feature, with explicit ownership, acceptance criteria, tests, and no claim that the omitted catalog feature is fully delivered. The vehicle sound dependency must be shown as non-applicable to this slice or separated from the asset requirement; vehicles are not part of the first slice.

The matrix edges are proposed design edges, not approved contracts. This audit is a blocker register, not a silent expansion of the 84 IDs.

## 5. Cross-cutting requirements that must be represented in acceptance criteria

Some approved gameplay requirements are more specific than the broad feature names. Their implementation and tests must be linked to the relevant candidate features before approval:

- Walker / Runner / Brute: `ENT-003`, `ENT-006`, `ENT-007`, `ENT-008`, `ENT-012`, `ENT-016`.
- Melee + firearms, finite ammunition, durability: `ITEM-005`, `ITEM-009`, `COM-001` through `COM-004`.
- Gunfire noise attracting zombies: event contract across `COM-004`, `ENT-008`, and `ASSET-008`; audio playback alone is not acceptance.
- Varied backpacks and bounded storage: `ITEM-007`, `UI-003`.
- 3D weapons/zombie assets: `ITEM-016`, `ASSET-002`, `ASSET-003`.
- Functional Market / Hospital / Police Station: `WORLD-013`, `STRUCT-001`, `STRUCT-003`, `STRUCT-008`.
- Vanilla Crafting Table first: `CRAFT-001`; specialist workstations: `CRAFT-004` (Tier B).
- Food/drinks/thirst: `ITEM-003`, `PLY-004` (full survival module Tier B).
- Day/night: `WORLD-010`, `ENT-011` (Tier B).

## 6. Target-specific parity and evidence

Each Tier A and Tier B acceptance item must have:
- a shared intent/acceptance statement;
- a Java implementation mapping and Java-specific test/evidence;
- a Bedrock implementation mapping and Bedrock-specific test/evidence;
- a parity assessment that records equivalent behavior, an approved difference, or unsupported status.

A shared feature ID or shared manifest requirement is not proof of parity. A passing Java test cannot mark Bedrock tested, and vice versa. Build success is not equivalent to world load or in-game acceptance.

## 7. Scope counts and partition validation

- Source candidate IDs: **84**
- Tier A: **72**
- Tier B: **12**
- Duplicate IDs: **0**
- Missing IDs from the source candidate set: **0**
- IDs outside the source candidate set added by this split: **0**
- Tier A → Tier B dependency edges: **0** after moving `ITEM-003` into Tier A and `QA-018` into Tier A.
- External prerequisite closure gaps: **25 proposed incoming edges** requiring explicit resolution; see section 4.

This is a static partition check against catalog v1.3.0. It is not a full manifest schema validation, target build, import test, runtime test, or playtest.

## 8. Decisions and blockers still open

1. Approve, revise, or reject the Tier A/Tier B partition as a whole.
2. Resolve the external dependency closure list in section 4.
3. Freeze the exact first-slice depth of food/drinks/thirst and day/night; Tier B is the current proposal, not an approved deferral.
4. Freeze exact weapon roster, ammunition types, durability and repair balance.
5. Freeze backpack variants and capacities.
6. Freeze first-slice medical/injury/recovery scope.
7. Freeze baseline vanilla-table recipes and Tier B specialist workstation progression.
8. Freeze loot source categories, values, death drops, and restart behavior.
9. Verify Java/Bedrock toolchains and target pack formats with actual build/import/load evidence.
10. Identify test devices/OS and a repeatable test environment for both editions.
11. Resolve build execution and sandbox model.

## 9. Approval and implementation boundary

No approval records are created by this document. The manifest remains revision 1 with its current digest and `user_approval_state: not_approved`. Do not edit the manifest's approval records or mark components/features approved based on this proposal.

Before production:
1. Resolve dependency closure.
2. Revise the candidate set if needed.
3. Create a new manifest revision and recompute its canonical digest.
4. Obtain explicit approval against the exact revision, digest, and feature-ID set.
5. Only then enter generation/build planning.

No mod source code has been generated or changed by this scope decomposition. No JAR, add-on, world, or playable artifact is claimed.

## 10. Related design records

- `docs/ZOMBIE_INVASION_FIRST_SLICE_FEATURE_SCOPE_REVIEW_V1.md`
- `docs/ZOMBIE_INVASION_PROJECT_MANIFEST_V2_DRAFT_REVIEW_V1.md`
- `docs/ZOMBIE_INVASION_MASTER_FEATURE_DEPENDENCY_AND_IMPLEMENTATION_MAP_V1.md`
- `docs/ZOMBIE_INVASION_FEATURE_TRACEABILITY_GAP_ASSESSMENT_V1.md`
- `docs/ZOMBIE_INVASION_IMPLEMENTATION_READINESS_AND_CODE_ENTRY_GATE_V1.md`
- `docs/FIRST_PLAYABLE_DECISION_REGISTER_V1.md`
- `docs/MASTER_DEVELOPMENT_ROADMAP_V2.md`


## 11. Proposed disposition for the 25 external dependency edges

The following is a recommended project-specific closure plan. It does **not** change the global feature catalog, approve a feature, or modify the manifest. Every disposition remains proposed until its acceptance criteria and target tests are linked and the user approves the final scope.

| External feature | Candidate-facing edges | Recommended first-slice treatment | Required bounded acceptance / test |
|---|---|---|---|
| `BASE-003` Runtime platform | `BASE-003→BASE-011`, `BASE-003→ENT-007` | Cover a single-player client with integrated-server execution under the selected target profiles. Dedicated server, Realm, and hosted-server support remain out of scope. | Launch and exercise the same single-player loop on each target; verify unsupported runtime roles are reported rather than implied supported. |
| `BASE-005` Required/optional dependencies | `BASE-005→BASE-012`, `BASE-005→QA-003`, `BASE-005→SHIP-006` | Bounded dependency declarations for only the pinned Java/Bedrock first-slice packages and required libraries. | Validate every declared dependency, version, source, license, and install instruction; reject missing or incompatible required dependencies. |
| `BASE-006` Dependency version resolution/conflict detection | `BASE-006→QA-003`, `BASE-006→QA-004` | Bounded resolution/checking for the pinned target profiles; no general-purpose multi-loader resolver is implied. | Test a valid pinned set, a missing dependency, a version mismatch, and a deliberate conflict for each target. |
| `BASE-010` Client/server split and distribution | `BASE-010→QA-005`, `BASE-010→UI-003` | Client UI plus integrated-server gameplay responsibilities for single-player; no dedicated-server distribution. | Verify UI actions are client-facing while authoritative inventory/gameplay state is validated by the target runtime; package contains no unsupported server artifact. |
| `ITEM-002` Raw materials/ores/drops/processed materials | `ITEM-002→CRAFT-001`, `ITEM-002→CRAFT-010` | Include only the finite ingredient/material subset required by Tier A recipes and loot tables under `ITEM-001`, `CRAFT-001`, and `CRAFT-010`. Full ore/refining/supply-chain breadth is deferred. | Every baseline recipe and loot entry resolves to a registered item; no free, missing, or untracked material is created. |
| `ITEM-011` Custom block families/states | `ITEM-011→STRUCT-001`, `ITEM-011→STRUCT-003`, `ITEM-011→ASSET-002` | Prefer vanilla block families for the authored town. Custom item models remain covered by `ITEM-016`/`ASSET-002`; custom block families are non-applicable unless a required landmark interaction cannot be built from supported vanilla blocks. | Clean-load the town with the vanilla block palette; audit asset references for dangling custom-block IDs. Any required custom block promotes a bounded `ITEM-011` scope item before approval. |
| `ITEM-013` Functional blocks with inventories/interfaces | `ITEM-013→CRAFT-004`, `ITEM-013→UI-003` | For Tier A backpack/container UI, use item-backed storage and supported vanilla container behavior. For Tier B specialist workstations, include only the functional inventory/interface behavior required by `CRAFT-004`. | Test backpack open/store/retrieve/persistence without a custom block; test each Tier B station inventory and recipe UI. Do not infer broad machine interfaces. |
| `PLY-008` Skills/levels/experience/skill trees | `PLY-008→COM-012` | Treat as non-applicable to first-release balance unless skill-based scaling is explicitly selected. Balance remains configuration-driven. | Demonstrate that difficulty and combat balance settings resolve without a skill tree or skill-level dependency. |
| `WORLD-001` World type/dimension plan | `WORLD-001→WORLD-010`, `WORLD-001→WORLD-012`, `WORLD-001→WORLD-013`, `WORLD-001→STRUCT-001` | Bounded one-Overworld, one-dimension authored map profile. No custom dimension, multi-world campaign, or world-type framework. | Create/import and reload the same Overworld map; verify spawn, safe-zone, landmark coordinates, and world-boundary behavior. |
| `STRUCT-002` Villages/settlements/towns/cities | `STRUCT-002→STRUCT-010` | One authored abandoned town only. POI discovery/markers operate on its known landmarks; settlement/city generation and population simulation are deferred. | Discover and mark the Market, Hospital, and Police Station in the authored map; verify no settlement generator is required. |
| `ENT-014` NPC dialogue/schedules/relationships/reputation | `ENT-014→UI-008` | NPC dialogue and relationship systems are not required for this slice. Limit `UI-008` to generic gameplay prompts, item/tooltips, and combat/context messages. | Verify every Tier A prompt is driven by real game state and has no dependency on NPC dialogue, schedule, or reputation data. |
| `VEH-001` Vehicle framework/ownership | `VEH-001→ASSET-008` | Non-applicable: vehicles are not part of the first slice. Exclude vehicle audio from the Tier A asset subset. | Asset manifest contains no vehicle dependency; no vehicle entity or ownership record is generated. |
| `VEH-006` Seats/passengers/driver controls | `VEH-006→UI-004` | Non-applicable: vehicles are not part of the first slice. If `UI-004` is built for Tier B, restrict it to crafting/workstation interfaces. | Verify no seat, passenger, driver, or vehicle-control UI is included in the first-release build. |

### 11.1 Closure status

- Proposed external incoming edges: 25.
- Edges with a recommended bounded-scope or non-applicable disposition above: 25.
- User-approved dispositions: 0.
- Target-specific acceptance evidence: 0.
- Manifest dependency overrides/edge dispositions recorded: 0.

Therefore, the dependency closure is **analyzed but not closed**. Before approval, each proposed disposition must be converted into a project-scoped manifest record with provenance, owner, target applicability, acceptance criteria, and Java/Bedrock test cases. If the user rejects a bounded treatment, the corresponding catalog feature ID must be promoted into the first-slice candidate set and the manifest revision/digest regenerated.


## 12. Machine-readable scope map

The same proposed partition and external dependency dispositions are represented in `schemas/zombie-invasion-first-slice-scope-map.v1.json`. It binds the 84 feature IDs and their traceability records to Tier A/Tier B, preserves the source manifest revision 1 digest, and records all 25 external incoming edges with proposed dispositions.

The JSON map is a review artifact, not a replacement manifest and not an approval record. It does not alter the manifest digest or global feature matrix.
