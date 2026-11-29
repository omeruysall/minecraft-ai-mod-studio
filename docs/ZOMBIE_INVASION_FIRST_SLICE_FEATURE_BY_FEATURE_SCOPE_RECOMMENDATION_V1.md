# Zombie Invasion — Feature-by-Feature First-Slice Scope Recommendation v1

**Status:** Decision-ready recommendation; not approved  
**Date:** 2026-11-29  
**Canonical candidate set:** 84 IDs (Tier A 72 / Tier B 12)  
**Manifest:** revision 1; digest `99d8165b07479f502c770d863a6bca89bd667544e5088fc199475a03f11fedf6`; `not_approved`

## 1. Purpose and decision boundary

This document performs a feature-by-feature scope pass over all 84 existing candidate IDs and cross-references the 25 proposed external dependency edges, target-specific feasibility decisions, and the 62 prototype test cases. It does not alter the canonical candidate set, tier assignments, feature catalog, or manifest. All recommendations remain unapproved.

Tier A is a candidate for retention in the compact first playable slice, not proof that the feature is essential, feasible, or ready. Tier B is deferred from the first playable milestone but remains in the long-term project. No feature is promoted from Tier B by this review.

## 2. Current evidence

| Measure | Current state |
|---|---:|
| Candidate feature IDs | 84 |
| Tier A / Tier B | 72 / 12 |
| Incoming external dependency edges reviewed | 25 |
| Dependency dispositions approved | 0 |
| Prototype gates / cases | 8 / 62 |
| Prototype cases executed | 0 |
| Java / Bedrock runtime evidence | 0 / 0 |
| Parity-verified features | 0 |

## 3. Recommended scope rules

- Keep the first playable centered on the compact authored abandoned town, safehouse, Market, Hospital, Police Station, Walker/Runner/Brute, melee/firearms, finite ammunition, durability, basic inventory/backpack and the minimum required survival/crafting loop.
- Keep specialist workstations, general city generation, broad material/refining chains, vehicles, survivor dialogue, skill scaling and advanced systems out unless a separately approved requirement makes one indispensable to the vertical slice.
- Retain QA, dependency analysis, static analysis, build orchestration and evidence management as Studio pipeline responsibilities where the dependency review assigns them there; do not turn Studio infrastructure into player-facing mod systems.
- For every candidate feature, require target-specific proof. A documented mechanism is not runtime evidence; Java and Bedrock must be proven independently.
- If a Tier A feature is blocked on Bedrock stable APIs, it remains a blocker until a stable alternative is demonstrated and approved. Do not silently substitute beta/experimental APIs.

## 4. Feature-by-feature recommendation

Every row includes the original tier, recommendation, relevant external prerequisite edges, platform proof status, acceptance/test traceability and the current unresolved decisions. The machine-readable file is canonical for structured review.

| Feature ID | Feature | Tier | Recommendation | Java | Bedrock | Prototype cases |
|---|---|---:|---|---|---|---|
| `BASE-001` | Edition selection: Java / Bedrock | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `BASE-002` | Minecraft version and supported version range | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-01, P-07:P07-07 |
| `BASE-004` | Loader/platform selection: NeoForge, Forge, Fabric, Paper, Spigot, Bukkit, Bedrock Add-on, datapack-only, or vanilla | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-01 |
| `BASE-007` | Project namespace, identifiers, naming rules | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `BASE-008` | Configuration format, defaults, validation, migration | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-05:P05-06, P-07:P07-02 |
| `BASE-009` | Save compatibility, upgrades, downgrade policy | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-03:P03-08, P-05:P05-05, P-05:P05-06, P-05:P05-07, P-08:P08-05 |
| `BASE-011` | Environment detection and unsupported-platform warnings | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-02, P-07:P07-07 |
| `BASE-012` | Licensing, attribution, third-party asset register | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `PLY-001` | Player attributes and attribute modifiers | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-05:P05-01, P-06:P06-01, P-06:P06-04 |
| `PLY-002` | Health, absorption, regeneration, damage resistance | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `PLY-003` | Stamina/energy and recovery | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-05:P05-01, P-06:P06-01 |
| `ITEM-001` | Item registry, identifiers, rarity, stack limits | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | P-03:P03-02, P-04:P04-02 |
| `ITEM-003` | Food, drinks, consumables, medicine | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | — |
| `ITEM-005` | Weapons and ammunition | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | P-02:P02-02, P-02:P02-03 |
| `ITEM-007` | Backpacks, containers, storage items | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | P-03:P03-01, P-03:P03-02, P-03:P03-03, P-03:P03-04, P-03:P03-05, P-03:P03-06, P-03:P03-07, P-03:P03-09 |
| `ITEM-009` | Durability, repair, degradation, quality | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | P-02:P02-08 |
| `ITEM-016` | Item/block model, texture, sound, localization references | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | — |
| `CRAFT-001` | Crafting recipes and recipe categories | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | P-04:P04-01, P-04:P04-02, P-04:P04-03, P-04:P04-07 |
| `CRAFT-010` | Loot tables, drops, rewards, weighted outcomes | A | retain_tier_a_candidate | supported_candidate | blocked_unverified | P-04:P04-04, P-04:P04-05, P-04:P04-06, P-04:P04-07 |
| `ENT-001` | Custom entity registration and attributes | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-01 |
| `ENT-003` | Hostile mobs and enemy archetypes | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-01 |
| `ENT-006` | Entity health, armor, damage, resistances | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-06 |
| `ENT-007` | Navigation, pathfinding, obstacle handling | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-04 |
| `ENT-008` | Target selection, threat, aggro, retreat | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-05, P-02:P02-07 |
| `ENT-012` | Spawning rules, caps, density, despawning | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-07 |
| `ENT-016` | Entity animation, sounds, particles, hitboxes | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-02, P-01:P01-03 |
| `ENT-017` | Persistence, chunk unload/reload, entity data | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-01:P01-08, P-03:P03-05, P-03:P03-06, P-05:P05-05 |
| `COM-001` | Damage types and damage calculation | A | retain_tier_a_candidate | blocked_unverified | blocked_unverified | P-02:P02-01, P-02:P02-05, P-02:P02-06, P-02:P02-09 |
| `COM-002` | Melee weapons, reach, attack speed, combos | A | retain_tier_a_candidate | blocked_unverified | blocked_unverified | P-02:P02-01, P-02:P02-10 |
| `COM-003` | Ranged weapons, projectiles, trajectory | A | retain_tier_a_candidate | blocked_unverified | blocked_unverified | P-02:P02-02, P-02:P02-06 |
| `COM-004` | Firearms, ammunition, reload, recoil (if in scope) | A | retain_tier_a_candidate | blocked_unverified | blocked_unverified | P-02:P02-02, P-02:P02-03, P-02:P02-04, P-02:P02-05, P-02:P02-10 |
| `COM-010` | Combat feedback, indicators, logs | A | retain_tier_a_candidate | blocked_unverified | blocked_unverified | P-02:P02-07 |
| `WORLD-012` | World border, safe zones, protected areas | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-08:P08-01 |
| `WORLD-013` | Prepared map integration and spawn placement | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-05:P05-04, P-08:P08-01, P-08:P08-07 |
| `STRUCT-001` | Structure templates and placement rules | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-08:P08-05, P-08:P08-06, P-08:P08-07 |
| `STRUCT-003` | Houses, shops, workshops, public buildings | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-08:P08-02, P-08:P08-03, P-08:P08-04, P-08:P08-06, P-08:P08-07 |
| `STRUCT-008` | Loot, spawners, traps, secrets | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-04:P04-06, P-08:P08-02, P-08:P08-03, P-08:P08-04, P-08:P08-08 |
| `STRUCT-010` | POI discovery, map markers, exploration rewards | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-05:P05-02, P-05:P05-03, P-05:P05-04, P-06:P06-02, P-08:P08-02, P-08:P08-03, P-08:P08-04, P-08:P08-05, P-08:P08-08 |
| `UI-001` | HUD layout and information hierarchy | A | retain_tier_a_candidate | supported_candidate | alternative_required | P-06:P06-01, P-06:P06-03, P-06:P06-04, P-06:P06-05 |
| `UI-002` | Menus, screens, tabs, navigation | A | retain_tier_a_candidate | supported_candidate | alternative_required | P-03:P03-09, P-06:P06-03 |
| `UI-003` | Inventory and container interfaces | A | retain_tier_a_candidate | supported_candidate | alternative_required | P-03:P03-01, P-03:P03-02, P-03:P03-03, P-03:P03-09 |
| `UI-008` | Tooltips, prompts, contextual help | A | retain_tier_a_candidate | supported_candidate | alternative_required | P-06:P06-02 |
| `ASSET-001` | Art direction and visual style guide | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `ASSET-002` | Item and block textures/models | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `ASSET-003` | Entity models, rigs, animations | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `ASSET-005` | GUI textures, icons, fonts | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-06:P06-05 |
| `ASSET-008` | Item, block, entity, weapon, vehicle sounds | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `ASSET-011` | Asset attribution, formats, optimization | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `ASSET-012` | Resource-pack compatibility and fallback | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-001` | Schema and manifest validation | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-02 |
| `QA-002` | Identifier, registry, and reference validation | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-003` | Dependency graph and cycle detection | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-004` | Version and loader compatibility checks | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-02, P-07:P07-07 |
| `QA-005` | Static analysis and code quality | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-006` | Unit tests for isolated logic | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-007` | Integration tests across components | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-008` | Build tests for each deliverable | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-06 |
| `QA-010` | World creation/load test | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-011` | In-game feature acceptance tests | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-013` | Save/reload and migration tests | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-03:P03-06, P-03:P03-08, P-05:P05-06, P-05:P05-07, P-08:P08-08 |
| `QA-017` | Test evidence, logs, reproducibility | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `QA-018` | Known limitations and untested areas register | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `SHIP-001` | Source project folder structure | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `SHIP-002` | Reproducible build configuration | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-01, P-07:P07-06 |
| `SHIP-003` | Mod JAR / plugin JAR / add-on package | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-01, P-07:P07-02, P-07:P07-03, P-07:P07-04 |
| `SHIP-004` | Datapack and resource-pack exports | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-04 |
| `SHIP-005` | World/map export and required metadata | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-04 |
| `SHIP-006` | Dependency and installation instructions | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-03, P-07:P07-08 |
| `SHIP-008` | ZIP bundle with editable sources | A | retain_tier_a_candidate | supported_candidate | supported_candidate | — |
| `SHIP-010` | Checksums and artifact manifest | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-05 |
| `SHIP-011` | Clean-install verification | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-03, P-07:P07-04 |
| `SHIP-012` | Final playable acceptance checklist | A | retain_tier_a_candidate | supported_candidate | supported_candidate | P-07:P07-08 |
| `PLY-004` | Hunger, thirst, temperature, fatigue, hygiene (optional survival modules) | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `CRAFT-004` | Custom workstations and interfaces | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `ENT-011` | Day/night, weather, biome, and event reactions | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `COM-011` | Loot, death drops, durability and repair rules | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `COM-012` | Balance configuration and difficulty scaling | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `WORLD-010` | Day/night cycle and time rules | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `UI-004` | Crafting, machine, vehicle interfaces | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `UI-006` | Settings and configuration screens | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `UI-012` | Localization and language fallback | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `QA-014` | Performance profiling and memory tests | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `QA-015` | Crash, exploit, duplication, and abuse tests | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |
| `SHIP-009` | Versioning, changelog, release notes | B | defer_tier_b | not_in_first_slice | not_in_first_slice | — |

## 5. External dependency reconciliation

All 25 incoming edges remain `proposal_not_approved`. The per-feature JSON records the exact edge IDs and bounded scope for every candidate target. A prerequisite does not automatically become a full first-slice feature: the scope is restricted to the edge's bounded capability. In particular, QA dependency graphs/static analysis belong to the Studio pipeline; material inputs are limited to approved recipes/loot; the vanilla Crafting Table remains; and the compact authored map does not imply a general city generator.

## 6. Platform blockers and test traceability

Each feature record preserves the current Java and Bedrock decision status and its proof requirement. The current target feasibility summary remains 67 Java supported candidates, 5 Java blocked/unverified, 55 Bedrock supported candidates, 4 Bedrock alternative-required and 13 Bedrock blocked/unverified; these are design assessments, not successful tests. The 62 prototype cases remain `not_run`; case links are traceability only.

Before implementation, resolve each in-scope blocked/alternative-required item through an isolated prototype on the exact target version, capture logs/artifact hashes and approve the resulting scope revision. No parity claim is valid until both target evidences exist.

## 7. Decisions still required

1. User decision: approve, remove or promote exact feature IDs and explicitly approve the 25 dependency dispositions.
2. Technical proof: Java toolchain pin, Bedrock pack/API feasibility, persistent backpack interaction, firearms input/combat, zombie AI/navigation, HUD and save/reload.
3. Design resolution: exact combat/zombie numeric values, recipe/loot fixture, town coordinates, persistence/migration and first-slice survival depth.
4. Manifest governance: issue a new manifest revision and digest only after the exact scope and dependency graph are approved.

## 8. Non-claims

This is documentation and traceability work only. No source implementation, Java/Bedrock build, package import, world launch, gameplay test or parity test was performed. The 232-feature catalog remains unchanged; all 84 recommendations remain unapproved; manifest revision 1 remains unapproved.
