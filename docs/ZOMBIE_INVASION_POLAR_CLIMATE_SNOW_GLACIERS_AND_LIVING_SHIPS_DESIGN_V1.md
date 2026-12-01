# Zombie Invasion — Polar, Snow Biomes and Living Ships Design V1

**Status:** User-confirmed world requirements; detailed mechanics, numeric values and implementation feasibility remain design proposals. Not implemented.
**Scope:** Long-term world expansion. This document does not enlarge the first playable abandoned-town slice.
**Targets:** Shared gameplay contract; separate Java 26.3/Fabric and Bedrock 26.60/stable Script API adapters.

## 1. User-confirmed direction

- Snow biomes must feel cold.
- Glaciers and deep polar areas must be substantially colder and more dangerous than ordinary snowy regions.
- Ships may be large enough to contain functional living spaces.
- A ship can serve as a mobile base for exploration and survival.

## 2. Climate zones and temperature model

Use a shared regional climate profile, not a single global snow flag. Each region has a climate band, seasonal baseline, weather modifiers, elevation influence, wind exposure, moisture and shelter context. The player-facing exposure calculation combines ambient temperature, wind chill, wetness, clothing/insulation, activity and shelter.

Proposed climate bands:
1. Temperate/cool: occasional cold weather; ordinary clothing generally sufficient.
2. Snow biome: persistently cold in winter and cold-season weather; snow cover, frozen surfaces and exposure become relevant.
3. Alpine/high mountain: lower temperatures, stronger wind, thin route corridors, snow accumulation and avalanche-prone terrain as a possible later hazard.
4. Glacier/polar ice: extreme cold, wind exposure, deep snow/ice, scarce natural shelter and specialized equipment requirements.
5. Subglacial/cave shelter: ambient temperature moderated relative to the surface, but dampness, darkness, flooding and navigation risks may remain.

These are semantic bands, not finalized Celsius thresholds. Exact temperatures, season curves, wind-chill formula and exposure rates require tuning and target tests.

## 3. Cold survival and environmental hazards

Potential shared effects:
- Cold exposure progresses through readable stages: comfortable, chilled, cold, hypothermia risk, critical exposure.
- Wet clothing and strong wind accelerate heat loss; dry insulated clothing and shelter reduce it.
- Warm food/drinks, fires, heaters, insulated interiors and appropriate clothing provide recovery.
- Ice thickness and surface condition affect safe traversal and vehicle/ship access.
- Blizzard reduces visibility and navigation confidence; wind and snow can obscure tracks and routes.
- Frozen water sources require an appropriate collection/thawing/treatment path.
- Frostbite/injury may be a later medical extension; do not silently make it a first-slice requirement.

Cold must be fair and telegraphed. HUD/audio/visual cues warn before critical damage. A player must have a discoverable preparation route before entering extreme zones; required story progression cannot be soft-locked behind untelegraphed weather.

## 4. Snow, glacier and ice geography

Snow biome and glacier are distinct region archetypes.

**Snow biome**
- Snow-covered forests, conifers, mixed woodland, frozen ponds, cabins, villages, roads, ranger stations and abandoned winter facilities.
- Wildlife, forage and resource availability vary by season.
- Some water, wood and shelter resources remain obtainable.
- Can support permanent settlements when heating, food, water and supply chains are maintained.

**Glacier/polar region**
- Ice fields, crevasses, ice caves, frozen coast, sea ice, exposed ridges, research stations and remote outposts.
- Very sparse vegetation and scarce ordinary resources.
- Strong wind, whiteout conditions, unstable ice and long resupply routes.
- Rare resources, research evidence and high-value exploration sites justify the risk.
- Routes must include readable safe corridors, marked hazards and retreat/rescue options.

Glacier geometry, crevasses and ice hazards must be authored or deterministically generated with navigation validation; never place mandatory routes through unmarked lethal terrain.

## 5. Seasonal transitions and regional ecology

The shared World Clock drives season and climate transitions. Snowfall, snow cover, freeze/thaw, frozen water and vegetation dormancy are region-level state changes. Do not simulate every snowflake or update every block every tick.

- Snow cover uses bounded surface/region summaries and materializes only where needed.
- Freeze/thaw affects tagged water surfaces and selected route states, not arbitrary full-world block scans.
- Snow load may affect selected structures only if structural support and safe-collapse rules are available.
- Conifers, shrubs, grasses and wildlife use cold-region species profiles.
- Wildlife migrates or becomes less active through coarse regional schedules.
- Player-cleared paths, heated areas and claimed structures retain explicit overrides.

## 6. Ship classes and living-ship capability

Extend the existing transport registry rather than creating a disconnected ship system.

Proposed ship classes:
- Small rowboat/sail or motor craft: transport and limited cargo; not a full living base.
- Fishing/work boat: modest sheltered cabin, storage and work surfaces.
- Utility/expedition vessel: enclosed cabin, bunks, galley, cargo, navigation/communications and service systems.
- Large ship: multiple rooms/decks, crew/passenger capacity, storage, workshop, medical corner and configurable living quarters.
- Ice-capable expedition ship/icebreaker: specialized hull/propulsion and cold-region support; high-tier manufacturing and maintenance.

A ship's interior is a persistent, addressable set of compartments linked to its vehicle identity. It is not merely decorative blocks. Boarding, docking, room access, collision, player/NPC occupancy, cargo and interior state must remain coherent while the ship moves, saves, unloads and reloads.

## 7. Functional living systems aboard ship

A large living ship may support:
- Beds/bunks, spawn/respawn policy only if separately approved, storage and personal lockers.
- Galley, food preparation, finite food and potable-water stores.
- Water collection where appropriate, desalination/treatment equipment, tanks and pipe distribution.
- Toilets, showers and bounded sewage/waste storage.
- Generator, batteries, fuel tanks, electrical distribution, lighting and heating.
- Workshop/repair bench, spare parts and limited manufacturing.
- Radio, navigation, distress beacon and map/chart station.
- Medical bed/first-aid station.
- Crew roles, NPC routines, morale/needs and watch duties in later phases.
- Cargo hold, fishing equipment, life-saving craft and recovery supplies.

All ship systems use the existing shared item, power, water, sanitation, crafting, NPC and persistence authorities. No free infinite food, water, fuel, power or storage. Ship capacity, room count, crew size and system output remain finite and visible.

## 8. Ship construction, ownership and customization

Ships are manufactured or assembled through staged blueprints, hull modules, propulsion, power, navigation, interior fit-out and commissioning. The player may customize room layout, storage, defenses, engines, insulation, heating and specialist modules within structural and capacity limits.

Large ships require suitable shipyard/dock access, materials, specialist stations and maintenance. Existing small boats remain useful and are not invalidated by large vessels. Ship destruction or sinking rules must be explicit and recoverable enough to avoid arbitrary loss of persistent player assets; exact damage and salvage policy remains open.

## 9. Navigation, water routes and ice operations

Water routes are part of the world route graph. Ships require navigable depth/width, clearance, docking/anchoring points and valid movement space. Ice-capable vessels may traverse specified ice conditions only; they do not ignore all terrain or hazards.

- Storms, waves, fog, ice and visibility affect travel through a bounded model.
- Ports, marinas, shipyards, sheltered coves and remote anchorages are authored POIs.
- Route planning reports known hazards and fuel/supply needs where map knowledge permits.
- Ships may provide rescue, evacuation, trade, convoy escort and mobile-base gameplay.
- Ship noise and visible activity can attract threats or trigger events where appropriate.

## 10. Persistence and simulation efficiency

- One stable vehicle/ship ID owns ship condition, compartments, occupants, cargo, power/water/fuel stores and module state.
- Interior compartments have stable IDs and versioned records.
- While active, only nearby ship systems and relevant actors receive detailed simulation.
- Distant or unloaded ships advance through bounded interval summaries using the shared World Clock.
- Avoid one ticking entity per room, cargo item, pipe segment, wave or snowflake.
- Save/load and interrupted movement must not duplicate cargo, occupants, fuel consumption or production.
- Ship movement must preserve player-built modifications and interior ownership across region/chunk boundaries.

## 11. Java/Bedrock implementation boundary

The shared contract defines climate bands, exposure stages, region identity, ship classes, compartment IDs, capacity, system inventories and canonical events. Java and Bedrock adapters may use different entity/structure techniques. Equivalent gameplay outcomes are required; identical physics or internal representations are not assumed.

Large moving structures, interior persistence, collision and cross-boundary movement are high-risk technical proof areas. If a target cannot safely support a fully moving multi-room structure, evaluate a constrained ship movement plus persistent interior/instanced compartment adapter. This fallback must preserve the player's perception of one ship and must be proven before selection; it is not an approved implementation shortcut.

## 12. Acceptance and proof gates

All gates begin as **not_run**:
- POL-01: climate bands and seasonal transitions resolve deterministically.
- POL-02: snow biome is cold and glacier is measurably harsher under the same exposure conditions.
- POL-03: clothing, wetness, wind, shelter and heat sources affect exposure consistently.
- POL-04: blizzard/ice hazards are telegraphed and required routes remain navigable.
- POL-05: freeze/thaw and snow cover persist across save/unload/reload without global scans.
- SHIP-01: ship identity, ownership, movement and docking persist.
- SHIP-02: compartment interiors and player modifications survive movement and reload.
- SHIP-03: cargo, occupants, fuel, water and power remain conserved and idempotent.
- SHIP-04: living systems have finite capacities and valid input/output accounting.
- SHIP-05: active versus distant ship simulation stays within measured budgets.
- PAR-01: Java and Bedrock produce equivalent canonical survival/ship outcomes within explicitly approved tolerances.

## 13. Open design decisions

Exact climate values, exposure timing, season lengths, snowfall accumulation, glacier hazards, ship roster, dimensions, compartment count, crew capacity, propulsion, buoyancy/physics, interior movement architecture, ship construction costs, destruction/recovery policy, offline ship progression, performance budgets and first-playable inclusion remain unresolved. No numeric value or technical capability is asserted as proven.

## 14. Implementation boundary

Design specification only. No game code, assets, world, ship model, build, runtime test or performance measurement is claimed.
