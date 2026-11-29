# Zombie Invasion — Bedrock Stable API Constraint Audit v1

**Status:** Official-documentation review; not implemented or runtime-tested  
**Date:** 2026-11-29  
**Target:** Minecraft Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Related decisions:** `docs/ZOMBIE_INVASION_FEATURE_LEVEL_JAVA_BEDROCK_COMPATIBILITY_DECISIONS_V1.md`

## 1. Executive result

The official Bedrock 26.60 changelog confirms stable `@minecraft/server` 2.11.0 and separately identifies 2.12.0-beta. It also documents several capabilities that are explicitly experimental or beta-only. Those capabilities are excluded from this project because the target profile keeps experimental APIs disabled.

This audit narrows the Bedrock implementation boundary. It does not establish that any proposed feature has been implemented or successfully run.

## 2. Confirmed stable-target constraints

### 2.1 Entity and AI JSON validation is stricter

Bedrock 26.60 rejects malformed data for multiple entity movement, navigation/AI and other behavior components at load time. Examples in the changelog include movement components, rideable seats, attack, inventory, shareables, healable and several AI goal schemas.

**Design consequence**
- Every BP entity JSON file must be validated against the exact 26.60 schema before import.
- Walker, Runner and Brute definitions must use the exact accepted field types and object shapes.
- A syntactically valid JSON document is not sufficient; semantic component schema validation is required.
- P-01 must include clean pack import and entity-load diagnostics for each archetype, not only successful spawn commands.

### 2.2 Stable 2.11.0 and beta APIs must be separated

The changelog identifies `@minecraft/server` 2.11.0 as released and 2.12.0-beta as a separate beta release. It specifically lists `world.beforeEvents.playerItemAttackEntity` as beta.

**Design consequence**
- Do not use `playerItemAttackEntity` in the approved stable target.
- Do not build firearm or melee cancellation/validation around a beta-only pre-attack callback.
- Stable custom item components/use events and supported projectile patterns remain candidates, but their exact behavior must be demonstrated on 26.60.
- A feature that cannot meet server-authoritative validation through stable mechanisms must be redesigned or deferred; it must not silently enable beta APIs.

### 2.3 Block entity storage and container title conveniences are experimental

The 26.60 changelog describes `minecraft:entity_storage` as beta/experimental and limits the feature to blocks using an experimental `minecraft:block_entity` configuration. It also describes data-driven container title support as requiring Upcoming Creator Features.

**Design consequence**
- The backpack system must not depend on `minecraft:entity_storage`.
- Custom container title behavior must not assume the experimental title field.
- A native inventory/container fallback or a stable script/form-backed storage interaction must be prototyped.
- Do not assume that a form-based UI is equivalent to a slot-grid. The user-facing interaction and item-conservation invariants must both pass P-03.
- Any serialized backpack data must have explicit size accounting, schema versioning, migration and recovery behavior.

### 2.4 Custom collision-box min/max syntax is experimental

The changelog says the min/max form for `minecraft:collision_box` requires Upcoming Creator Features.

**Design consequence**
- Do not use the experimental min/max collision-box form.
- Use only the non-experimental schema supported by the target version, after exact schema validation.
- Weapon, zombie and interactable hitbox assumptions must be tested in-world.

### 2.5 Stable WorldClock APIs are available in 2.11.0

The changelog lists WorldClock-related APIs released from beta to stable 2.11.0.

**Design consequence**
- A stable world-clock API is a candidate for the later day/night and time-rule system.
- This does not automatically approve the Tier B day/night feature, define the scenario clock, or prove parity with Java.
- If adopted, the shared scenario clock contract must define pause, restart, sleep/time-skip and persistence behavior.

## 3. Feature-level impact

| Feature IDs | Updated Bedrock disposition | Required action |
|---|---|---|
| ENT-001/003/006/007/008/012/016/017 | `supported_candidate`, evidence not proven | Strict 26.60 entity JSON validation and per-archetype load/navigation tests |
| ITEM-007, UI-003 | `blocked_unverified` | Prototype storage without experimental entity_storage; prove atomic item conservation and save/reload |
| COM-001/002/003/004/010 | `blocked_unverified` | Exclude beta playerItemAttackEntity; prove stable item-use/projectile/damage path and authoritative validation |
| UI-001/002/003/004/006 | `alternative_required` where in Tier A; Tier B remains deferred | Native stable UI fallback; no experimental container-title dependency or assumed custom HUD grid |
| CRAFT-004 | `not_in_first_slice` (Tier B) | Do not use beta BlockRecipeProcessingComponent; prototype supported custom-station interaction only when Tier B is approved |
| WORLD-010 | `not_in_first_slice` (Tier B) | WorldClock 2.11.0 is a candidate, not an approved implementation |

The feature-level machine register includes the detailed constraints. No classification is upgraded to verified support.

## 4. Required Bedrock prototype acceptance changes

### P-01 — Zombie entity and AI
- Validate every entity definition against exact 26.60 schemas.
- Import a clean BP/RP pair and capture content-log warnings/errors.
- Spawn Walker, then repeat for Runner and Brute after their definitions exist.
- Test navigation, target acquisition, damage, despawn and save/reopen.
- Any entity JSON load failure blocks P-01.

### P-02 — Combat
- Compile only against stable 2.11.0 typings.
- Static API allowlist must reject beta/experimental imports and callbacks.
- Demonstrate accepted and rejected melee/weapon actions using stable events.
- Validate actor, held item, target, range, line of sight, cooldown, ammo and duplicate action ID.
- If stable APIs cannot provide required control semantics, revise the interaction contract before scope freeze.

### P-03 — Backpack
- Prove a backpack storage representation without experimental entity storage.
- Test full/partial transfer, item identity, stack merge/split, two backpack instances, full capacity, disconnect, save/reopen and malformed record.
- A form/native UI alternative is acceptable only if the required storage workflow remains usable and item conservation passes.

### P-06 — UI
- Define the minimum critical information and action set.
- Verify keyboard/mouse, touch and controller access as applicable to the target profile.
- Use stable native surfaces; record visual differences as presentation differences, not hidden gameplay gaps.

### P-07 — Packaging
- Validate BP/RP manifests, UUID dependencies and exact minimum engine version.
- Import into a clean 26.60 world with experiments disabled.
- Retain complete content logs and package hashes.

## 5. Toolchain status

Fabric's current official Develop selector lists Minecraft 26.3 with Loader 0.20.1, Loom 1.19-SNAPSHOT and Fabric API 0.166.0+26.3. The exact Gradle wrapper and stable Loom artifact remain unresolved. The 26.3 release-day Fabric announcement's earlier Loom/Gradle values are historical and should not override the current selector without a compatibility check.

## 6. Sources

- Official Fabric Develop selector: https://fabricmc.net/develop/
- Fabric 26.3 release notes: https://fabricmc.net/2026/09/15/263.html
- Official Minecraft Bedrock 26.60 changelog: https://feedback.minecraft.net/hc/en-us/articles/49852828563853-Minecraft-Bedrock-Edition-26-60-Changelog

## 7. Non-claims and open work

- No Bedrock add-on has been built or imported.
- No Java mod has been built.
- No stable API prototype has been run.
- No in-world test, performance measurement or parity evidence exists.
- Gradle wrapper/Loom resolution, Bedrock runtime automation and exact pack metadata remain open.
