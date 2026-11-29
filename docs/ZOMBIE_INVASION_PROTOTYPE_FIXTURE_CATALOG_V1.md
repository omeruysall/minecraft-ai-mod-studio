# Zombie Invasion — Prototype Fixture Catalog v1

**Status:** Fixture design; not approved or executed  
**Date:** 2026-11-29  
**Source test plan:** `schemas/zombie-invasion-prototype-test-plan.v1.json`  
**Machine-readable catalog:** `schemas/zombie-invasion-prototype-fixtures.v1.json`

## 1. Purpose

The existing 62-case prototype plan defines what must be tested. This catalog supplies isolated fixture profiles, stable fixture identifiers, deterministic seed assignments and explicit unresolved parameters so the future runner can prepare repeatable test environments.

It does not create test worlds, source code, packs or runtime evidence. It does not change any case status. All 62 cases remain `not_run`; the nominal execution count is 124 (62 cases independently on Java and Bedrock).

## 2. Global fixture rules

- Each test receives an isolated copy of its fixture; no test mutates a production or user save.
- Every case executes separately on Java 26.3 + Fabric and Bedrock 26.60 + stable Script API 2.11.0.
- The seed is a harness input, not an approved gameplay balance value.
- The test adapter requests actions and observes authoritative game state. It cannot write the expected final state directly.
- Every run records initial/final normalized state, exact runtime/toolchain, project and manifest revisions, fixture/seed, artifact SHA-256, logs and immutable attempt identity.
- A case is blocked if its expected result depends on a value that has not been defined or if its required stable API capability is unavailable.
- Cleanup restores a fixture snapshot; it does not erase evidence.
- Java passing does not imply Bedrock passing. Parity requires both evidence records and normalized comparison.

## 3. Gate fixture profiles

| Gate | Fixture profile | Unresolved parameters |
|---|---|---|
| P-01 | fixture.zombie.walker.baseline.v1 | 2 | Walker numeric health/damage/speed values are not approved; Model/hitbox tolerance and navigation watchdog thresholds require named test profile |
| P-02 | fixture.combat.baseline.v1 | 3 | Canonical weapon damage, reach, cooldown, trajectory, noise radius and durability costs remain unresolved; P02-02 baseline magazine 5 and reserve 20; after one accepted shot magazine 4 and reserve 20; P02-04 is a separate reload fixture: initial values must be set so completion yields magazine 5 and reserve 4; do not infer this initial state from P02-02 |
| P-03 | fixture.inventory.backpack.baseline.v1 | 4 | C is the approved backpack capacity parameter; exact slot count is not approved; Nested backpack policy: reject backpacks inside backpack storage; P03-02 fixed conservation example: source stack 64; transfer 54; source remainder 10; destination 54; Death/drop policy and corrupt-record recovery implementation remain unresolved |
| P-04 | fixture.crafting.loot.baseline.v1 | 2 | Mod recipe ingredients/output and loot table weights are not approved; A fixed seed is required, but canonical seed and final loot table must be locked before expected exact item results are authored |
| P-05 | fixture.persistence.poi.baseline.v1 | 2 | Canonical POI coordinates are not frozen; Player custom-state numeric bounds and migration source versions require contract lock |
| P-06 | fixture.ui.authority.baseline.v1 | 2 | Final HUD fields, stale-value tolerance, typography and accessibility thresholds need approval; Bedrock interaction surface is native forms/actionbar/title/chat/scoreboard unless a stable alternative is proven |
| P-07 | fixture.packaging.clean-install.v1 | 2 | Exact Gradle wrapper/Loom/JDK patch remains unresolved; Bedrock pack format/minimum engine version and clean-import automation profile remain unresolved |
| P-08 | fixture.map.landmarks.baseline.v1 | 2 | Final coordinates, map bounds, route dimensions and attack-lane geometry are not frozen; Landmark loot contents and medical interaction outputs require final approved balance |

## 4. Important concrete baselines already present in the test plan

### Combat

- P02-02: starting magazine 5, reserve ammunition 20; after one accepted shot, magazine 4 and reserve 20; exactly one accepted shot, damage result, `weapon_fired` and `noise_emitted` event.
- P02-04 is a separate reload scenario whose completed state is magazine 5 and reserve 4. Its initial magazine/reserve state must be explicitly set by the test fixture; it must not be inferred from P02-02.
- P02-05 replays the same action ID and must not cause a second damage or ammunition mutation.
- Weapon damage, cooldown, reach, trajectory, noise radius and durability costs remain unresolved gameplay values. The harness must not invent them.

### Backpack and inventory

- P03-02 uses a 64-item source stack, transfers 54, leaves 10 at source and 54 at destination; total remains 64.
- P03-01 uses symbolic capacity `C`: exactly C accepted, C+1 rejected or retained by the source/player; the final numeric capacity is not approved.
- Nested backpack insertion is rejected.
- Full destination, concurrent transfer, disconnect, save/reload and corruption recovery must not duplicate or lose items.

### Crafting and loot

- Vanilla Crafting Table behavior is a regression baseline and must remain functional.
- Mod recipe ingredients/output and loot weights are not yet fixed. A seed alone does not make an undefined loot table testable.
- One-time loot awards must remain depleted after reopen; failed grants must not mark a container as looted.

### Persistence and landmarks

- Canonical POI IDs are `zombie_invasion:market`, `zombie_invasion:hospital` and `zombie_invasion:police_station`; coordinates and map bounds remain to be frozen.
- Discovery and depleted-loot state must survive world restart.
- Corrupt records are isolated/diagnosed; they must not reset unrelated world data.

## 5. Execution readiness by gate

| Gate | Fixture preparation | Main execution blocker |
|---|---|---|
| P-01 | Walker test lane and controlled target | Numeric zombie tuning, hitbox tolerance, watchdog thresholds |
| P-02 | Combat arena and per-case inventory snapshots | Weapon values and Bedrock aim/input/recoil prototype |
| P-03 | Two backpack instances and atomic inventory snapshots | Exact capacity and Bedrock storage UX prototype |
| P-04 | Vanilla table, one mod recipe, stable loot container | Recipe and loot definitions not frozen |
| P-05 | Versioned player/world records and three POIs | POI coordinates and migration source versions |
| P-06 | Authoritative state source and touch/gamepad profile | HUD fields and accessibility thresholds |
| P-07 | Clean Java/Bedrock target profiles | Gradle/Loom pin, Bedrock pack metadata and runtime harness |
| P-08 | Compact town fixture and functional building IDs | Map geometry, loot and medical interaction values |

## 6. Readiness interpretation

A fixture profile can be structurally defined while still being unready to execute. The machine-readable record therefore separates:
- `fixture_state`: currently `definition_pending_exact_values`;
- source test status: remains `not_run`;
- runtime evidence: zero;
- parity: zero verified.

Do not mark a case passed merely because the fixture file parses or a package can be created. The target game must execute the scenario and produce valid evidence.

## 7. Next closure work

1. Lock only the minimum numeric values needed by P-01 through P-03, without accidentally approving the entire long-term balance table.
2. Define one concrete recipe and one deterministic loot table for P-04.
3. Freeze the three POI IDs and coordinates for the compact map fixture.
4. Resolve Bedrock backpack and combat input alternatives with actual stable-API prototypes.
5. Pin Java/Bedrock build profiles and a licensed, automatable Bedrock runtime before scheduling P-07.
6. Validate this catalog formally and generate runner fixtures only after the implementation gate is approved.
