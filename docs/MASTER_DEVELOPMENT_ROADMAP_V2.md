# Minecraft AI Mod Studio — Master Development Roadmap v2.0

**Status:** Proposed roadmap | **Implementation status:** Not started from this roadmap | **Gate:** Design baseline approval required before application coding

## 1. Roadmap purpose

Convert the product and engine specifications into a dependency-aware delivery sequence. This roadmap is not a promise that every listed capability will ship in the first release. It defines the order in which architecture, vertical slices, platform coverage and advanced systems should be delivered and verified.

## 2. Delivery principles

- Finish and approve the design baseline before application coding begins.
- Build a playable vertical slice before attempting every engine in parallel.
- Preserve modular ownership; do not create one microservice per feature by default.
- Use a modular control-plane application with isolated generation/build/test workers as the initial deployment direction, subject to baseline approval.
- Make Java/Bedrock and loader/version compatibility explicit at planning time.
- Generate real source and playable artifacts; do not substitute mock outputs.
- Treat each phase as gated by evidence, not calendar dates.
- Keep the feature catalog as the source of feature IDs and update traceability status only with evidence.
- No production generation before exact-scope user approval.
- Expand scope only after the preceding slice is demonstrably stable.

## 3. Delivery tracks

1. Governance and design baseline.
2. Canonical project data and API contracts.
3. Identity, authorization, audit and persistence.
4. Conversation, requirements analysis and Project Architect.
5. Compatibility and dependency resolution.
6. Production engine adapters and artifact pipeline.
7. Build, test, integration and delivery.
8. Workspace UX, voice and project collaboration.
9. Publishing, community, moderation and updates.
10. Advanced simulation engines and broad platform coverage.
11. Reliability, performance, security and operations.

Tracks may overlap only when their interface contracts are stable and dependencies are satisfied.

## 4. Phase 0 — Design closure and baseline approval

**Goal:** Resolve contradictions and freeze a coherent first implementation baseline.

Work:
- Review Product Requirements, Architecture, Development Plan and all engine specifications.
- Reconcile Component Ownership Matrix, Manifest v2, API Contract v2, State Machine and Permission Matrix.
- Validate all 232 feature mappings and identify missing or duplicate ownership.
- Identify first playable vertical slice, supported target and explicit non-goals.
- Define acceptance criteria, threat model, migration policy and test evidence.
- Record unresolved decisions and obtain explicit user approval of the baseline.

Exit gate:
- Baseline document approved.
- First vertical slice scope and target are explicit.
- Every in-scope feature has owner, manifest representation, dependencies, acceptance criteria and tests.
- Out-of-scope features are retained in roadmap/catalog, not silently deleted.

No application source coding before this gate.

## 5. Phase 1 — Repository and engineering foundation

**Goal:** Establish reproducible development and safe change controls.

Work:
- Confirm repository layout and branch/PR strategy.
- Add automated formatting, linting, type checks and test orchestration.
- Define environment/configuration separation and secret handling.
- Define local development bootstrap and supported runtime versions.
- Establish CI artifact retention, provenance and dependency scanning.
- Add architecture decision record and API/schema change workflows.

Exit gate:
- Clean checkout can install, validate and run the agreed baseline services.
- CI produces reproducible, traceable results.
- Secrets are not committed and security scanning is active.

## 6. Phase 2 — Canonical data, persistence and API foundation

**Goal:** Make project state durable, revisioned and contract-driven.

Work:
- Implement Manifest Service against the approved v2 schema.
- Implement v1 validation and explicit v1-to-v2 migration.
- Implement canonical serialization/digest and optimistic concurrency.
- Add persistent project/revision/requirement/component/dependency records.
- Implement API Contract v2 for the first vertical slice.
- Add event envelope, idempotency and audit foundations.
- Implement schema and API contract tests.

Exit gate:
- Create/read/update/compare/commit project revision works.
- Migration preserves source and reports ambiguous data.
- Concurrent updates cannot silently overwrite.
- Approval-relevant digest is deterministic and tested.

## 7. Phase 3 — Identity, permissions and secure execution foundation

**Goal:** Establish trust boundaries before generation or deployment.

Work:
- Implement identity/session and scoped project membership.
- Implement authorization policy evaluation and server-side enforcement.
- Implement audit events and privileged-action confirmation.
- Create worker service identities and short-lived job-scoped credentials.
- Establish isolated build/test/generation sandbox.
- Implement secure artifact access, archive validation and secret redaction.

Exit gate:
- Positive/negative permission matrix tests pass.
- Workers cannot approve, publish, access unrelated projects or read provider secrets.
- Generated code and archives execute only in bounded environments.

## 8. Phase 4 — Conversation and Project Architect

**Goal:** Convert user intent into a clear, reviewable, revision-bound plan.

Work:
- Implement conversation sessions and requirement provenance.
- Implement structured clarification questions and blocking conditions.
- Connect AI Gateway through provider-neutral interfaces.
- Add provider/model capability registry, budget and credential references.
- Implement Project Architect plan revisions and component decomposition.
- Implement exact-revision approval and reapproval on scope change.
- Implement state machine transition guards and lifecycle events.

Exit gate:
- A natural-language request produces a structured plan and explicit questions.
- User can edit/review and approve a specific plan.
- No production job starts without valid approval.
- Provider failure does not fabricate a plan or successful result.

## 9. Phase 5 — Compatibility and dependency resolution

**Goal:** Prevent unsupported target combinations and component conflicts.

Work:
- Implement edition/version/loader target profiles.
- Implement supported-version capability records with source/evidence.
- Implement dependency graph, cycle detection and conflict reporting.
- Add target-specific component planning and install requirements.
- Implement impact analysis for changed requirements/components.

Exit gate:
- Unsupported combinations are blocked or clearly marked unresolved.
- Dependency conflicts are actionable and explainable.
- Component generation inputs are pinned to a target profile.

## 10. Phase 6 — First playable production vertical slice

**Goal:** Deliver one complete, genuinely playable project slice end-to-end.

Scope is selected during Phase 0. It should be deliberately narrow, such as one agreed Java loader/version or one Bedrock target, and a small set of compatible components.

Work:
- Implement one production engine end-to-end for the chosen target.
- Generate editable source files from structured component specifications.
- Build a real artifact using isolated workers.
- Add static validation, build test, loader/import test and runtime test.
- Integrate any required datapack/resource/world companion artifacts.
- Package output with checksums, source and installation instructions.
- Add repair loop for a bounded set of known failure classes.

Exit gate:
- Fresh environment can install/load the output.
- Required feature acceptance tests pass in the actual game/runtime.
- Source and binaries are both delivered.
- No demo/mock artifact is presented as a real build.
- All unrun tests are disclosed.

## 11. Phase 7 — Multi-component integration and asset pipeline

**Goal:** Make multiple engines produce compatible deliverables.

Work:
- Implement Asset Registry and immutable asset versions.
- Implement AI asset generation/conversion with provenance/license checks.
- Implement cross-component integration and reference validation.
- Add resource pack, datapack, world and second production engine as prioritized by approved scope.
- Add incremental regeneration from dependency impact analysis.
- Add full project export and clean-install verification.

Exit gate:
- A multi-component project is generated from one manifest revision.
- Shared assets and cross-component references resolve.
- Updating one component does not corrupt unrelated outputs.
- Final bundle contains editable source and runnable artifacts.

## 12. Phase 8 — Workspace UX, preview and voice

**Goal:** Provide the approved chat-centered creative workspace.

Work:
- Implement responsive workspace shell and project navigation.
- Implement center conversation and right-side hybrid project panel.
- Implement preview area tied to real project state.
- Implement text chat, then realtime voice session lifecycle.
- Add plan review, approval, generation progress and artifact inspection UX.
- Ensure mobile and desktop workflows are both usable.

Exit gate:
- UI actions map to authorized API operations.
- Preview clearly distinguishes generated, placeholder and unavailable content.
- Voice errors/fallbacks are explicit; text workflow remains complete.
- No UI-only status can impersonate server-side success.

## 13. Phase 9 — Collaboration and project operations

**Goal:** Support safe team workflows.

Work:
- Implement invitations, project roles and component-scoped grants.
- Implement reviewer/approver separation where approved.
- Implement comments, change requests and revision comparison.
- Implement backup snapshots, restore preview and project history.
- Implement conflict resolution and recovery workflows.

Exit gate:
- Multi-user edits are conflict-safe.
- Permission revocation takes effect.
- Restore is previewed, confirmed and audited.

## 14. Phase 10 — Publishing, community and distribution

**Goal:** Allow safe publication of selected project artifacts.

Work:
- Implement immutable releases and release notes.
- Implement public catalog listings and search.
- Support publishing map-only, mod-only, pack-only or full project as applicable.
- Implement licensing/attribution, content review, reports and moderation appeals.
- Implement update discovery, compatibility warnings and rollback plans.
- Implement explicit local/server installation adapters.

Exit gate:
- Public listings expose only selected artifacts.
- Release files are immutable and checksummed.
- Publishing and installation require separate permissions and confirmation.
- Moderation decisions are auditable and appealable.

## 15. Phase 11 — Domain engine expansion

**Goal:** Expand from the playable slice to the full catalog in dependency order.

Suggested order:
1. Items/equipment/loot and crafting/resource production.
2. NPC/character and combat/AI behavior.
3. Quest/story and world interaction.
4. Events, ecology and wildlife simulation.
5. Economy/trade and settlement/city management.
6. Farming/food and survival/needs.
7. Transportation/logistics/infrastructure.
8. Professions/progression and magic/technology.
9. Advanced structure generation, vehicles, automation and specialized systems.

The order is provisional. Dependency graph, user priorities, target support and technical risk determine actual sequencing. Each engine requires its own adapter, validation and playable acceptance evidence.

Exit gate per engine:
- Engine specification approved.
- Feature IDs mapped.
- Ownership and API contracts stable.
- Tests cover target runtime and integration.
- Real artifact is playable in the supported environment.

## 16. Phase 12 — Platform and ecosystem expansion

**Goal:** Expand supported platforms without claiming false cross-platform compatibility.

Work:
- Add additional Java loaders and supported Minecraft versions.
- Add Bedrock behavior/resource packs and Script API capabilities.
- Add server plugins and dedicated-server operations where supported.
- Add modpack assembly and dependency installation.
- Add platform-specific migration and compatibility matrices.

Exit gate:
- Each platform has independently tested adapters and release evidence.
- Unsupported feature parity is documented.
- Cross-edition compatibility is never implied without a real bridge and tests.

## 17. Phase 13 — Reliability, scale and operations

**Goal:** Harden the product for sustained real-world use.

Work:
- Performance profiling for large projects and worlds.
- Worker quotas, queue fairness, cancellation and retry policies.
- Backup/restore drills and disaster recovery.
- Security penetration testing and dependency supply-chain controls.
- Accessibility, localization and usability testing.
- Operational dashboards, alerting, support diagnostics and incident response.

Exit gate:
- Defined service-level targets are measured.
- Recovery drills meet agreed objectives.
- Critical security findings are closed or explicitly accepted.
- Large-project performance limits are documented.

## 18. Cross-phase quality gates

Every phase must provide:
- traceable feature IDs;
- approved scope and versioned contracts;
- unit, integration and negative tests as applicable;
- security and permission checks;
- build/runtime evidence appropriate to the feature;
- documented known limitations;
- migration and rollback considerations;
- user-visible completion report.

No phase is considered complete solely because code was committed or CI compiled.

## 19. Prioritization model

Rank work using:
- dependency criticality;
- user value and first playable outcome;
- compatibility breadth;
- security/privacy risk;
- implementation uncertainty;
- testability and evidence availability;
- maintenance burden.

Prefer a complete thin vertical slice over broad, shallow, disconnected features.

## 20. Roadmap governance

The roadmap is revised through versioned changes. A phase scope change updates dependencies, estimates, acceptance gates and affected feature IDs. The user approves material scope changes. Feature catalog statuses are updated only when implementation evidence exists.

## 21. Open decisions

The following decisions remain for the first playable milestone:
1. Exact Java version and mod loader.
2. Exact Bedrock version and API stability policy.
3. Shared gameplay feature family and acceptance loop.
4. Sequential or parallel development of the Java and Bedrock tracks.
5. Test devices and runtime environments for both editions.
6. Local/cloud/hybrid generation and build execution.
7. AI provider, privacy, budget and offline fallback policy.
8. First-slice identity and approval policy.

The platform and broad content scope are no longer open: both Java and Bedrock are selected, and the first bundle is mod/world with target-specific packs and data components as applicable.

Detailed register: `docs/FIRST_PLAYABLE_DECISION_REGISTER_V1.md`.
First playable scope: `docs/FIRST_PLAYABLE_VERTICAL_SLICE_SPEC_V1.md`.



## 22. Implementation boundary

This roadmap is a proposed sequence, not a delivery guarantee or evidence of implementation. Existing prototype functionality must be audited and either retained, replaced or migrated during the relevant phase. No application code changes are authorized by this document alone.


## 23. User-selected first playable scope update (2026-11-28)

The first playable milestone is now defined as **both Java Edition and Bedrock Edition**, with a **mod/world bundle**.

The milestone is split into two target-specific vertical slices sharing one product workflow and project manifest:

### 23.1 Java vertical slice
- Java mod.
- Playable Java world/map.
- Datapack.
- Resource pack.
- One exact Minecraft version and one loader to be selected before implementation.
- Produce editable source plus the appropriate runnable/distributable artifacts.

### 23.2 Bedrock vertical slice
- Behavior-pack/add-on implementation of the agreed gameplay feature.
- Playable Bedrock world/map.
- Resource pack.
- Script API use only when required and verified for the selected version.
- Produce editable source plus importable Bedrock package(s).

### 23.3 Shared workflow
Conversation → requirements → one shared project manifest → separate Java/Bedrock compatibility and dependency graphs → explicit scope approval → target-specific generation → integration → target-specific validation → separate playable bundles and a combined project export.

### 23.4 Revised phase sequencing
- Phase 0 must now define a cross-platform feature parity table and approve both target profiles.
- Phase 5 must resolve Java and Bedrock compatibility independently.
- Phase 6 becomes two vertical-slice tracks. They may be developed sequentially if the user approves the schedule, but both must pass their own playable acceptance gates before the milestone is declared complete.
- Phase 7 must verify shared intent and asset references without merging incompatible runtime artifacts.
- CI/test infrastructure must distinguish Java build/load/gameplay tests from Bedrock import/load/gameplay tests.

### 23.5 Scope guard
The first slice does not include all 232 catalog features. It includes a small, explicit set of gameplay requirements selected during design closure. Advanced simulation systems remain later phases unless required by that approved gameplay slice.

### 23.6 Remaining blockers
Exact Java version/loader, Bedrock version/API policy, common gameplay feature set, test environments, local/cloud execution and provider policy remain unresolved. No source-code implementation begins until these are resolved or explicitly deferred and the master baseline is approved.


## 24. User-approved platform baseline (2026-11-28)

The first playable milestone target profiles are confirmed:
- Java Edition 26.3 with Fabric.
- Bedrock Edition 26.60 with stable `@minecraft/server` 2.11.0 when scripting is required.
- Experimental Bedrock APIs disabled.

Phase 0 no longer needs to ask the user to select these versions/loaders/API stability settings. It must instead verify the official toolchain metadata and pin tested patch versions before implementation. The common gameplay feature set and test environment decisions remain open.


## 25. Zombie Invasion dependency-map handoff

The project-specific feature/dependency and implementation map is `docs/ZOMBIE_INVASION_MASTER_FEATURE_DEPENDENCY_AND_IMPLEMENTATION_MAP_V1.md`. It provides L0–L12 dependency layers, feature-family ownership and prerequisite mapping, circular-dependency mitigations, first-playable/long-term boundaries, target-specific delivery rules and proposed implementation waves W0–W10.

This is a planning refinement, not a change to the roadmap's implementation gate. The design baseline, exact first-playable feature mapping, test environments and per-feature Java/Bedrock feasibility still require review before coding begins. The user-approved platform baseline remains Java 26.3 + Fabric and Bedrock 26.60 + stable Script API 2.11.0, with experimental APIs disabled.


## 26. Feature-level traceability closure

The full 232-feature traceability pass is recorded in `catalogs/feature-traceability-matrix.v1.json` v1.3.0. All 232 feature IDs are now mapped to requirement IDs, feature-specific acceptance criteria and test case IDs.

Verified matrix totals:
- 232/232 features mapped for design traceability; 0 remain in `needs_traceability_review`.
- 495 acceptance criteria and 490 unique test case IDs.
- 486 proposed feature-to-feature dependency edges.
- All 232 feature nodes passed static graph validation: unique edge IDs, valid endpoints, no self-edges, unique acceptance/test IDs and a successful topological sort with no dependency cycle.
- Java coverage: 232 `not_assessed`; Bedrock coverage: 232 `not_assessed`; parity: 232 `not_assessed`.
- Implementation: all 232 remain `not_implemented_verified`; evidence records: 0.

This closes the feature-level design traceability gap, not implementation or compatibility. The 486 edges remain proposed, not approved. The test cases are specifications, not executed tests. Exact toolchains, target builds, imports, runtime gameplay and manual playtests are still required before any feature can advance to implemented/built/tested. The first playable scope remains separately bounded; long-term feature mapping does not put every feature into the first release.


## 27. Zombie Invasion code entry gate

The implementation gate is defined in `docs/ZOMBIE_INVASION_IMPLEMENTATION_READINESS_AND_CODE_ENTRY_GATE_V1.md`.

It records the current state as design traceability complete but not ready for full playable implementation. The remaining blockers are: (1) freeze exact first-playable feature IDs in a revisioned manifest; (2) revalidate/pin Fabric and Bedrock toolchains; (3) identify actual test runtimes/devices for both editions; (4) select local/cloud/hybrid build execution and sandbox workflow; and (5) resolve gameplay policies only if they are included in the first slice.

The document proposes W0–W7 for the first playable and W8–W9 for long-term expansions. It does not start source-code implementation or claim a playable mod. Existing user-approved targets and gameplay decisions remain unchanged.


## 28. Consolidated Zombie Invasion first-slice baseline

The first-playable specification now consolidates the explicit user-approved Zombie Invasion requirements: Java 26.3 + Fabric, Bedrock 26.60 + stable Script API 2.11.0, experimental APIs off, single-player, abandoned expandable town, functional Market/Hospital/Police Station, Walker/Runner/Brute, melee + firearms, bounded gunfire noise, durability, finite ammunition, backpack variety and staged crafting with vanilla Crafting Table first.

The consolidated scope is in `docs/FIRST_PLAYABLE_VERTICAL_SLICE_SPEC_V1.md` sections 22–23. Exact first-slice feature IDs and additional survival/medical/crafting details still need a revisioned manifest freeze; long-term systems do not automatically enter the first release.


## 29. Current target toolchain candidates

Current documentation research is recorded in `docs/ZOMBIE_INVASION_TARGET_TOOLCHAIN_COMPATIBILITY_RESEARCH_2026-11.md`.

- Java 26.3: current Fabric Develop selector recommends Loader 0.20.1, Loom 1.19-SNAPSHOT and Fabric API 0.166.0+26.3; Java runtime baseline is 25+. Gradle wrapper version remains unresolved pending the chosen Loom build. These are compatibility candidates, not a completed project build.
- Bedrock 26.60: the official 2026-10-27 changelog confirms stable `@minecraft/server` 2.11.0. Experimental APIs remain disabled. Pack format and actual import/load remain unverified.
- The manifest records these candidates and keeps build verification false. Java and Bedrock runtime tests remain separate and not run.

No implementation or compatibility pass is claimed.


## 30. Project Manifest v2 draft baseline

The draft manifest is `schemas/zombie-invasion.project-manifest.v2.draft.json`; its review and structural validation record is `docs/ZOMBIE_INVASION_PROJECT_MANIFEST_V2_DRAFT_REVIEW_V1.md`.

The draft has 18 project requirements, 9 proposed components, 8 unresolved component dependency edges, 14 target-specific validation plans and 8 planned deliverable definitions. It contains 84 candidate first-slice feature IDs, all present in the 232-feature catalog. The candidate list is explicitly `proposed_not_approved`; the manifest has no approval records or test evidence. Production remains blocked until the user approves the exact feature-ID scope and remaining implementation prerequisites.


## 31. First-slice feature scope review

The 84 candidate feature IDs are expanded by family and rationale in `docs/ZOMBIE_INVASION_FIRST_SLICE_FEATURE_SCOPE_REVIEW_V1.md`. This is a readable review aid only; every candidate remains `proposed_not_approved`. The user must approve or revise the exact list before production.


## 32. Two-tier first-slice scope and dependency closure (2026-11-29)

The proposed 84-ID scope is sequenced as Tier A (72 IDs; minimum playable vertical slice) and Tier B (12 IDs; expanded first release). Full hunger/thirst and day/night modules, specialist workstations, expanded balance, settings/localization, performance/security hardening, and release notes are in Tier B as a proposal.

Specification: `docs/ZOMBIE_INVASION_FIRST_SLICE_TWO_TIER_SCOPE_AND_GATES_V1.md`.

The dependency audit finds 25 proposed incoming edges from feature IDs outside the candidate set. Scope approval remains blocked until each prerequisite is promoted or covered by an explicit, bounded, tested sub-capability. The manifest remains unapproved; no implementation is authorized by this roadmap update.


## 33. External dependency closure proposal (2026-11-29)

The two-tier scope document now includes a proposed treatment for all 25 incoming dependency edges from outside the 84-ID candidate set. It recommends bounded sub-capabilities for single-player integrated runtime, pinned dependencies, baseline materials, one Overworld, one authored town, and limited workstation interfaces; it marks skill trees, NPC dialogue/reputation, and vehicle systems non-applicable unless the scope changes.

These are not approvals. The closure status is analyzed but not closed: no manifest overrides, user approvals, or Java/Bedrock test evidence exist. Scope freeze remains blocked until each disposition is approved and recorded or its source feature ID is promoted.


## 34. Machine-readable scope map (2026-11-29)

The proposed 84-ID first-slice partition and external dependency closure recommendations are encoded in `schemas/zombie-invasion-first-slice-scope-map.v1.json`. It records 72 Tier A IDs, 12 Tier B IDs, 25 incoming edges, and 13 external prerequisite feature dispositions. This map is not an approval and does not modify the manifest's revision 1 digest.


## 35. Java/Bedrock technical feasibility map (2026-11-29)

Added a target-specific technical feasibility assessment for all 84 proposed first-slice feature IDs:
- Human-readable: `docs/ZOMBIE_INVASION_JAVA_BEDROCK_TECHNICAL_FEASIBILITY_MATRIX_V1.md`
- Machine-readable: `schemas/zombie-invasion-java-bedrock-feasibility.v1.json`

Both target adapters are mapped, but runtime support remains unverified. The roadmap now requires shared gameplay contracts, separate edition implementations and scenario-based semantic parity evidence. Eight prototype gates are proposed and not run. Bedrock backpack UI/storage, firearm input/recoil, rich HUD/POI UI, AI behavior and persistence migration are explicit technical risks.


## 36. Shared gameplay contract and platform adapter interface (2026-11-29)

The next architecture layer is defined in `docs/ZOMBIE_INVASION_SHARED_GAMEPLAY_CONTRACTS_AND_PLATFORM_ADAPTER_INTERFACE_V1.md`, with machine-readable definitions in `schemas/zombie-invasion-shared-gameplay-contracts.v1.schema.json`.

This establishes canonical records and state transitions for zombie archetypes, weapons, items, player/world state, POIs, gameplay events and test evidence. It also defines server-authoritative mutation, idempotency, schema migration and semantic parity fixtures.

These are design artifacts only. The schema has not yet been run through a formal validator; no runtime code or build is claimed.


## 37. Prototype validation and acceptance test plan

Added the 8-gate / 62-case validation plan:
- `docs/ZOMBIE_INVASION_PROTOTYPE_TEST_PLAN_AND_CROSS_EDITION_ACCEPTANCE_V1.md`
- `schemas/zombie-invasion-prototype-test-plan.v1.json`

The cases establish explicit setup, action and expected result for each target. The most stringent invariants are no item duplication/loss, no duplicate damage/ammo/loot, server-authoritative mutations, stable POI persistence, clean package import and no experimental Bedrock APIs.

All tests are design-only and remain unrun. Test evidence must be stored separately for Java and Bedrock before any parity claim.


## 38. Test case traceability completion

All 62 prototype cases now link directly to candidate feature IDs, requirement IDs, acceptance criteria, catalog test-case IDs and primary specification paths. The machine-readable test plan records zero missing case mappings and zero out-of-scope feature references.

This completes the test-plan reference map, not runtime verification. Both target test suites remain unexecuted and parity evidence remains zero.



## 39. Automated test execution and evidence pipeline

Added `docs/ZOMBIE_INVASION_AUTOMATED_TEST_EXECUTION_AND_EVIDENCE_PIPELINE_SPEC_V1.md`.

The next validation architecture is divided into shared test catalog/fixtures/orchestration/normalization/evidence layers and separate Java and Bedrock runners. The Java candidate pipeline includes pinned Fabric build, unit/integration/GameTest feasibility, clean JAR installation and save/reload. The Bedrock candidate pipeline includes JSON/manifest validation, TypeScript/stable API checks, clean BP/RP import and a still-unresolved licensed in-world automation harness.

Per-attempt evidence must include fixture/seed, exact versions, source and artifact hashes, normalized initial/final state, logs and explicit result status. A target pass cannot imply a second-target pass. All automation is proposed only; implementation and test execution remain zero.



## 40. Machine-readable test evidence record

Added `schemas/zombie-invasion-test-execution-evidence.v1.schema.json` for immutable per-attempt Java/Bedrock evidence. It records test identity, target/runtime, fixture/seed, assertions, normalized states, artifact hashes, failure details and retry linkage.

JSON parsing succeeded; formal JSON Schema validation and real execution-record validation remain pending. No test runner or evidence service has been implemented.


## 41. Feature-level Java/Bedrock compatibility decision register

Added `docs/ZOMBIE_INVASION_FEATURE_LEVEL_JAVA_BEDROCK_COMPATIBILITY_DECISIONS_V1.md` and `schemas/zombie-invasion-feature-platform-decisions.v1.json` to map all 84 candidate feature IDs to per-edition mechanisms, risk, required proof and unresolved decisions.

Current design disposition: Java 67 supported candidates / 5 blocked-unverified / 12 Tier B deferred; Bedrock 55 supported candidates / 4 alternative-required / 13 blocked-unverified / 12 Tier B deferred. Every record has `evidence_status: not_proven`; there are zero verified parity features. These counts are classifications, not implementation or runtime success.

Roadmap impact: P-01 through P-08 prototype gates must close before scope freeze and implementation. Bedrock storage, combat input and UI fallback are critical blockers. The original 232-feature catalog target coverage remains `not_assessed`; this more granular register is a supplemental decision layer, not a replacement or status upgrade. Manifest approval and code-entry authorization remain outstanding.


## 42. Prototype fixture catalog and execution preparation

Added `docs/ZOMBIE_INVASION_PROTOTYPE_FIXTURE_CATALOG_V1.md` and `schemas/zombie-invasion-prototype-fixtures.v1.json`. The catalog maps all 62 planned cases to eight isolated gate fixture profiles and deterministic test-harness seeds, yielding 124 nominal target executions across Java and Bedrock.

The fixture layer deliberately leaves unapproved values unresolved: zombie and weapon balance, backpack capacity, recipe/loot outputs, POI coordinates, HUD thresholds and exact target toolchains. Concrete existing conservation/ammunition examples are retained. No game world, test runner or evidence has been created; all cases remain `not_run`. Fixture parsing/definition cannot be reported as a test pass.


## 43. Bedrock 26.60 stable API constraints

The focused official-documentation audit is `docs/ZOMBIE_INVASION_BEDROCK_STABLE_API_CONSTRAINT_AUDIT_V1.md`. It excludes beta `playerItemAttackEntity` and `BlockRecipeProcessingComponent`, experimental entity storage, experimental container-title and collision-box syntax, and requires strict target-version entity/AI JSON validation.

Roadmap consequence: retain Bedrock P-02 combat, P-03 backpack and P-06 UI as explicit prototype gates. Stable native alternatives must satisfy the same gameplay invariants; experimental APIs are not a permitted shortcut. Stable WorldClock APIs may support future day/night work but do not approve the deferred Tier B feature. No runtime evidence is created.


## 44. Java toolchain pinning decision

The current official Fabric selector recommends Loader 0.20.1, Loom 1.19-SNAPSHOT and Fabric API 0.166.0+26.3. Official Loom documentation specifies `net.fabricmc.fabric-loom` for non-obfuscated Minecraft 26.1+. A stable Loom 1.19 release is also published, but the official 26.3 porting guide does not give an exact Gradle wrapper for the current selector combination.

The roadmap therefore requires an isolated minimal toolchain proof comparing stable Loom 1.19 with 1.19-SNAPSHOT and verifying the exact Gradle wrapper before production implementation. The unofficial Gradle 9.7.1 recommendation associated with an older Loom/API combination is not accepted as current evidence. No build has been run.


## 45. Master design closure register

Added the consolidated closure register at `docs/ZOMBIE_INVASION_MASTER_DESIGN_CLOSURE_REGISTER_V1.md` with machine-readable companion `schemas/zombie-invasion-design-closure-register.v1.json`. It contains 23 open decisions (12 user decisions, 7 technical proof obligations, 4 design resolutions), each with required action, closure evidence and blocking gate.

Roadmap order: close exact scope and the 25 incoming dependency edges; prove stable Bedrock backpack/combat/UI and reproducible Java/Bedrock toolchains/runners; lock only the minimum P-01–P-08 fixture values; freeze persistence/schema/parity contracts; then approve the exact manifest digest. No decision is closed, no manifest is approved and production code remains unauthorized.


## 46. External dependency closure work product

The 25 incoming dependency edges are individually analyzed in `docs/ZOMBIE_INVASION_EXTERNAL_DEPENDENCY_CLOSURE_REVIEW_V1.md` and `schemas/zombie-invasion-external-dependency-closure.v1.json`: 4 Studio pipeline requirements, 12 bounded sub-capabilities, 3 split/bounded capabilities and 6 conditional/non-applicable edges.

The proposal deliberately keeps Studio dependency/QA checks outside the generated game mod, bounds world and structure support to the authored town, and prevents vehicle/NPC/skill systems from entering Tier A implicitly. All edge dispositions remain proposed pending explicit approval.


## 14. Feature-level scope recommendation input

Phase 0 now has a complete recommendation pass over all 84 existing first-slice candidate IDs: `docs/ZOMBIE_INVASION_FIRST_SLICE_FEATURE_BY_FEATURE_SCOPE_RECOMMENDATION_V1.md` and `schemas/zombie-invasion-first-slice-feature-scope-recommendation.v1.json`. The proposal retains 72 Tier A candidates and defers 12 Tier B candidates, with explicit links to 25 proposed external dependency edges and 62 unexecuted prototype cases. This is a decision input only; it does not approve scope, modify manifest revision 1, prove platform feasibility, or authorize production coding. DEC-001 and DEC-002 remain open until the user approves the exact IDs and dependency dispositions and technical blockers have evidence.


## World simulation design dependency

Before implementation of distant-region progression, horde travel, NPC settlement catch-up or offline resource cycles, close DEC-024 and its proposal `docs/ZOMBIE_INVASION_WORLD_SIMULATION_OFFLINE_REGION_PROGRESSION_DESIGN_V1.md`. The shared logical clock, region cursor, deterministic interval and transactional persistence contracts depend on DEC-016. Offline elapsed-time policy, seasonal scope and performance budgets remain explicit decisions; this roadmap does not authorize implementation or expand the first playable scope.


## 47. Codespaces + Copilot prompt-driven implementation protocol

The implementation handoff is governed by `docs/CODESPACES_COPILOT_PROMPT_DRIVEN_DEVELOPMENT_WORKFLOW_V1.md`. The assistant prepares a bounded, self-contained engineering prompt; the user runs it in GitHub Codespaces with Copilot Chat; Copilot inspects, implements and verifies; the assistant reviews the evidence before issuing the next task.

This changes the execution method, not the design-first authorization gate. The current master baseline and first coding scope remain unapproved. No source-code changes are authorized until the product owner explicitly approves the baseline and exact first task. Each Copilot report must distinguish passed checks from `NOT_RUN` runtime/gameplay checks. No destructive Git operations, unrelated cleanup, unapproved dependency upgrades, commits or pushes are permitted by default.

The proposed initial coding sequence is repository reconnaissance, reproducible environment proof, schema/contract validation, durable revisioned project state, revision-bound approval, Project Architect planning, conversation integration, isolated workers, then separate Java and Bedrock vertical-slice implementations. This sequence remains proposed and is subject to the approved baseline.


## 48. Codespaces and target-runtime test environment strategy (2026-12-03)

Added `docs/CODESPACES_MINECRAFT_TARGET_TEST_ENVIRONMENT_STRATEGY_V1.md` to distinguish repository/build verification from actual Minecraft runtime evidence.

The execution model now has three explicit environments:
- GitHub Codespaces for repository work, static checks, schema/contract validation, deterministic unit tests and pinned artifact builds;
- a licensed Java 26.3 + Fabric runtime for Java import/load and in-game acceptance;
- a licensed Bedrock 26.60 runtime for BP/RP/world import/load and in-game acceptance, with experimental APIs disabled.

A Codespaces build cannot prove client import, world load, rendering, controls or gameplay. Java and Bedrock require separate runtime evidence. Exact installed runtime versions, devices, log collection and clean-install procedures remain unconfirmed.

The next safe Copilot task is CP-00 read-only repository reconnaissance. It must inspect branch, worktree, instructions, tool versions and existing tests without editing. CP-01 prepares an environment proof plan. Source-changing tasks remain gated by explicit approval of the baseline and exact task scope. No build, import or gameplay test is claimed by this roadmap entry.
