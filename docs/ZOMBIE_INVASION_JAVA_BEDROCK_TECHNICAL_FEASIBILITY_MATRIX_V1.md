# Zombie Invasion — Java/Bedrock Technical Feasibility and Parity Matrix v1

**Status:** Technical design assessment; not approved, implemented, built, or runtime-tested  
**Date:** 2026-11-29  
**Targets:** Java Edition 26.3 + Fabric; Bedrock Edition 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Scope source:** `schemas/zombie-invasion-first-slice-scope-map.v1.json`  
**Feature source:** `catalogs/feature-traceability-matrix.v1.json` v1.3.0

## 1. Executive decision

A dual-edition implementation is technically plausible, but it is not a shared-code port. The project must use a **shared gameplay contract + two independent platform adapters**:

1. `shared-contracts/`: identifiers, item/weapon/zombie definitions, balance values, state-machine rules, event names, acceptance fixtures and serialized data schemas. This layer must not import Minecraft classes or APIs.
2. Java adapter: Java 26.3 + Fabric implementation, authoritative logical-server gameplay, Fabric/Minecraft registries, entities, menus, packets and persistent data.
3. Bedrock adapter: Bedrock 26.60 behavior/resource packs, stable Script API 2.11.0 only, data-driven entity/item components and server-side scripts.
4. Parity harness: same input scenarios and expected gameplay outcomes executed independently against each edition. Matching source code is neither expected nor required.

The feature map contains 84 candidate IDs: 72 Tier A and 12 Tier B. All remain proposed. No feature is marked implemented, and no runtime evidence exists.

## 2. Evidence-based platform constraints

### Java 26.3 + Fabric

- Fabric's current 26.3 porting notes describe changes to item components, reloadable registries, recipes, loot-related data types and world-generation definitions. Old extension points must not be copied from older tutorials without checking 26.3 compatibility. [Fabric 26.3 notes](https://fabricmc.net/2026/09/15/263.html)
- Fabric documents custom entity registration, goals, rendering, models and animation as separate entity implementation concerns. [Fabric entity guide](https://docs.fabricmc.net/develop/entities/first-entity)
- Fabric Data Attachments can store data on entities, block entities, levels and chunks; persistence and client synchronization must be configured explicitly. [Fabric Data Attachments](https://docs.fabricmc.net/develop/serialization/data-attachments)
- Fabric networking uses typed custom payloads and codecs. Server-side validation is required for client requests. [Fabric Networking](https://docs.fabricmc.net/develop/networking)
- Fabric custom item interactions expose use, use-on, hit-entity and related hooks. [Fabric item interactions](https://docs.fabricmc.net/develop/items/custom-item-interactions)
- Custom client screens are possible, but client UI and server-backed menus are different mechanisms. [Fabric custom screens](https://docs.fabricmc.net/develop/rendering/gui/custom-screens)

### Bedrock 26.60 + stable API

- The 26.60 changelog confirms stable `@minecraft/server` 2.11.0. The same release tightens validation for multiple entity behavior component schemas; malformed behavior JSON must be treated as a load-blocking defect. [Official 26.60 changelog](https://feedback.minecraft.net/hc/en-us/articles/49852828563853-Minecraft-Bedrock-Edition-26-60-Changelog)
- Custom entities are split between behavior-pack entity definitions and resource-pack client definitions, geometry, animations and render controllers. [Microsoft custom entity guide](https://learn.microsoft.com/minecraft/creator/documents/introductiontoaddentity?view=minecraft-bedrock-stable)
- Built-in entity behavior components define movement, navigation and AI goals. These are preferable to per-tick script pathfinding. [Microsoft AI behavior components](https://learn.microsoft.com/minecraft/creator/documents/entitybehaviorcomponents?view=minecraft-bedrock-stable)
- Stable Script API exposes world/entity queries, spawning, damage, events and dynamic properties. Dynamic properties are typed scalar/vector values; large structured records need explicit serialization, size accounting and migration. [Entity API](https://learn.microsoft.com/minecraft/creator/scriptapi/minecraft/server/entity?view=minecraft-bedrock-stable) · [World API](https://learn.microsoft.com/minecraft/creator/scriptapi/minecraft/server/world?view=minecraft-bedrock-stable) · [Dimension API](https://learn.microsoft.com/minecraft/creator/scriptapi/minecraft/server/dimension?view=minecraft-bedrock-stable)
- Stable server-ui forms provide button, message and questionnaire-style interactions. They are not automatically equivalent to a freely rendered Java inventory grid or HUD overlay. [Server UI API](https://learn.microsoft.com/minecraft/creator/scriptapi/minecraft/server-ui/minecraft-server-ui)
- Item custom components and use events can implement controlled item behavior, but every event and component must be checked against the pinned stable API. Do not use beta-only callbacks. [Item custom components](https://learn.microsoft.com/minecraft/creator/scriptapi/minecraft/server/itemcustomcomponent?view=minecraft-bedrock-stable)
- Bedrock pack manifests declare pack modules and dependencies; behavior and resource packs remain separate deliverables with explicit UUID relationships. [Pack manifest reference](https://learn.microsoft.com/minecraft/creator/reference/content/addonsreference/packmanifest?view=minecraft-bedrock-stable)

## 3. Shared architecture contract

| Layer | Owns | Must not own |
|---|---|---|
| Gameplay definitions | Walker/Runner/Brute archetype values, weapon stats, ammo types, loot weights, recipes, spawn budgets | Minecraft entity/item instances |
| Gameplay state machines | Reload, attack cooldown, alert states, loot roll, POI discovered, stamina and survival rules | Fabric/Bedrock event objects |
| Persistence schema | Versioned player/world/item records and migration rules | Platform save-file APIs |
| Platform adapter | Entity/item/block registration, input hooks, AI, menus, world integration | Independent balancing rules |
| Presentation adapter | Model, texture, animation, sound, HUD/menu rendering | Authoritative damage/ammo/loot decisions |
| Evidence harness | Shared scenario IDs, expected results, logs and artifact hashes | Claims based on documentation alone |

**Authority rule:** damage, ammo consumption, durability, loot awards, spawn budgets, injury flags and save mutations are decided by the logical server/gameplay authority. A client may request an action but cannot self-award a hit, item, ammo, health or discovery.

## 4. Feature-family technical mapping

| Family / feature IDs | Java 26.3 + Fabric | Bedrock 26.60 + stable API | Main parity risk |
|---|---|---|---|
| Compatibility/config/namespace/save: BASE-001/002/004/007/008/009/011/012 | Fabric metadata, registries, codecs/config, version gates, saved level/entity data and license manifest | BP/RP manifests, module dependencies, stable API pin, world/entity dynamic properties and migration records | Different pack/load/version lifecycle |
| Player state: PLY-001/002/003 | Vanilla attributes/effects plus persistent player attachments and server sync | Stable player/entity components, effects and dynamic properties; scripts own custom stamina | Custom player state persistence and HUD |
| Items: ITEM-001/003/005/007/009/016 | Registered Item/ItemStack and 26.3 data components; server item-use hooks; custom menus for storage | Custom item JSON, custom item components/use events, ItemStack properties where supported, attachables for worn visuals | Backpack storage UI and per-stack persistence |
| Recipes/loot: CRAFT-001/010 | Data-driven recipe/loot registries and generated JSON; avoid stale pre-26.3 serializers | Recipe/loot JSON and behavior-pack definitions; script only for outcomes not expressible declaratively | Different recipe and loot capabilities |
| Entities: ENT-001/003/006/007/008/012/016/017 | Registered PathfinderMob classes, attributes, prioritized goals, server AI, client model/renderer/animation, saved entity state | Entity behavior JSON, built-in movement/navigation/target/attack components, component groups/events, client entity geometry/animation; script director | Behavior tuning, AI edge cases, animation parity |
| Combat: COM-001/002/003/004/010/011/012 | Server-authoritative melee, projectile entities, damage, ammo/reload/durability and client feedback via payloads | Item-use/custom-component events, supported shooter/projectile patterns, damage API, script-managed ammo/reload and feedback | Aiming, recoil, input timing and hit validation |
| World: WORLD-012/013 | Bounded Overworld, saved spawn/safe-zone data and structure templates | One Overworld, world template, structures and dynamic properties | Exact world transfer and metadata migration |
| Structures/POI: STRUCT-001/003/008/010 | Structure templates, native block palette, server POI registry and custom map/menu | .mcstructure/world template, native blocks, script POI state, tags and in-world marker fallback | Custom map UI and landmark discovery UX |
| UI: UI-001/002/003/008 | Custom HUD, Screen/Menu, server-backed containers, keybinds and localization | Native actionbar/title/chat/scoreboard plus stable server-ui forms | No assumed arbitrary HUD or Java-like slot-grid |
| Assets: ASSET-001/002/003/005/008/011/012 | Java model/texture/renderer/animation/sound asset pipeline | RP geometry, attachables, textures, animation/render controllers, sounds and language files | Geometry, rig, animation and sound format differences |
| QA: QA-001/002/003/004/005/006/007/008/010/011/013/017/018 | Gradle compile, schema/registry checks, unit/integration tests, GameTests where compatible, launch and evidence capture | JSON/schema validation, TS compile against pinned API, pack import/load, scripted assertions and in-game test capture | Different test automation depth |
| Shipping: SHIP-001/002/003/004/005/006/008/010/011/012 | Reproducible Gradle build; JAR, optional data/resource packs, world/source bundle, hashes and install instructions | Separate BP/RP packages, .mcaddon/.mcworld/source bundle, UUID/dependency manifest and clean-import verification | Different artifact and install models |

## 5. High-risk capability decisions

### 5.1 Zombie AI and encounter director

Use native pathfinding/behavior as the default in both editions. The encounter director should only decide **when, where and how many** zombies to spawn, plus archetype selection and global pressure. It must not run custom pathfinding for every zombie every tick.

- Java: server-side entity goals, attributes and navigation; bounded target acquisition and sound/threat events.
- Bedrock: behavior-pack movement/navigation/target/attack components; scripts query nearby entities and schedule bounded spawn/pressure updates.
- Walker, Runner and Brute must share canonical archetype IDs and normalized stats, but each edition can use different native AI parameters.
- Acceptance: navigation around walls/doors, target reacquisition, sound attraction, attack cooldown, despawn/reload and maximum active entity budgets.
- Brute-specific knockback/resistance and Runner speed require a comparative tuning harness.

### 5.2 Firearms, melee, ammo and noise

- Java firearms can use custom Item subclasses/use hooks, server-side projectile or ray-trace resolution, custom damage and typed payloads for client-only feedback.
- Bedrock firearms can combine custom item JSON/use behavior and stable script events; projectile/shooter components should be preferred where they meet the required trajectory. Scripted hits must validate shooter, target, range, line-of-sight, cooldown and ammo server-side.
- Do not assume Bedrock stable APIs expose arbitrary mouse/controller aim, recoil camera control, or Java-equivalent first-person animation hooks. Treat these as prototype gates.
- Weapon noise is a gameplay event emitted by the authoritative firing action. Both editions feed the same normalized sound event (source, position, loudness class, timestamp) into the zombie threat system.
- Ammo is a separately tracked item/resource; reload is a state machine (magazine capacity, reserve ammo, reload duration, interruption, weapon swap).
- Durability and repair use canonical item state; avoid relying only on vanilla durability if custom degradation rules differ.

### 5.3 Backpacks and inventory

This is one of the largest parity risks.

- Java: custom backpack item with persistent ItemStack metadata or a linked server-owned inventory record; a custom menu/container provides the slot grid. Prevent nested backpacks and recursive container contents.
- Bedrock: custom wearable item and attachable model are feasible as content assets. A full independent, persistent, slot-grid backpack inventory cannot be assumed from the stable Script API form UI. Prototype the item-stack data, storage capacity, transfer atomicity, death/drop behavior and UI before freezing the design.
- Safe fallback if custom storage UI cannot meet parity: use a bounded native container-backed backpack interaction with clearly documented UX differences. Do not silently claim identical inventory UX.
- Acceptance: capacity tiers, item transfer, full/partial stack handling, logout/reload, death/drop policy, duplicate prevention, nested-bag rejection and item-loss prevention.

### 5.4 Player survival state and HUD

- Hunger/thirst/stamina are custom authoritative state, not an assumption that the vanilla hunger bar can be replaced identically.
- Java can render a dedicated HUD overlay and persist/sync values.
- Bedrock should initially use supported native surfaces (actionbar/title/scoreboard and server-ui forms) unless a stable custom UI route is proven. No beta UI or experimental API.
- Food/drink consumption, thirst change, stamina recovery and status thresholds must be driven by the shared state machine.
- Tier B inclusion remains proposed, not approved.

### 5.5 Day/night and world clock

- Java uses native world time and saved world data.
- Bedrock 2.11.0 includes stable WorldClock/TimeMarker APIs per the 26.60 changelog, but the first implementation should still define one canonical day length and threat schedule in shared config.
- The engine must distinguish world time from the mod's scenario clock. Pausing, sleep/time skip, server restart and time-marker persistence require tests.
- Day/night is Tier B in the current proposal and remains a confirmed project-level requirement.

### 5.6 Map, landmarks and POI discovery

- Use one authored Overworld map for the first slice. Do not require custom dimensions.
- Java map content may be packaged as a world/structure set; Bedrock requires its own world template/structure and pack linkage.
- Market, Hospital and Police Station must exist as functional landmarks, not just decorative names.
- POI discovery is server-owned and persistent. Java can present a custom map/menu; Bedrock can initially use in-world signs/markers, compass/scoreboard messaging or stable forms. A custom interactive map with matching markers is a separate feasibility gate.
- The generated world must preserve stable landmark IDs and coordinates across saves.

### 5.7 Persistence and migration

- Java: use persistent Fabric Data Attachments or suitable native saved data for player/entity/level/chunk state; define codecs and migration versions.
- Bedrock: use world/entity/item dynamic properties only for appropriately sized values. Structured JSON strings need schema versions, strict size budgets, corruption recovery and migration; never store unbounded world history in one property.
- Both platforms must persist canonical fields: project schema version, player survival state, backpack references, weapon state, discovered POIs, world seed/map ID and mod configuration.
- On unsupported/invalid state, preserve the world and produce a diagnostic; never silently reset user data.

### 5.8 UI parity

Do not promise pixel-identical UI across editions. Define **semantic parity**:
- Same information and actions.
- Same authoritative result and validation.
- Different native interaction surface when platform constraints require it.
- Keyboard/controller/touch navigation and readable fallbacks.
- No blocking form spam; use contextual prompts and only open forms when requested.

## 6. First prototype gates (before scope freeze)

| Gate | Prototype | Required evidence | Blocker if failed |
|---|---|---|---|
| P-01 | One custom zombie per edition with model, animation, health, navigation and attack | Import/launch logs, pathfinding recording, damage test | Rework zombie implementation or narrow AI behavior |
| P-02 | One firearm per edition with ammo, reload, projectile/hit and sound attraction | Ammo ledger, hit validation, sound-threat event trace | Rework combat interaction model |
| P-03 | One backpack per edition with persistent storage | Item transfer, save/reload, death/drop, duplication tests | Resolve Bedrock storage/UI limitation before final scope |
| P-04 | One custom recipe and one loot table per edition | Recipe craft and deterministic loot test | Rework recipe/loot packaging |
| P-05 | One persistent custom player field and one POI discovery | Save/reload and migration test | Rework persistence model |
| P-06 | Minimal status HUD/prompt | Same semantic information/action across both targets | Accept documented UI difference or redesign |
| P-07 | Importable target-specific package | Clean install on exact target versions | No first-slice release until both import |
| P-08 | Market/Hospital/Police Station world assets | Coordinates, landmark interactions, save/load | No map acceptance until all are functional |

No prototype has been run. These gates are proposed entry criteria for a future implementation phase.

## 7. Feature-by-feature target mapping

The companion machine-readable file `schemas/zombie-invasion-java-bedrock-feasibility.v1.json` contains all 84 candidate IDs, tier, requirement link, acceptance/test identifiers, owner, primary spec, Java strategy, Bedrock strategy, feasibility label and evidence state.

## 8. Required shared contracts

Define before coding:
- `ZombieArchetypeDefinition`: canonical ID, normalized health/speed/damage/senses/behavior tags.
- `WeaponDefinition`: canonical ID, mode, damage class, magazine size, reserve ammo type, reload duration, durability, noise class, projectile profile.
- `ItemDefinition`: canonical ID, stack limit, category, tags, durability, storage policy, recipe/loot references.
- `PlayerSurvivalState`: health adjuncts, stamina, hunger/thirst (when tier enabled), injuries, timestamps and schema version.
- `WorldScenarioState`: world/map ID, canonical clock, encounter pressure, spawn budgets, discovered POIs and configuration version.
- `POIRecord`: stable POI ID, landmark type, coordinates, discovery state, interaction state.
- `GameplayEvent`: event ID, source, target, position, normalized magnitude/class, world tick and deterministic seed where randomness is involved.
- `EvidenceRecord`: target version, pack/mod version, scenario ID, test result, log reference, artifact hash, tester/runtime details.

## 9. Unresolved technical decisions

1. Bedrock custom backpack storage and user experience: native container workaround vs item-backed storage plus limited UI.
2. Bedrock firearm input/aim/recoil/first-person feedback: stable API-only prototype result.
3. Bedrock POI map presentation: in-world markers vs custom map UI.
4. Rich custom HUD parity: accept semantic differences or reduce HUD to native surfaces.
5. Exact Fabric Loom/Gradle wrapper pairing for 26.3: still must be pinned from the selected artifact, not guessed.
6. Exact Bedrock pack format versions and all peer dependency versions for 26.60: must be validated against the installed stable target, not inferred from a later preview.
7. GameTest automation coverage and headless launch capability for both target editions.
8. Exact custom zombie behavior component schema and asset format versions for 26.60.

## 10. Status and no-claim boundary

- Feature candidates assessed: 84 (72 Tier A, 12 Tier B).
- Both target mappings recorded: 84/84.
- Java runtime/build evidence: 0.
- Bedrock import/runtime evidence: 0.
- Cross-edition parity evidence: 0.
- Experimental APIs used: 0 by design.
- User-approved target versions: Java 26.3 + Fabric; Bedrock 26.60 + stable API 2.11.0.
- Scope approval: pending.
- Implementation: not started.

A documented API capability is not proof that the complete game feature works. Prototype gates and target-specific evidence are mandatory before marking any feature supported or equivalent.


## 12. Shared gameplay contract boundary

The target feasibility assessment is now paired with `docs/ZOMBIE_INVASION_SHARED_GAMEPLAY_CONTRACTS_AND_PLATFORM_ADAPTER_INTERFACE_V1.md` and `schemas/zombie-invasion-shared-gameplay-contracts.v1.schema.json`.

These define edition-neutral zombie, weapon, item, player-state, world-state, POI, gameplay-event and evidence records. The adapter rule remains: one shared contract/rules source, two independent Minecraft runtime implementations, and scenario-based parity evidence. These artifacts are proposals and have not been applied to runtime code.


## 13. Test-plan traceability

The prototype test plan now defines 62 explicit cases across P-01 through P-08. The machine-readable case set is in `schemas/zombie-invasion-prototype-test-plan.v1.json`; the full rationale and acceptance criteria are in `docs/ZOMBIE_INVASION_PROTOTYPE_TEST_PLAN_AND_CROSS_EDITION_ACCEPTANCE_V1.md`.

Feature-level traceability must be closed by linking each case to its feature ID, requirement ID, acceptance criterion and evidence record. The plan currently binds each case to a gate and gate-level feature IDs; case-level requirement/acceptance mappings remain a closure task. Do not claim full feature-to-test traceability until those links are explicitly added.


## 18. Bedrock 26.60 stable API constraint update

The official 26.60 changelog review is captured in `docs/ZOMBIE_INVASION_BEDROCK_STABLE_API_CONSTRAINT_AUDIT_V1.md`. Do not use beta `playerItemAttackEntity` or `BlockRecipeProcessingComponent`, experimental `minecraft:entity_storage`, experimental container-title support or experimental collision-box syntax. Validate all entity/AI JSON against exact 26.60 schemas because invalid component data can prevent entity loading.

This reinforces the existing Bedrock P-02/P-03/P-06 gates; it does not change any feature to verified support. Stable WorldClock APIs are only a future candidate. No pack import or runtime test has been performed.
