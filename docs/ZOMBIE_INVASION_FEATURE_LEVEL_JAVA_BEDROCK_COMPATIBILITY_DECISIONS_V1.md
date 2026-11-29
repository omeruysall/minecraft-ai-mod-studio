# Zombie Invasion — Feature-Level Java/Bedrock Compatibility Decisions v1

**Status:** Technical decision register; not approved, implemented, built or runtime-tested  
**Date:** 2026-11-29  
**Targets:** Java Edition 26.3 + Fabric; Bedrock Edition 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Source:** `schemas/zombie-invasion-java-bedrock-feasibility.v1.json`  
**Machine-readable register:** `schemas/zombie-invasion-feature-platform-decisions.v1.json`

## 1. Purpose and decision rule

This document converts the 84-feature feasibility map into feature-level platform decisions. It does not certify runtime support. A documented API, format or established implementation pattern is only a candidate until the exact pinned target is built, loaded and exercised.

The shared gameplay contract remains authoritative for IDs, state transitions, balance, inventory conservation, damage, loot, POI state and persistence. Java and Bedrock adapters may use different native implementations and presentation, but parity means equivalent authoritative gameplay outcomes.

## 2. Decision vocabulary

| Status | Meaning |
|---|---|
| `supported_candidate` | A documented mechanism appears suitable. Runtime proof is still absent. |
| `alternative_required` | Do not assume identical UI/input. Use a supported platform-native alternative and verify that it preserves the required outcome. |
| `blocked_unverified` | A critical prototype is required before this feature can be frozen into the first-slice implementation scope. |
| `not_in_first_slice` | Tier B; deferred from the first playable slice. This is not a statement that the platform cannot support it. |

Every feature currently has `evidence_status: not_proven`. No parity result is verified.

## 3. Executive result

The source contains **84 candidate feature IDs**: **72 Tier A** and **12 Tier B**. Tier assignments remain proposals, not user approval.

| Target | Supported candidate | Alternative required | Blocked/unverified | Not in first slice |
|---|---:|---:|---:|---:|
| Java | 67 | 0 | 5 | 12 |
| Bedrock | 55 | 4 | 13 | 12 |

These are design classifications, not pass rates. There are zero runtime evidence records and zero verified parity features.

## 4. Feature-by-feature register

| Feature ID | Feature | Tier | Java decision | Bedrock decision | Risk |
|---|---|---:|---|---|---|
| BASE-001 | Edition selection: Java / Bedrock | A | supported_candidate | supported_candidate | Medium |
| BASE-002 | Minecraft version and supported version range | A | supported_candidate | supported_candidate | Medium |
| BASE-004 | Loader/platform selection: NeoForge, Forge, Fabric, Paper, Spigot, Bukkit, Bedrock Add-on, datapack-only, or vanilla | A | supported_candidate | supported_candidate | Medium |
| BASE-007 | Project namespace, identifiers, naming rules | A | supported_candidate | supported_candidate | Medium |
| BASE-008 | Configuration format, defaults, validation, migration | A | supported_candidate | supported_candidate | Medium |
| BASE-009 | Save compatibility, upgrades, downgrade policy | A | supported_candidate | supported_candidate | Medium |
| BASE-011 | Environment detection and unsupported-platform warnings | A | supported_candidate | supported_candidate | Medium |
| BASE-012 | Licensing, attribution, third-party asset register | A | supported_candidate | supported_candidate | Medium |
| PLY-001 | Player attributes and attribute modifiers | A | supported_candidate | supported_candidate | Medium |
| PLY-002 | Health, absorption, regeneration, damage resistance | A | supported_candidate | supported_candidate | Medium |
| PLY-003 | Stamina/energy and recovery | A | supported_candidate | supported_candidate | Medium |
| ITEM-001 | Item registry, identifiers, rarity, stack limits | A | supported_candidate | blocked_unverified | High |
| ITEM-003 | Food, drinks, consumables, medicine | A | supported_candidate | blocked_unverified | High |
| ITEM-005 | Weapons and ammunition | A | supported_candidate | blocked_unverified | High |
| ITEM-007 | Backpacks, containers, storage items | A | supported_candidate | blocked_unverified | High |
| ITEM-009 | Durability, repair, degradation, quality | A | supported_candidate | blocked_unverified | High |
| ITEM-016 | Item/block model, texture, sound, localization references | A | supported_candidate | blocked_unverified | High |
| CRAFT-001 | Crafting recipes and recipe categories | A | supported_candidate | blocked_unverified | High |
| CRAFT-010 | Loot tables, drops, rewards, weighted outcomes | A | supported_candidate | blocked_unverified | High |
| ENT-001 | Custom entity registration and attributes | A | supported_candidate | supported_candidate | Medium |
| ENT-003 | Hostile mobs and enemy archetypes | A | supported_candidate | supported_candidate | Medium |
| ENT-006 | Entity health, armor, damage, resistances | A | supported_candidate | supported_candidate | Medium |
| ENT-007 | Navigation, pathfinding, obstacle handling | A | supported_candidate | supported_candidate | Medium |
| ENT-008 | Target selection, threat, aggro, retreat | A | supported_candidate | supported_candidate | Medium |
| ENT-012 | Spawning rules, caps, density, despawning | A | supported_candidate | supported_candidate | Medium |
| ENT-016 | Entity animation, sounds, particles, hitboxes | A | supported_candidate | supported_candidate | Medium |
| ENT-017 | Persistence, chunk unload/reload, entity data | A | supported_candidate | supported_candidate | Medium |
| COM-001 | Damage types and damage calculation | A | blocked_unverified | blocked_unverified | Critical |
| COM-002 | Melee weapons, reach, attack speed, combos | A | blocked_unverified | blocked_unverified | Critical |
| COM-003 | Ranged weapons, projectiles, trajectory | A | blocked_unverified | blocked_unverified | Critical |
| COM-004 | Firearms, ammunition, reload, recoil (if in scope) | A | blocked_unverified | blocked_unverified | Critical |
| COM-010 | Combat feedback, indicators, logs | A | blocked_unverified | blocked_unverified | Critical |
| WORLD-012 | World border, safe zones, protected areas | A | supported_candidate | supported_candidate | Medium |
| WORLD-013 | Prepared map integration and spawn placement | A | supported_candidate | supported_candidate | Medium |
| STRUCT-001 | Structure templates and placement rules | A | supported_candidate | supported_candidate | High |
| STRUCT-003 | Houses, shops, workshops, public buildings | A | supported_candidate | supported_candidate | High |
| STRUCT-008 | Loot, spawners, traps, secrets | A | supported_candidate | supported_candidate | High |
| STRUCT-010 | POI discovery, map markers, exploration rewards | A | supported_candidate | supported_candidate | High |
| UI-001 | HUD layout and information hierarchy | A | supported_candidate | alternative_required | High |
| UI-002 | Menus, screens, tabs, navigation | A | supported_candidate | alternative_required | High |
| UI-003 | Inventory and container interfaces | A | supported_candidate | alternative_required | High |
| UI-008 | Tooltips, prompts, contextual help | A | supported_candidate | alternative_required | High |
| ASSET-001 | Art direction and visual style guide | A | supported_candidate | supported_candidate | Medium |
| ASSET-002 | Item and block textures/models | A | supported_candidate | supported_candidate | Medium |
| ASSET-003 | Entity models, rigs, animations | A | supported_candidate | supported_candidate | Medium |
| ASSET-005 | GUI textures, icons, fonts | A | supported_candidate | supported_candidate | Medium |
| ASSET-008 | Item, block, entity, weapon, vehicle sounds | A | supported_candidate | supported_candidate | Medium |
| ASSET-011 | Asset attribution, formats, optimization | A | supported_candidate | supported_candidate | Medium |
| ASSET-012 | Resource-pack compatibility and fallback | A | supported_candidate | supported_candidate | Medium |
| QA-001 | Schema and manifest validation | A | supported_candidate | supported_candidate | Medium |
| QA-002 | Identifier, registry, and reference validation | A | supported_candidate | supported_candidate | Medium |
| QA-003 | Dependency graph and cycle detection | A | supported_candidate | supported_candidate | Medium |
| QA-004 | Version and loader compatibility checks | A | supported_candidate | supported_candidate | Medium |
| QA-005 | Static analysis and code quality | A | supported_candidate | supported_candidate | Medium |
| QA-006 | Unit tests for isolated logic | A | supported_candidate | supported_candidate | Medium |
| QA-007 | Integration tests across components | A | supported_candidate | supported_candidate | Medium |
| QA-008 | Build tests for each deliverable | A | supported_candidate | supported_candidate | Medium |
| QA-010 | World creation/load test | A | supported_candidate | supported_candidate | Medium |
| QA-011 | In-game feature acceptance tests | A | supported_candidate | supported_candidate | Medium |
| QA-013 | Save/reload and migration tests | A | supported_candidate | supported_candidate | Medium |
| QA-017 | Test evidence, logs, reproducibility | A | supported_candidate | supported_candidate | Medium |
| QA-018 | Known limitations and untested areas register | A | supported_candidate | supported_candidate | Medium |
| SHIP-001 | Source project folder structure | A | supported_candidate | supported_candidate | Medium |
| SHIP-002 | Reproducible build configuration | A | supported_candidate | supported_candidate | Medium |
| SHIP-003 | Mod JAR / plugin JAR / add-on package | A | supported_candidate | supported_candidate | Medium |
| SHIP-004 | Datapack and resource-pack exports | A | supported_candidate | supported_candidate | Medium |
| SHIP-005 | World/map export and required metadata | A | supported_candidate | supported_candidate | Medium |
| SHIP-006 | Dependency and installation instructions | A | supported_candidate | supported_candidate | Medium |
| SHIP-008 | ZIP bundle with editable sources | A | supported_candidate | supported_candidate | Medium |
| SHIP-010 | Checksums and artifact manifest | A | supported_candidate | supported_candidate | Medium |
| SHIP-011 | Clean-install verification | A | supported_candidate | supported_candidate | Medium |
| SHIP-012 | Final playable acceptance checklist | A | supported_candidate | supported_candidate | Medium |
| PLY-004 | Hunger, thirst, temperature, fatigue, hygiene (optional survival modules) | B | not_in_first_slice | not_in_first_slice | Medium |
| CRAFT-004 | Custom workstations and interfaces | B | not_in_first_slice | not_in_first_slice | High |
| ENT-011 | Day/night, weather, biome, and event reactions | B | not_in_first_slice | not_in_first_slice | Medium |
| COM-011 | Loot, death drops, durability and repair rules | B | not_in_first_slice | not_in_first_slice | Critical |
| COM-012 | Balance configuration and difficulty scaling | B | not_in_first_slice | not_in_first_slice | Critical |
| WORLD-010 | Day/night cycle and time rules | B | not_in_first_slice | not_in_first_slice | Medium |
| UI-004 | Crafting, machine, vehicle interfaces | B | not_in_first_slice | not_in_first_slice | High |
| UI-006 | Settings and configuration screens | B | not_in_first_slice | not_in_first_slice | High |
| UI-012 | Localization and language fallback | B | not_in_first_slice | not_in_first_slice | High |
| QA-014 | Performance profiling and memory tests | B | not_in_first_slice | not_in_first_slice | Medium |
| QA-015 | Crash, exploit, duplication, and abuse tests | B | not_in_first_slice | not_in_first_slice | Medium |
| SHIP-009 | Versioning, changelog, release notes | B | not_in_first_slice | not_in_first_slice | Medium |

The JSON register carries, for every row, the exact source requirement ID, acceptance-criteria IDs, test-case IDs, primary specification, platform mechanism, proof requirement, unresolved risk and evidence state. Do not infer that a blank dependency list means no dependencies; the master dependency map remains authoritative and feature-level edges require a separate reviewed mapping.

## 5. Critical platform decisions

### 5.1 Backpacks and inventory — ITEM-007, UI-003

**Java candidate:** dedicated server-backed container/menu with item metadata and atomic transfer rules.  
**Bedrock decision:** blocked pending prototype. Stable server-ui forms and native container behavior must be tested; a Java-style custom slot grid must not be assumed.

Required invariants:
- No nested backpacks and no recursive container graphs.
- No item creation/loss on partial transfer, close, disconnect or save failure.
- Storage identity must remain attached to the correct backpack instance.
- Capacity and slot limits are explicit and validated server-side.
- Backpack contents survive save/reopen and migration.

Prototype proof: insert, retrieve, swap, split/merge, full-container rejection, duplicate request, disconnect during transfer, save/reopen and two-backpack identity isolation. Run independently on both editions.

### 5.2 Firearms and combat — COM-001/002/003/004/010

Both editions remain blocked/unverified for the required combat contract until the target-specific prototype passes. Java has a plausible server-authoritative item/projectile path. Bedrock can use supported custom item events/projectile patterns and stable server-side damage, but arbitrary aim/recoil/camera behavior and first-person animation parity are not assumed.

Required invariants:
- Validate actor, held weapon, range, line of sight, target, cooldown and ammo on the authoritative side.
- Invalid or duplicate shot requests do not consume ammo or durability.
- One accepted shot produces one damage result and one noise event.
- Reload reserves/consumes ammunition atomically.
- Melee reach, firearm trajectory and hit validation are explicit contract values.

Prototype proof: melee range, projectile direction, target behind obstruction, out-of-range rejection, cooldown, duplicate request, magazine/reserve conservation, reload interruption, durability and sound-attraction event. Bedrock aim-input limitations must be recorded, not concealed by an unapproved approximation.

### 5.3 Zombie entities and AI — ENT-001/003/006/007/008/012/016/017

Both editions are supported candidates, not proven. Use native navigation and behavior systems as the default. The encounter director controls spawn timing, location, archetype and pressure; it must not perform unbounded per-tick pathfinding for every zombie.

Proof must cover Walker, Runner and Brute independently: spawn, health/damage, obstacle navigation, door/wall behavior, target selection, sound attraction, attack cooldown, despawn, chunk unload/reload and active-entity caps. Different native AI tuning is permitted only if the normalized behavior contract passes.

### 5.4 HUD, menus and prompts — UI-001/002/003/008

Java custom HUD/menu/container surfaces are a supported candidate with normal client/server synchronization constraints. Bedrock is marked **alternative_required**: stable forms and native actionbar/title/chat/scoreboard surfaces are the baseline. A free-form Java-like HUD, custom inventory grid or identical interaction timing is not a safe assumption.

The cross-edition acceptance target is information and task equivalence, not pixel-identical presentation. Bedrock must still expose critical health/survival information, context prompts and accessible inventory/station interactions.

### 5.5 Crafting and loot — CRAFT-001/010

Java data-driven recipes/loot are a supported candidate. Bedrock recipes and loot definitions are plausible, but custom workstation behavior and UI require a stable-API prototype. The vanilla Crafting Table remains the initial crafting stage; specialist benches are additive progression, not a replacement.

Proof: deterministic fixture seed, valid and invalid recipe inputs, exact ingredient consumption, output count, loot-point one-time award, empty feedback, save/reopen and no duplicate reward.

### 5.6 World and landmarks — WORLD-012/013, STRUCT-001/003/008/010

Both editions are supported candidates for bounded Overworld/map and structure integration. Custom map UI is not guaranteed on Bedrock; stable POI state plus signs/markers or native UI may be used as an alternative.

First-slice map must include functional Safehouse, Market, Hospital and Police Station, plus validated attack lanes. A building is not functional merely because its shell exists: each required landmark needs an accessible route, stable POI ID, meaningful interaction/loot, feedback and reset behavior.

Proof: clean world creation/load, spawn/safe-zone validation, landmark interaction, one-time POI discovery, loot persistence, map reset and save/reopen.

### 5.7 Assets and 3D weapons — ASSET-001/002/003/005/008/011/012

Both asset pipelines are candidates: Java model/renderer/animation resources versus Bedrock resource-pack geometry, attachables, animation/render controllers and sounds. Asset formats are not interchangeable. The required 3D weapon appearance must be checked in first-person/third-person or the closest supported Bedrock presentation; do not claim animation parity from a static icon or inventory texture.

Proof: clean import, render every required weapon and zombie archetype, check hand attachment/scale/UVs, animation transitions, sound playback, localization and missing-asset fallback.

### 5.8 Persistence, QA and packaging — BASE-008/009, ENT-017, QA-*, SHIP-*

The shared persistence schema and migration rules must be implemented independently behind each adapter. Java saved data/attachments and Bedrock dynamic properties have different limits and lifecycle behavior. Large structured Bedrock records require explicit serialization and size accounting.

QA candidate mechanisms are not test results. Bedrock runtime automation/harness availability and Java GameTest integration against the exact pinned toolchain remain validation items. JAR creation or .mcaddon export alone is not a successful release gate; clean install/import and playable load are required.

## 6. Required prototype order and stop conditions

1. **P-01 zombie entity/AI:** prove native navigation and normalized archetype behavior.
2. **P-04 recipe/loot:** prove deterministic crafting and one-time loot.
3. **P-05 persistence/POI:** prove save/reopen and migration without state loss.
4. **P-02 combat/firearms:** prove input, hit validation, ammo and noise on both editions.
5. **P-03 backpack:** prove storage UI and item conservation on both editions.
6. **P-06 HUD/prompts:** agree and prove the Bedrock native-surface alternative.
7. **P-08 map/landmarks:** prove the three service buildings are functional on both editions.
8. **P-07 packaging/import:** prove clean target installation and launch.

A critical failure blocks that gate. A workaround that changes gameplay semantics requires a design revision and explicit approval; it cannot silently be labeled parity.

## 7. Scope and approval boundaries

- Tier A/Tier B assignments remain proposed and unapproved.
- This register does not approve the manifest, feature scope, numeric balance or implementation.
- Tier B hunger/thirst/temperature/fatigue, specialist stations, day/night, expanded UI, performance/security and release notes remain outside the first-playable scope unless separately approved.
- User-level requirements such as broad weapons, vehicles, seasons, thirst, construction and NPC systems remain in the overall project design; they are not removed by this first-slice technical assessment.
- No source code, JAR, behavior pack, resource pack, world, build, clean import, in-game run or runtime evidence is produced by this document.

## 8. Open technical decisions

1. Exact Gradle wrapper/Loom combination for Java 26.3.
2. Bedrock stable-API backpack storage and user interaction model.
3. Bedrock firearm aim/trajectory/recoil contract and acceptable input fallback.
4. Bedrock UI fallback for critical HUD, station and inventory interactions.
5. Exact Bedrock pack format/dependency declarations and clean-import test profile.
6. Bedrock licensed/automatable runtime and in-world test harness.
7. Java GameTest compatibility with the exact pinned loader/toolchain.
8. Persistence record size limits, migration rollback and corruption recovery on both editions.
9. Hardware profiles and performance budgets; no numeric budget is assumed without a named device baseline.

## 9. Next gate

Before source implementation, create and review the exact prototype fixtures and expected normalized states for P-01 through P-08, resolve toolchain pinning, and update the manifest only after the feature scope and platform fallbacks are explicitly approved. The implementation entry gate remains closed.


## 11. Bedrock 26.60 stable API constraints

See `docs/ZOMBIE_INVASION_BEDROCK_STABLE_API_CONSTRAINT_AUDIT_V1.md` and the per-feature `bedrock.platform_constraints` fields in the machine-readable register. Beta `playerItemAttackEntity` and `BlockRecipeProcessingComponent` are excluded. Experimental entity storage, container-title and collision-box syntax are excluded. Entity/AI JSON validation is a load-blocking requirement under 26.60. Stable WorldClock APIs are a future candidate only; the Tier B day/night scope is not approved by this audit.

Bedrock backpack and combat input remain blocked/unverified. Stable native UI alternatives must pass usability and gameplay-invariant tests. No target runtime evidence or parity proof exists.
