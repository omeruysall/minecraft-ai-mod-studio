# Codespaces and Minecraft Target Test Environment Strategy v1

**Status:** Architecture proposal — not approved as a production execution baseline  
**Date:** 2026-12-03  
**Repository:** `omeruysall/minecraft-ai-mod-studio`  
**Related workflow:** `docs/CODESPACES_COPILOT_PROMPT_DRIVEN_DEVELOPMENT_WORKFLOW_V1.md`  
**Related test pipeline:** `docs/ZOMBIE_INVASION_AUTOMATED_TEST_EXECUTION_AND_EVIDENCE_PIPELINE_SPEC_V1.md`

## 1. Purpose

Define what GitHub Codespaces and Copilot can reliably do, what requires an actual Minecraft runtime, and how the user, Copilot and the assistant hand off evidence without treating a successful source build as a playable result.

This document does not authorize source-code changes, select a licensed game runtime, or claim that either target has been tested.

## 2. Execution boundary

The project uses three distinct execution environments.

| Environment | Primary responsibility | What it can prove | What it cannot prove by itself |
|---|---|---|---|
| GitHub Codespaces | Repository work, source generation, deterministic tests, static validation, build/package creation | Source checks, schema checks, unit tests, dependency resolution, reproducible build output when toolchains are pinned | Actual Minecraft client import, world load, controls, rendering, gameplay feel, device-specific behavior |
| Java target runtime | Install and run the exact Java 26.3 + Fabric artifact in a clean licensed profile | Mod discovery, launch, world creation, in-game behavior, save/reload and target logs | Bedrock compatibility |
| Bedrock target runtime | Import and run the exact Bedrock 26.60 BP/RP/world package in a clean licensed profile | Pack import/load, content logs, in-world behavior, save/reopen and target-device behavior | Java compatibility |

Codespaces remains the main engineering workspace. It is not assumed to be a licensed Minecraft client or a full graphical game-test host.

## 3. Codespaces responsibilities

Copilot tasks may use Codespaces for:

- read-only repository reconnaissance and Git status reporting;
- Java/Fabric source compilation after the exact JDK, Gradle, Loom, Loader and Fabric API pins are proven;
- Bedrock manifest/JSON validation and TypeScript type-checking against the exact stable API package;
- shared contract and JSON Schema validation;
- deterministic domain/unit tests that do not require a live game;
- dependency, identifier, resource-reference and pack-structure validation;
- artifact creation, checksums and build-log collection;
- CI workflow authoring after the runner design is approved.

A Codespaces pass must be reported with the exact command, exit status, tool versions, source revision and artifact hash.

## 4. External runtime responsibilities

### 4.1 Java

The Java acceptance environment must identify:

- exact Minecraft Java 26.3 client/runtime build;
- exact Fabric Loader and Fabric API versions;
- exact Java runtime build;
- operating system and device profile;
- clean profile/install procedure;
- test world seed and fixture revision;
- method for collecting latest.log, crash reports and test output.

A JAR compiling in Codespaces is not evidence that the target client discovers or loads it. At least one clean client launch and in-world acceptance pass is required for each relevant release gate.

### 4.2 Bedrock

The Bedrock acceptance environment must identify:

- exact Minecraft Bedrock 26.60 runtime/build;
- device and operating system;
- stable Script API availability where scripting is required;
- experimental toggles explicitly disabled;
- BP/RP/world import procedure;
- content-log access and script-error capture;
- clean-world creation and save/reopen procedure.

A valid manifest or TypeScript compilation is not evidence that the packs import or execute in the target game. The licensed runtime and any automation capability must be identified before a fully automated Bedrock gameplay runner is promised.

## 5. Test classification

Every check must be assigned one of these classes:

1. **Static:** syntax, schema, formatting, type-checking, identifiers, dependency graph and forbidden-API scan.
2. **Unit:** deterministic shared logic, inventory conservation, damage calculations and state transitions without Minecraft runtime.
3. **Build:** creation of the exact target artifact with pinned dependencies.
4. **Import/load:** artifact installation/import and successful target startup.
5. **In-game integration:** entities, controls, world interactions, inventory, crafting, UI and persistence in the actual game.
6. **Human acceptance:** usability, readability, input comfort, visual/audio quality and gameplay completeness.

The report must not promote a lower class into a higher one. For example, a build pass cannot satisfy import/load or human acceptance.

## 6. Evidence contract

Every target test report must record:

- task ID, test case ID and attempt number;
- repository, branch and source commit;
- manifest revision and digest, when applicable;
- target edition and exact game/runtime version;
- exact loader/API/JDK/Gradle/tool versions as applicable;
- operating system and device for runtime tests;
- fixture ID, seed and starting-state description;
- exact command or manual action sequence;
- expected result and observed result;
- exit code, logs and relevant screenshots/video when appropriate;
- artifact path and SHA-256 hash;
- status: PASS, FAIL, BLOCKED, SKIPPED or NOT_RUN;
- limitation and next action.

Evidence must be retained per attempt. A retry creates a new attempt and must not overwrite the earlier failure.

## 7. Copilot prompt sequence

The prompt-driven process should use separate tasks with explicit boundaries:

| Task | Mode | Permitted action | Exit condition |
|---|---|---|---|
| CP-00 | Read-only reconnaissance | Inspect repository, branch, dirty state, project instructions, tool versions and existing tests; no edits | Verified repository baseline report |
| CP-01 | Environment proof plan | Propose exact static/build commands and identify missing runtime requirements; no product source edits | Reproducible command matrix reviewed |
| CP-02 | Contract validation | After approval, implement only schema/contract validation harness | Formal schema and sample-record tests pass |
| CP-03 | Durable project state | After approval, implement the smallest revisioned persistence slice | Migration, recovery and concurrency tests pass |
| CP-04 | Approval workflow | After approval, implement revision-bound approval/audit behavior | Stale revision and unauthorized approval tests pass |
| CP-05+ | Feature implementation | One dependency-ready vertical slice per prompt | Task-specific evidence accepted before next prompt |

CP-00 is a read-only audit and may be prepared before the production code-entry gate opens. CP-02 onward require explicit task authorization. A task prompt must never bundle reconnaissance, architecture redesign and broad implementation into one unbounded request.

## 8. Device and runtime inventory

Before first playable scope freeze, record one usable test environment for each target. Do not infer Minecraft ownership, installed edition, runtime version, or hardware capability from the fact that Codespaces is available.

The inventory record must include:

| Field | Java | Bedrock |
|---|---|---|
| Licensed game available | Unconfirmed | Unconfirmed |
| Exact target runtime installed | Unconfirmed | Unconfirmed |
| OS/device | Unconfirmed | Unconfirmed |
| Clean install/import verified | Not run | Not run |
| Log collection verified | Not run | Not run |
| Manual acceptance operator | To be assigned | To be assigned |
| Automated in-world runner | Not selected | Not selected |

A user device can be selected as the manual acceptance environment only after its edition, exact version and import capability are verified. Codespaces must not be treated as a substitute for a licensed target runtime.

## 9. Security and preservation

- Treat Copilot-generated code, build scripts and dependencies as untrusted until reviewed.
- Run generated builds in the Codespaces workspace or an approved isolated worker; do not execute arbitrary generated artifacts in the Studio control plane.
- Keep credentials out of prompts, repository files and logs.
- Preserve dirty worktree changes; stop when intended files overlap unrelated edits.
- Do not run destructive Git commands, mass cleanup, force pushes or unapproved dependency upgrades.
- Store artifacts and logs under task-specific paths; never overwrite a previously accepted artifact.
- Do not package or distribute game assets unless their provenance and license are recorded.

## 10. Blocking decisions

The following remain open and must be resolved before a first playable can be declared ready:

1. Exact reproducible Java toolchain, including Gradle wrapper and JDK patch.
2. Exact Bedrock pack format/dependency metadata and clean import on 26.60.
3. Actual licensed Java and Bedrock test environments.
4. Whether Bedrock in-world automation is feasible or the first acceptance gates require manual execution.
5. Artifact retention location, quota and evidence access policy.
6. Whether build execution remains in Codespaces or moves to an isolated worker for untrusted generation.

## 11. Current disposition

- Codespaces is the primary prompt-driven development workspace.
- Copilot is the code-writing agent only when a specific task is authorized.
- Actual Java and Bedrock game behavior must be verified in their own runtimes.
- CP-00 read-only reconnaissance is the next safe execution task.
- Production source changes remain blocked by the master design/manifest approval gate.
- No build, import, runtime or gameplay test is claimed by this document.
