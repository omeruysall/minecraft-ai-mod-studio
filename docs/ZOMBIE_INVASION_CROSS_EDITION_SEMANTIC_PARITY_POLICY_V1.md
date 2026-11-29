# Zombie Invasion — Cross-Edition Semantic Parity Acceptance Policy v1

**Status:** Proposed policy; not approved; no runtime evidence  
**Date:** 2026-11-29  
**Targets:** Java 26.3 + Fabric; Bedrock 26.60 + stable Script API 2.11.0  
**Machine-readable companion:** `schemas/zombie-invasion-cross-edition-semantic-parity-policy.v1.json`  
**Closure decision:** DEC-021

## 1. Decision boundary

Parity means equivalent authoritative gameplay outcomes for the same approved fixture. It does not mean identical source code, engine internals, pathfinding routes, UI layout, animation implementation or pixel output.

This policy is a recommendation for user review. It does not close DEC-021, approve any feature scope, or create a claim that either target has passed a test.

## 2. Five comparison classes

| Class | What is compared | Default rule |
|---|---|---|
| Exact authoritative | IDs, item counts, ammo, durability, health/damage, loot, POI discovery, backpack contents, persisted state | Exact equality after normalization |
| Bounded numeric | Continuous measurements where exact equality is not meaningful | No tolerance unless explicitly approved in a fixture |
| Temporal behavior | Zombie acquisition, navigation, attack cadence, spawn/despawn response | Same behavior assertions; explicit fixture deadline required |
| Presentation-only | HUD arrangement, menus, animation blending, audio implementation, prompts | May differ if no gameplay information/action is lost |
| Platform capability | Native input/container/UI alternatives | Alternative must preserve required gameplay outcomes; otherwise not parity-equivalent |

There is no implicit tolerance. An omitted tolerance means exact comparison or a blocked fixture where exact comparison is not technically meaningful.

## 3. Exact authoritative invariants

The following must match the fixture's expected result on both targets:

- Canonical item, weapon, zombie and POI IDs.
- Item quantities by canonical ID before and after each transaction.
- Magazine/reserve ammunition, durability, health and damage result.
- Loot table/recipe outputs and one-time reward count.
- Backpack capacity result, contents and transfer conservation.
- POI discovery/interaction state and persistence after save/reopen.
- Versioned state and migration result.
- Accepted/rejected action semantics and duplicate-action prevention.

A rejected action must not silently damage a target or consume a resource. A duplicate action ID must not apply a second mutation. Any unexplained item creation/loss, extra damage, ammunition mutation, durability mutation or repeated reward is a critical failure.

## 4. Temporal and AI comparison

Java and Bedrock may use different native navigation and behavior implementations. Do not compare raw waypoint sequences, native entity IDs or raw engine tick values.

Each AI fixture must instead define:
1. initial archetype, location, target and obstacle layout;
2. required behavior assertions (for example, reach a reachable target without crossing a solid wall);
3. explicit completion deadline or bounded observation window;
4. attack/target state and resulting damage;
5. spawn-cap, despawn and save/reload expectations.

The deadline is fixture-specific and must be selected from measured prototype behavior; this policy invents no timing number. If a fixture has no deadline, it is not executable and cannot pass.

## 5. Event normalization and ordering

Compare canonical event type, source/target identity, normalized payload, accepted/rejected result and causal ordering. Raw engine tick numbers, native runtime IDs and presentation-only animation events are normalized or excluded.

Compare the required causal partial order rather than requiring identical low-level event ordering. However, two gameplay mutations cannot be reordered if that changes the authoritative state. Duplicate mutation events are a critical failure even if the final snapshot happens to look correct.

## 6. Determinism

A fixed fixture seed and input sequence must produce that fixture's expected canonical result independently on each target. The two editions do not need identical PRNG internals. For cross-target exact outcomes, use fixture-pinned expected outputs or one explicitly specified deterministic selection algorithm. Unseeded, unreproducible random outcomes cannot pass deterministic fixtures.

## 7. Evidence required for a parity claim

Every parity result must include both independent target records:
- edition, exact Minecraft version and loader/API version;
- project revision and artifact SHA-256;
- fixture ID/version and seed;
- normalized initial and final state;
- normalized event trace and item/health deltas;
- world/state schema version;
- logs and failure diagnostics.

Missing fields or missing target evidence means BLOCKED, not PASS. A successful build or clean import is packaging evidence, not gameplay parity evidence.

## 8. Feature-specific fixture requirements

| Domain | Minimum normalized fixture data |
|---|---|
| Combat | Health/ammo/durability baseline, action ID, range/LOS/cooldown, expected damage/resource deltas, noise event count |
| Inventory/backpacks | Item counts by ID, source/destination capacity, transfer result, save/reopen result |
| Loot/crafting | Seed, recipe/loot revision, exact output, one-time grant identity |
| Zombies | Archetype ID, spawn context, target/obstacle fixture, behavior assertions, damage and persistence |
| Map/POIs | Stable POI ID, map revision/coordinates, discovery trigger, interaction and persistence |
| Persistence | Source/target schema versions, expected migrated state, interrupted/corrupt record behavior |

## 9. Fail-closed policy

- Missing evidence or normalized fields: BLOCKED.
- A required feature with no approved equivalent: NOT_PARITY_VERIFIED.
- Unapproved tolerance: zero tolerance.
- Unexplained resource/state mutation: FAIL_CRITICAL.
- Package build/import without gameplay evidence: cannot pass parity.
- One edition passing does not substitute for the other edition.

## 10. Approval and open points

The user must approve this comparison policy and any non-zero tolerance before it is used to close DEC-021. Numeric AI deadlines and any continuous-measurement tolerances remain fixture-specific and must be derived from prototypes, not invented in this document.

DEC-021 remains `design_resolution_required` until the policy is explicitly accepted and integrated into the approved manifest/test baseline. No parity fixture has been run and no feature is marked parity-verified.

## 11. Non-claims

This is a design policy only. No Java/Bedrock code, build, pack import, world launch, automated test, benchmark or parity run was performed.
