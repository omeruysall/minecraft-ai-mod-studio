# Codespaces + Copilot Prompt-Driven Development Workflow v1.0

**Status:** Draft operating specification — not an implementation authorization  
**Owner:** Product owner / project maintainer  
**Repository:** `omeruysuysall/minecraft-ai-mod-studio`  
**Execution environment:** GitHub Codespaces  
**Implementation agent:** GitHub Copilot Chat / coding agent, when explicitly enabled  
**Date:** 2026-12-03

## 1. Purpose

This document defines the controlled development process for implementing Minecraft AI Mod Studio and its first game project, Zombie Invasion, through prompts executed by GitHub Copilot inside GitHub Codespaces.

The assistant prepares the engineering task, repository context, constraints, acceptance criteria and verification instructions. The user submits the prompt to Copilot. Copilot inspects and edits the repository, runs the requested checks and reports the result. The assistant reviews that report and prepares the next task.

This workflow does not authorize coding by itself. The existing design-first coding gate remains in force until the product owner explicitly approves the implementation baseline and first coding scope.

## 2. Roles and authority

### 2.1 Assistant — task architect and reviewer

The assistant is responsible for:
- selecting the next dependency-ready task;
- preparing a self-contained, repository-aware Copilot prompt;
- stating the exact permitted scope and prohibited changes;
- defining acceptance criteria and verification commands;
- reviewing Copilot's summary, changed-file list, test output and unresolved risks;
- identifying whether the task passes, fails or needs a bounded repair task;
- keeping design records and implementation claims consistent with evidence.

The assistant must not claim that Copilot ran a command, changed a file, passed a test or committed code unless the user supplies evidence or an available repository tool verifies it.

### 2.2 User — execution operator and approval authority

The user is responsible for:
- opening the intended Codespace and repository branch;
- pasting the prepared prompt into Copilot Chat;
- reviewing any Copilot request for broader permissions or destructive actions;
- sharing the final report and relevant errors;
- explicitly approving material scope changes and implementation gates.

The user remains the approval authority. A Copilot statement such as "done" is not approval and is not proof of successful behavior.

### 2.3 Copilot — repository implementation agent

Copilot may inspect and modify only the scope authorized by the current task prompt. It must:
- inspect repository status and relevant files before editing;
- preserve unrelated and uncommitted work;
- make focused, minimal changes;
- follow existing project conventions and stable IDs;
- add or update tests with implementation changes;
- run only commands appropriate to the repository and task;
- report exact files, commands, results, failures and unverified behavior.

Copilot must not silently broaden scope, replace architecture, invent compatibility, fabricate test results or mark unrun checks as passed.

## 3. Repository and change-safety rules

1. GitHub repository `omeruysall/minecraft-ai-mod-studio`, branch `main`, is the source of truth unless a task explicitly names another branch.
2. Before editing, Copilot must report the current branch and `git status --short`.
3. Never run destructive or state-discarding commands such as `git reset --hard`, `git clean -fd`, `git checkout -- .`, bulk restore, or stash operations unless the user explicitly authorizes that exact operation.
4. Never overwrite, delete, rename or reformat unrelated files.
5. Do not stage, commit, push, merge or open a pull request unless the current prompt explicitly authorizes that action.
6. Do not add secrets, tokens, private keys or real credentials to source files, logs, prompts or commits.
7. Do not install or upgrade dependencies without stating why, the expected impact and the lockfile changes.
8. If the worktree contains changes that overlap the task, stop before editing and report the conflict.
9. If the task requires a schema or contract change, update its versioning, migration and tests as specified; do not silently break existing data.
10. A failed command must be reported with its exit status and relevant output. Do not hide or reinterpret failures as success.

## 4. Standard task lifecycle

Each implementation task follows these gates in order:

### Gate 0 — Authorization

Confirm that the design baseline and the specific implementation task are approved. If not, remain in design/documentation mode.

### Gate 1 — Repository reconnaissance

Inspect:
- branch and working-tree state;
- relevant source files and tests;
- package/build configuration;
- existing interfaces, schemas and stable identifiers;
- applicable architecture and feature specifications.

Do not edit during reconnaissance.

### Gate 2 — Task plan

Copilot returns:
- understanding of the task;
- files expected to change;
- proposed implementation steps;
- dependencies and risks;
- tests and commands to run.

If the actual scope materially differs from the prompt, stop and request a revised task.

### Gate 3 — Implementation

Make the smallest coherent change that satisfies the approved task. Avoid unrelated cleanup and speculative features.

### Gate 4 — Verification

Run, as applicable:
- formatting and lint checks;
- type/static checks;
- unit tests;
- integration/contract tests;
- build/package checks;
- target-specific Minecraft import/load/gameplay checks.

A check that cannot run in Codespaces or without a game runtime must be recorded as `NOT_RUN`, with the reason and required environment. Static success must not be described as in-game success.

### Gate 5 — Review report

Copilot must return the report defined in section 7. The assistant reviews the report before another implementation prompt is issued.

### Gate 6 — Next-task decision

- **PASS:** all required task checks passed and no blocking issue remains; proceed to the next dependency-ready task.
- **PASS_WITH_LIMITATIONS:** scoped work is valid, but named checks remain not run; proceed only if the next task does not depend on the unverified behavior.
- **FAIL:** required checks failed or acceptance criteria are unmet; prepare a focused repair prompt.
- **BLOCKED:** missing authorization, overlapping changes, unavailable dependency/runtime, or unresolved design decision; stop and return to design/decision work.

## 5. Prompt construction contract

Every Copilot task prompt prepared by the assistant must contain these sections:

1. **Task ID and title** — stable, unique identifier.
2. **Authorization boundary** — approved / not approved; exact scope.
3. **Repository context** — repository, branch expectation and relevant paths.
4. **Objective** — one measurable engineering outcome.
5. **Source of truth** — exact specifications, schemas, contracts and feature IDs.
6. **In scope** — permitted files, behavior and deliverables.
7. **Out of scope** — explicit exclusions.
8. **Safety constraints** — preservation, secrets, dependency and git rules.
9. **Implementation requirements** — interfaces, error handling, persistence, compatibility and observability as relevant.
10. **Acceptance criteria** — observable, binary where possible.
11. **Verification** — exact commands or test procedures; identify runtime-only checks.
12. **Required report** — changed files, tests, evidence, limitations and git status.

Prompts must be self-contained enough to execute without relying on hidden chat history. They should reference repository documents by path and instruct Copilot to read them before coding.

## 6. Minecraft-specific implementation constraints

- Java Edition and Bedrock Edition are separate target adapters. Do not assume a Java API, loader, mod, datapack or artifact works on Bedrock.
- The current proposed targets are Java 26.3 + Fabric and Bedrock 26.60 + stable `@minecraft/server` 2.11.0 where scripting is required; exact toolchain and runtime compatibility must be revalidated at implementation time.
- Experimental Bedrock APIs remain disabled for the first playable target unless explicitly approved otherwise.
- Shared gameplay contracts express equivalent intended outcomes; they do not require identical implementation or guarantee parity.
- Every target must have separate build/import/load/runtime evidence.
- The shared project manifest and feature IDs remain canonical. Any material change to requirements, components, ownership, dependencies or deliverables requires a new manifest/plan revision and renewed approval.
- Do not generate placeholder JARs, fake world files, mock deliverables or success-shaped empty artifacts.
- A successful compile is not proof that a mod loads, a pack imports, a world opens or gameplay works.
- Preserve all features outside the first playable scope in the catalog and roadmap; do not delete them to simplify the first slice.

## 7. Mandatory Copilot completion report

Copilot must end every task with:

- Task ID and outcome: PASS / PASS_WITH_LIMITATIONS / FAIL / BLOCKED.
- Branch name and final `git status --short`.
- Files created, modified and deleted (deletions must have explicit authorization).
- Summary of behavior implemented.
- Tests and commands executed, each with exact result.
- Checks not run and why.
- Build artifacts created and their exact paths, if any.
- Compatibility/runtime evidence and test environment.
- Known defects, risks and follow-up dependencies.
- Whether any scope or design decision changed.
- Confirmation that no unauthorized commit/push or destructive operation occurred.

The report must distinguish observed facts from assumptions. If output is truncated or unavailable, state that limitation.

## 8. First implementation sequence — proposed, not approved

After the design baseline and first coding scope are approved, the recommended sequence is:

1. Repository reconnaissance and reproducible Codespaces baseline; no product behavior changes.
2. Contract/schema validation harness for the approved manifest and API contracts.
3. Durable project/revision storage and deterministic manifest digest.
4. Revision-bound approval and audit trail.
5. Project Architect planning pipeline against the canonical feature catalog.
6. Conversation UI integration with the planning API.
7. Isolated generation/build/test job boundary.
8. One minimal Java vertical-slice artifact, followed by independent Bedrock equivalent.
9. Target runtime validation and evidence capture.
10. Expand Zombie Invasion gameplay only after the minimal cross-edition slice passes.

This sequence is a proposal. It does not select the exact first gameplay loop or approve any feature IDs beyond the separately approved baseline.

## 9. Stop conditions

Copilot must stop without editing if:
- implementation authorization is absent;
- branch or repository identity differs from the task;
- unrelated dirty changes overlap the intended files;
- required specification files are missing or contradictory;
- an acceptance criterion cannot be implemented without a new product decision;
- a dependency requires an unapproved version or license change;
- the proposed change would invalidate existing data without an approved migration;
- a destructive operation appears necessary.

## 10. Current status

- Prompt-driven Codespaces workflow: specified in this draft.
- GitHub Copilot task prompts: to be prepared per approved task, not yet executed under this document.
- Design baseline: candidate / awaiting explicit approval.
- First implementation scope: not approved.
- Coding gate: CLOSED.
- No implementation, build, import or gameplay test is authorized or claimed by this document.
