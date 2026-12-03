# Zombie Invasion — Forest-Floor Ecology, Soil, Deadwood and Understory Design V1

**Document ID:** ZI-FOREST-FLOOR-001  
**Version:** 1.0  
**Status:** DESIGN PROPOSAL — ecosystem direction recorded; exact content, rates and target feasibility not approved; not implemented  
**Targets:** Java Edition 26.3 + Fabric; Bedrock 26.60 + stable `@minecraft/server` 2.11.0; experimental APIs disabled  
**Dependencies:** Shared World Clock, region/biome climate, water, soil/ecology summaries, environmental succession, whole-tree forestry, fire/hazard, item registry, persistence and Java/Bedrock adapters.

## 1. Purpose

Define the living layer beneath and between trees so forests are not only tree blocks. Forest floors should visibly and functionally change through seasons, moisture, shade, decomposition, wildlife activity, fire, harvesting and player intervention.

This is one integrated ecology subsystem. It covers understory plants, grasses, ferns, shrubs, mosses, fungi, leaf litter, fallen logs, roots, soil condition, small fauna and regeneration. It extends the existing biome and environmental-succession designs; it does not add a separate per-block simulation.

## 2. Design principles

- **Layered habitats:** canopy, sub-canopy, shrub layer, herb/fern layer, ground cover, litter/deadwood and soil are represented as linked habitat layers.
- **Biome-specific composition:** species and density depend on climate, soil, moisture, light, elevation and disturbance.
- **Visible but not noisy:** the player sees meaningful changes; cosmetic detail does not create thousands of ticking entities.
- **Resource conservation:** gathering, decomposition, burning and regrowth use explicit resource events and bounded ledgers.
- **Player agency:** clearing, planting, logging, fires, paths, buildings and habitat restoration alter local succession.
- **One simulation authority:** the shared World Clock and regional ecology summaries govern growth and decay; target adapters only present and materialize state.
- **No mandatory chores:** ecology creates opportunities and consequences, not constant maintenance requirements.

## 3. Forest-floor layers

### 3.1 Canopy and sub-canopy

Reuse the stable tree identity and species profiles from the whole-tree forestry design. Canopy density controls local shade, rainfall interception, wind exposure, visibility and habitat suitability. Do not recalculate these values by scanning every leaf block each tick; use tree/stand descriptors and regional canopy summaries.

### 3.2 Shrubs and saplings

Shrubs and saplings have species IDs, growth stages, habitat preferences, health, water/light bands and regeneration lineage. They can form thickets, hedgerows, clearings and forest edges. Mature growth may become a full tree record when the species profile permits it. Avoid spawning one active entity per shrub.

### 3.3 Grasses, herbs and ferns

Ground vegetation is grouped by habitat patches or deterministic cell summaries. Candidate groups include meadow grasses, shade-tolerant grasses, ferns, flowering herbs, reeds and fictional medicinal/crafting plants. Harvesting is explicit, yields are finite, and regrowth depends on season, soil, moisture, light and disturbance.

### 3.4 Mosses and lichens

Extend the existing moss/lichen system. Surface suitability depends on humidity, shade, material, orientation, temperature and elapsed logical time. Moss/lichen are cosmetic by default; any traction, insulation or resource effect must be separately defined and balanced. Never create one entity per moss patch.

### 3.5 Leaf litter, needles and ground debris

Deciduous leaf fall, conifer needles, twigs and organic debris are seasonal ground-cover states. They may affect visual appearance, moisture retention and fuel load through regional summaries. Only bounded, visible patches are materialized near active players or when a gameplay interaction requires them. Avoid simulating every individual leaf.

### 3.6 Fallen logs and deadwood

Whole-tree felling, storms, disease or controlled collapse can create a deadwood record with stable identity, species/material, size class, moisture, decay stage, harvest state and origin event. Fallen logs may provide timber, shelter, fungal habitat, insect habitat and fuel. A log must not be both a complete harvestable tree and a second independent duplicated loot source.

Deadwood stages are proposed as fresh, drying, decaying, soft/fragmented and decomposed. Exact times and resource yields remain unresolved. Player-placed logs and structures retain ownership/protection metadata and must not silently decay as wild deadwood.

### 3.7 Soil and root-zone condition

Use bounded soil profiles per region or ecology cell, not chemistry on every block. Suggested dimensions:
- soil family/texture band;
- moisture band and drainage;
- organic matter/fertility band;
- compaction/disturbance;
- contamination/fire impact;
- root/habitat suitability.

Root systems are species-profile descriptors used for growth, slope/soil suitability and selected interactions. Do not create a simulated entity for every root segment. Soil state changes through explicit events: rainfall/drought, plant growth, decomposition, fire, erosion, pollution, farming and player excavation.

### 3.8 Fungi and mycelium

Fungi are habitat-dependent resource and ecological indicators. Fruiting bodies may appear in suitable damp, shaded, deadwood or soil habitats. A hidden mycelium network, if used, is an abstract regional connectivity/value record—not a block-by-block spreading simulation. Fungal species have clear fictional in-game categories; real-world mushroom identification is never required.

## 4. Habitat profiles by biome

- **Temperate mixed forest:** leaf litter, fallen hardwood, shrubs, ferns, seasonal herbs, mushrooms and varied soil moisture.
- **Dense/dark forest:** shade-tolerant ground cover, moss, fungi, limited flowering patches, thick deadwood and low visibility.
- **Old-growth forest:** large deadwood, multiple vegetation layers, mature canopy and rare habitat resources; generation must remain bounded.
- **Regenerating/burnt forest:** pioneer grasses, shrubs and saplings; deadwood and ash/soil disturbance states; recovery depends on time and subsequent disturbance.
- **Boreal/snow forest:** conifer needles, cold-tolerant shrubs, moss/lichen, seasonal dormancy, snow cover and shorter growth windows.
- **Alpine/high mountain:** sparse low vegetation, exposed rock, small shrubs and short growing season; elevation limits tree line.
- **Wetland/river forest:** reeds, sedges, moisture-tolerant shrubs, wet soil, decaying wood and amphibian/insect habitat.
- **Grassland/woodland edge:** grasses, wildflowers, hedgerow shrubs, scattered trees and pollinator habitat.
- **Urban/abandoned lots:** cracks and disturbed soil, opportunistic weeds, vines, planted remnants, debris and localized contamination.
- **Desert/arid scrub:** sparse drought-adapted ground cover, dry litter, specialized shrubs and slow regeneration.

These are habitat profiles, not a promise that every plant species appears in every world. The content roster remains data-driven.

## 5. Seasonal and climate transitions

The shared World Clock drives seasonal state. Regional climate and weather determine when:
- leaves fall or return;
- grasses/herbs become dormant or regrow;
- fungi fruit;
- snow covers or exposes ground vegetation;
- soil freezes, thaws or dries;
- deadwood moisture and fire risk change;
- pollinator and small-fauna activity changes.

Transitions are interval-based and deterministic. Do not run plant growth, leaf drop, fungal checks or soil updates every game tick. Unloaded regions advance through resumable summaries; nearby regions materialize only a bounded set of visible patches.

## 6. Ecological cycles and interactions

1. Plants use climate, light, water and soil suitability to grow.
2. Leaf litter and deadwood contribute organic matter through abstract decomposition intervals.
3. Fungi and decomposers use eligible litter/deadwood habitat and may yield finite harvestable resources.
4. Herbivores and small fauna use selected vegetation/habitat patches through bounded population events.
5. Pollination and seed dispersal may improve eligible plant regeneration through coarse events; no individual insect simulation is required.
6. Fire consumes eligible fuel and changes habitat condition; post-fire succession uses deterministic regional stages.
7. Flood, drought, pollution, trampling and logging alter habitat suitability.
8. Hunting, gathering and timber extraction reduce local availability and may permit recovery over time.
9. Player replanting, soil restoration, cleanup and firebreaks can improve a region.

Every transition has one authoritative owner and an idempotent event ID. Avoid circular updates in which a plant creates litter, litter creates plants, and both grant unlimited resources.

## 7. Gathering and resource accounting

Harvestable resources include selected berries/herbs, reeds/fibres, mushrooms, branches, fallen timber, saplings and crafting plants. Each patch has finite yield, harvest state, regeneration eligibility and a stable identity or deterministic region key.

- One interaction produces one canonical harvest event.
- Harvest event grants resources once, even if replayed after save/load.
- Resource drops are not also granted by block destruction unless the two are explicitly reconciled.
- Regrowth requires suitable time and environmental conditions.
- Rare resources use clear habitat and discovery rules; avoid hidden mandatory random bottlenecks.
- Poisonous/unknown food is clearly signposted through in-game discovery systems and is never based on real-world identification expertise.

## 8. Fire, weather and disturbance

Ground cover, dry litter, shrubs and deadwood contribute to a bounded regional fuel profile. Fire spread and damage remain owned by the environmental hazard service. Forest-floor ecology receives validated disturbance events and updates habitat summaries; it does not run its own competing fire simulation.

Rain, snow, wind, drought, flood and temperature influence moisture and recovery. Firebreaks, wet ground, cleared paths and player-built barriers may modify spread only through explicit hazard rules. Burnt ground does not instantly become fertile or regenerate a mature forest.

## 9. Player changes and protection

Player actions can clear vegetation, collect deadwood, fell trees, plant seeds/saplings, build paths, farm, burn controlled areas, restore soil and protect habitats. Each change increments a region/patch revision and persists.

- Player-placed crops, gardens, landscaping and claimed structures use ownership/override metadata.
- Wild regrowth must not overwrite player construction, roads, farms or deliberately cleared land without an explicit opt-in rule.
- Reforestation is possible but uses suitable species, season, water and time.
- Abandoned player modifications may only change under an explicit world rule; no silent rollback.

## 10. Performance and persistence model

- Store region-level habitat summaries and sparse stable identities for significant patches, deadwood and player modifications.
- Use deterministic seeds derived from world, region, patch and species identity.
- Evaluate only on interval boundaries or meaningful events.
- Materialize bounded visual blocks/patches near active players or on interaction.
- Use aggregate distant wildlife and plant populations; instantiate only a capped number of nearby actors.
- No entity per leaf, root, grass blade, mushroom mycelium segment, moss patch or insect.
- No per-tick global scan, no unbounded block edits, and no unbounded physics.
- Persist last evaluation cursor, patch revision, harvest ledger and seed lineage.
- Interrupted catch-up must resume without duplicating yields, growth or disturbance.

## 11. Java/Bedrock parity

The shared contract defines habitat layer, patch identity, species profile, soil/moisture bands, growth/decay stage, harvest event and canonical resource outcome. Java and Bedrock may use different block/structure/entity presentation. Parity is measured by equivalent state transitions, harvest conservation, persistence and player-visible gameplay—not identical visuals or internal APIs.

Stable Bedrock APIs only; experimental APIs remain disabled. Every target-specific claim requires an executable proof on the pinned runtime.

## 12. Proposed acceptance gates

All gates start as **not_run**:
- **FF-01:** Each supported biome resolves a valid forest-floor habitat profile.
- **FF-02:** Canopy/shade, soil, moisture, temperature and season influence eligible vegetation consistently.
- **FF-03:** Leaf litter, needles, moss and deadwood transitions are deterministic and bounded.
- **FF-04:** Fallen logs preserve tree origin and cannot duplicate timber yields.
- **FF-05:** Gathering is finite, idempotent and conserved across save/unload/reload.
- **FF-06:** Fire/flood/drought disturbances update ecology through the authoritative hazard service.
- **FF-07:** Player paths, builds, farms and cleared patches are protected by override rules.
- **FF-08:** Distant regions advance without per-tick entities or global block scans.
- **FF-09:** Dense/old-growth and regenerating forests stay within measured block/entity/memory budgets.
- **FF-10:** Java and Bedrock produce equivalent canonical ecology and harvest outcomes within approved tolerances.

## 13. Open decisions

Exact species and plant roster, patch dimensions, soil bands, growth and decomposition intervals, resource yields, seasonal curves, fire fuel contribution, pollination depth, deadwood interaction, first-playable boundary, accessibility cues, target API feasibility and performance budgets remain unresolved. These values must not be guessed or treated as approved.

## 14. Implementation boundary

Design specification only. No vegetation assets, biome generation, ecology code, playable world, runtime test or performance measurement is claimed. This long-term design does not expand the first playable abandoned-town slice or approve the project manifest.
