# Zombie Invasion — World Simulation Prototype Execution Protocol v1

**Document ID:** ZI-WORLD-SIM-TEST-001  
**Version:** 1.0  
**Date:** 2026-12-01  
**Status:** PROTOCOL PROPOSAL — NOT APPROVED, NOT EXECUTED  
**Parent design:** `docs/ZOMBIE_INVASION_WORLD_SIMULATION_OFFLINE_REGION_PROGRESSION_DESIGN_V1.md`  
**Machine-readable protocol:** `schemas/zombie-invasion-world-simulation-prototype-protocol.v1.json`

> This protocol defines future proof procedures. No test world, runner, source implementation, evidence bundle or runtime result is claimed to exist. All cases remain `not_run`.

## 1. Safety and execution preconditions

1. Execute only in disposable, isolated test worlds created from version-controlled fixtures. Never run destructive interruption/corruption tests against a user's real world.
2. Pin the exact Minecraft, loader/API, JDK/Gradle or Bedrock runtime, project revision, fixture revision and adapter revision before a run.
3. Experimental Bedrock APIs remain disabled. Any test that requires one is blocked and requires an approved alternative.
4. Use the same logical fixture intent on both editions; keep Java and Bedrock execution/evidence independent.
5. Capture initial state, action trace, final state, logs, crash reports, runtime metadata, deterministic seed, artifact hashes and evidence manifest.
6. Every retry is a new immutable attempt linked to the prior attempt.
7. Missing evidence, unknown runtime, incomplete final state, timeout or runner crash cannot be reported as passed.
8. A product crash after test execution begins is failed; unavailable licensed runtime or missing runner capability before execution is blocked.
9. Do not set arbitrary timing, capacity, entity or performance thresholds. DEC-018 and the relevant gameplay decisions must supply approved values.
10. No prototype result automatically approves the design, changes manifest scope or authorizes production implementation.

## 2. Result vocabulary

- `not_run`: no attempt exists.
- `passed`: all mandatory assertions and evidence-integrity checks pass.
- `failed`: a reproducible product invariant/assertion fails, or the product crashes during a valid run.
- `blocked`: the target runtime, licensed environment, stable API, persistence guarantee or required fixture is unavailable.
- `skipped`: only with an explicit approved not-applicable decision.

A gate passes only when all mandatory target-specific cases pass. If one target is blocked, cross-edition parity is blocked, not passed.

## 3. Common evidence envelope

Every attempt must include:
- run, suite, case and attempt IDs;
- target edition and exact runtime/loader/API versions;
- project, manifest, adapter, ruleset and fixture revisions;
- world/map/region IDs and deterministic seed lineage;
- logical start/end time and interval IDs;
- canonical initial and final state snapshots;
- ordered input/action/event trace;
- transaction and checkpoint references;
- logs, errors, crash reports and runner metadata;
- artifact SHA-256 values where artifacts exist;
- assertion results and explicit failure/blocked reasons.

Evidence is immutable. A later successful retry does not erase an earlier failure.

## 4. Test cases

### WS-01 — Logical World Clock persistence

**Purpose:** Prove monotonic logical time and save/reload behavior.

**Fixture:** Disposable world with a known clock cursor, calendar revision and one region.

**Procedure:**
1. Load the fixture and capture clock/calendar state.
2. Advance a fixture-defined logical interval.
3. Save and close normally.
4. Reopen the same world and read clock/calendar state.
5. Repeat with an interrupted write only after a safe fault-injection mechanism is available.

**Pass:** The committed cursor advances exactly once, never moves backward, calendar derivation matches the fixture, and evidence links the same world ID and checkpoint lineage.

**Fail:** Duplicate advancement, rollback, mixed calendar revision, or corrupted unrelated records.

**Blocked:** The target cannot expose reliable save/reopen or isolated fault injection.

### WS-02 — Day/night and calendar derivation parity

**Purpose:** Verify deterministic derivation from shared logical time.

**Fixture:** Approved calendar fixture with explicit boundary instants; numeric day length is not invented by this protocol.

**Procedure:** Evaluate just-before, exactly-at and just-after each fixture boundary on Java and Bedrock; serialize normalized day/night/calendar state.

**Pass:** Both targets produce the expected canonical phase and boundary behavior. Presentation differences are ignored only where the parity policy permits.

**Fail:** Off-by-one boundary, time-zone/wall-clock dependency, or divergent authoritative calendar state.

**Blocked:** Calendar parameters or boundary fixture have not been approved.

### WS-03 — Region unload/reload preservation

**Purpose:** Ensure unloading does not regenerate or reset the world.

**Fixture:** Region containing a player edit, depleted loot POI, stable landmark, claim and simulation cursor.

**Procedure:** Capture IDs and revisions; unload/leave region; reload/re-enter; compare state.

**Pass:** All stable IDs, edits, depletion, claim ownership and cursor remain consistent; no duplicate POI or loot appears.

**Fail:** Regeneration, identity substitution, resource reset or lost player edit.

**Blocked:** Target adapter cannot isolate region lifecycle or persistence observation.

### WS-04 — Interrupted catch-up idempotency

**Purpose:** Prove interval processing resumes exactly once.

**Fixture:** A disposable region with deterministic resource consumption, one NPC task completion and one queued horde movement.

**Procedure:** Start interval; inject interruption before commit; reopen and resume; repeat with interruption after commit marker; replay same interval ID.

**Pass:** Each committed mutation occurs once; uncommitted work is safely recomputed/discarded; committed work is not applied again; cursor advances only after commit.

**Fail:** Double movement, duplicate reward, repeated consumption, skipped committed event or partial transaction leakage.

**Blocked:** Target persistence cannot provide a safe, observable interruption point.

### WS-05 — Aggregate horde movement and materialization

**Purpose:** Verify population conservation and deterministic transition to a local encounter.

**Fixture:** Aggregate group on a known route with approved movement rules and a target region.

**Procedure:** Advance route intervals while unloaded; activate target region; materialize encounter; unload/reload and reconcile group.

**Pass:** Population is conserved except for explicit fixture-defined transitions; group has one location; actor mapping is stable; no duplicate encounter or loot.

**Fail:** Duplication, unexplained disappearance, invalid route movement, repeat materialization or duplicated drops.

**Blocked:** Route, group composition or encounter materialization rules are not approved/implemented.

### WS-06 — Unloaded NPC and settlement progression

**Purpose:** Validate named NPC identity and abstract settlement updates.

**Fixture:** Named NPC with schedule/task plus settlement aggregate with explicit starting stocks and needs.

**Procedure:** Advance intervals while region is unloaded; reactivate; inspect NPC, settlement and dialogue facts.

**Pass:** Named NPC retains identity; task/needs/stock transitions match fixture; abstract population does not mint individual inventory; dialogue references only committed state.

**Fail:** Fabricated dialogue fact, duplicated task reward, free stock, lost named NPC or impossible schedule transition.

**Blocked:** NPC/settlement rules or required target hooks are unavailable.

### WS-07 — Resource-cycle conservation

**Purpose:** Verify food, water, power, fuel and crop interval transitions.

**Fixture:** Small deterministic network with explicit capacities, inputs, losses and rates supplied by an approved fixture.

**Procedure:** Run a fixed number of intervals; inspect each input/output ledger; repeat after save/reload.

**Pass:** No negative stock or capacity overflow; every conversion/loss is explicit; power-dependent production requires committed power; no duplicate spoilage or harvest.

**Fail:** Resource creation, unexplained loss, duplicate output, invalid capacity or non-idempotent replay.

**Blocked:** Units, precision, rates or conversion rules are not approved.

### WS-08 — Bounded and resumable catch-up

**Purpose:** Ensure a long dormant backlog does not freeze the active region or silently skip work.

**Fixture:** Region with a deliberately large but bounded backlog and mixed critical/non-critical events.

**Procedure:** Reactivate region; observe scheduler slices, queue/cursor progress and active-world responsiveness; interrupt and resume.

**Pass:** Each slice stays within approved DEC-018 budgets; work is resumable; critical ordering is respected; region is not marked current early; no event is discarded.

**Fail:** Unbounded stall, dropped event, false-current cursor or starvation contrary to approved scheduler policy.

**Blocked:** Hardware baseline or performance budgets are undefined.

### WS-09 — Cross-edition semantic outcome comparison

**Purpose:** Compare canonical state and causal event outcomes.

**Fixture:** Same immutable input ledger, seed lineage, ruleset and expected state for both targets.

**Procedure:** Execute WS-03 through WS-07 fixture equivalents independently; normalize snapshots and event traces; compare under the approved semantic parity policy.

**Pass:** All exact-authoritative fields match; only explicitly approved bounded/presentation differences are tolerated; evidence exists independently for both targets.

**Fail:** Any unexplained inventory, population, time, ownership, loot, resource or event-causality divergence.

**Blocked:** Either target lacks evidence, parity policy is unapproved, or a required target runtime is unavailable.

### WS-10 — Offline elapsed-time policy and clock manipulation

**Purpose:** Prove the selected closed-game progression policy is not exploitable.

**Fixture:** A policy-specific test world with a saved cursor and controlled clock source.

**Procedure:** Test normal close/reopen, zero elapsed time, negative delta, large jump, device clock rollback/forward, repeated reopen and interrupted catch-up.

**Pass:** Behavior matches the explicitly approved policy; no unbounded advancement, duplicate production, spoilage, travel or horde movement.

**Fail:** Wall-clock manipulation grants unearned progress or violates the selected policy.

**Blocked:** No offline progression policy has been approved. This is the current expected status.

## 5. Gate aggregation

| Gate | Required cases | Release condition |
|---|---|---|
| Clock/calendar | WS-01, WS-02 | Both targets pass; calendar fixture approved |
| Region lifecycle | WS-03, WS-04 | Both targets pass with persistence evidence |
| Horde simulation | WS-05 | Population and encounter invariants pass |
| NPC/settlement | WS-06 | State and dialogue provenance pass |
| Resource simulation | WS-07 | Conservation and replay pass |
| Scheduler/performance | WS-08 | Approved hardware budgets pass |
| Cross-edition parity | WS-09 | Both target evidence sets pass |
| Offline policy | WS-10 | Explicit policy approved and tested |

A gate does not inherit a pass from another gate. A blocked case blocks its dependent gate.

## 6. Current status

- WS-01..WS-10: `not_run`.
- Java evidence: none.
- Bedrock evidence: none.
- Cross-edition parity: not proven.
- Performance budgets: unresolved under DEC-018.
- Offline progression policy: unresolved under DEC-024.
- Persistence proof: unresolved under DEC-016.
- Production code authorization: unchanged and false.
