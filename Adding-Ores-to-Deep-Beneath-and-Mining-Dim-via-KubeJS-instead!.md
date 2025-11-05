# Dimension Expansion Ore Generation (Alternate Method)

This page explains how custom ores are added to the **Deep Beneath** and **Mining Dimension** using KubeJS. The script `dimension_expansion_ores.js` generates data for **Configured Features**, **Placed Features**, and **Biome Modifiers** so ores from other mods can spawn naturally in these dimensions.

## Overview

* **Configured Features**: Define vein size, discard chance, and which block types the ore can replace.
* **Placed Features**: Add placement rules such as count per chunk, spread, and height range.
* **Biome Modifiers**: Attach those features to specific biomes (via tags).

This approach means you don’t hardcode ores into biomes—you just drop them into a list and the script generates everything.

### Note:  
Vanilla Ores DO NOT generate in these dimensions and need to be added as well.
Here's that example:
```javascript
{
    name: "coal_ore",
    hosts: { stone: "minecraft:coal_ore", deepslate: "minecraft:deepslate_coal_ore" },
    yMin: -64, yMax: 320, veinSize: 17, count: 25
},
{
    name: "iron_ore",
    hosts: { stone: "minecraft:iron_ore", deepslate: "minecraft:deepslate_iron_ore" },
    yMin: -64, yMax: 320, veinSize: 9, count: 60
},
{
    name: "copper_ore",
    hosts: { stone: "minecraft:copper_ore", deepslate: "minecraft:deepslate_copper_ore" },
    yMin: -64, yMax: 320, veinSize: 12, count: 16
},
{
    name: "gold_ore",
    hosts: { stone: "minecraft:gold_ore", deepslate: "minecraft:deepslate_gold_ore", netherrack: "minecraft:nether_gold_ore" },
    yMin: -64, yMax: 320, veinSize: 9, count: 8
},
{
    name: "redstone_ore",
    hosts: { stone: "minecraft:redstone_ore", deepslate: "minecraft:deepslate_redstone_ore" },
    yMin: -64, yMax: 320, veinSize: 8, count: 10
},
{
    name: "lapis_ore",
    hosts: { stone: "minecraft:lapis_ore", deepslate: "minecraft:deepslate_lapis_ore" },
    yMin: -64, yMax: 320, veinSize: 7, count: 6
},
{
    name: "diamond_ore",
    hosts: { stone: "minecraft:diamond_ore", deepslate: "minecraft:deepslate_diamond_ore" },
    yMin: -64, yMax: 320, veinSize: 8, count: 7
},
{
    name: "emerald_ore",
    hosts: { stone: "minecraft:emerald_ore", deepslate: "minecraft:deepslate_emerald_ore" },
    yMin: -64, yMax: 320, veinSize: 3, count: 4
},
{
    name: "quartz_ore",
    hosts: { stone: "dimension_expansion:quartz_ore", deepslate: "dimension_expansion:deepslate_quartz_ore", netherrack: "minecraft:nether_quartz_ore" },
    yMin: -64, yMax: 320, veinSize: 12, count: 16
},
{
    name: "ancient_debris",
    hosts: { netherrack: "minecraft:ancient_debris" },
    yMin: -64, yMax: 320, veinSize: 3, count: 2
}
```

## Example: Mekanism Fluorite

```javascript
{ 
  name: "fluorite",
  hosts: { stone: "mekanism:fluorite_ore", deepslate: "mekanism:deepslate_fluorite_ore" },
  yMin: -63, yMax: 320,
  veinSize: 12, count: 8
}
```

* **Hosts**: Fluorite replaces both `stone_ore_replaceables` and `deepslate_ore_replaceables`.
* **Height range**: Spawns anywhere between -63 and 320 Y.
* **Vein size**: Up to 12 blocks.
* **Count**: Tries up to 8 veins per chunk.

The script generates:

* `configured_feature/fluorite.json`
* `placed_feature/fluorite.json`
* `biome_modifier/fluorite_deep_beneath.json` and/or `fluorite_mining.json`

## Example: XyCraft Xychorium (Green)

```javascript
{
  name: "xychorium_green",
  hosts: { stone: "xycraft_world:xychorium_ore_stone_green", deepslate: "xycraft_world:xychorium_ore_deepslate_green" },
  yMin: -63, yMax: 320,
  veinSize: 8, count: 8
}
```

## Full Example:
```javascript
//kubejs/server_scripts/support/dimension_expansion_ores.js

//Deep Beneath Ores
const deepBeneathOres = [
    // Dimension Expansion
    {
        name: "quartz_ore",
        hosts: { stone: "dimension_expansion:quartz_ore", deepslate: "dimension_expansion:deepslate_quartz_ore" },
        yMin: -63, yMax: 320, veinSize: 12, count: 8
    },

    // XyCraft World
    {
        name: "xychorium_green",
        hosts: { stone: "xycraft_world:xychorium_ore_stone_green", deepslate: "xycraft_world:xychorium_ore_deepslate_green" },
        yMin: -63, yMax: 320, veinSize: 8, count: 8
    },

    // Mekanism
    {
        name: "fluorite",
        hosts: { stone: "mekanism:fluorite_ore", deepslate: "mekanism:deepslate_fluorite_ore" },
        yMin: -63, yMax: 320, veinSize: 12, count: 8
    }
]

// Mining ores (Stone layer, Deepslate Layer, Netherrack Layer, End Stone Layer)
const miningOres = [
    // Dimension Expansion
    {
        name: "quartz_ore",
        hosts: { stone: "dimension_expansion:quartz_ore", deepslate: "dimension_expansion:deepslate_quartz_ore" },
        yMin: -63, yMax: 320, veinSize: 8, count: 2
    },
    
    // XyCraft World
    {
        name: "xychorium_green",
        hosts: { stone: "xycraft_world:xychorium_ore_stone_green", deepslate: "xycraft_world:xychorium_ore_deepslate_green"},
        yMin: -63, yMax: 320, veinSize: 5, count: 2 },

    // Mekanism
    {
        name: "fluorite",
        hosts: { stone: "mekanism:fluorite_ore", deepslate: "mekanism:deepslate_fluorite_ore" },
        yMin: -63, yMax: 320, veinSize: 8, count: 6
    }
]

function makeTargets(hosts) {
    const targets = []
    if (hosts.stone) targets.push({ target: { predicate_type: "minecraft:tag_match", tag: "minecraft:stone_ore_replaceables" }, state: { Name: hosts.stone } })
    if (hosts.deepslate) targets.push({ target: { predicate_type: "minecraft:tag_match", tag: "minecraft:deepslate_ore_replaceables" }, state: { Name: hosts.deepslate } })
    if (hosts.endstone) targets.push({ target: { predicate_type: "minecraft:block_match", block: "minecraft:end_stone" }, state: { Name: hosts.endstone } })
    if (hosts.netherrack) targets.push({ target: { predicate_type: "minecraft:block_match", block: "minecraft:netherrack" }, state: { Name: hosts.netherrack } })
    return targets
}

function makeConfigured(ore) {
    return {
        type: "minecraft:ore",
        config: {
            size: ore.veinSize,
            discard_chance_on_air_exposure: 0.0,
            targets: makeTargets(ore.hosts)
        }
    }
}

function makePlaced(ore, prefix) {
    return {
        feature: `dimension_expansion:${prefix}${ore.name}`,
        placement: [
            { type: "minecraft:count", count: ore.count },
            { type: "minecraft:in_square" },
            {
                type: "minecraft:height_range",
                height: {
                    type: "minecraft:trapezoid",
                    min_inclusive: { absolute: ore.yMin },
                    max_inclusive: { absolute: ore.yMax }
                }
            },
            { type: "minecraft:biome" }
        ]
    }
}

function makeBiomeModifier(ore, set, prefix) {
    return {
        type: "neoforge:add_features",
        biomes: `#dimension_expansion:mining_features/${set}`,
        features: [`dimension_expansion:${prefix}${ore.name}`],
        step: "underground_ores"
    }
}

function registerOres(event, ores, set, prefix) {
    ores.forEach(ore => {
        event.json(`dimension_expansion:worldgen/configured_feature/${prefix}${ore.name}.json`, makeConfigured(ore))
        event.json(`dimension_expansion:worldgen/placed_feature/${prefix}${ore.name}.json`, makePlaced(ore, prefix))
        event.json(`dimension_expansion:neoforge/biome_modifier/dimension_expansion/${prefix}${ore.name}_${set}.json`, makeBiomeModifier(ore, set, prefix))
    })
}

ServerEvents.generateData('after_mods', event => {
    registerOres(event, deepBeneathOres, "deep_beneath_ores", "deep_beneath_")
    registerOres(event, miningOres, "mining_ores", "mining_")
})
```

* Supports both stone and deepslate variants.
* Balanced for moderate abundance across the vertical range.

## Biome Tags

Ores won’t spawn unless you define biome tags pointing at your dimension biomes. Create these in your datapack:
These do exist in the mod, you are welcome to create them locally so it "makes sense" and you can set replace to True.

```json
// data/dimension_expansion/tags/worldgen/biome/mining_features/deep_beneath_ores.json
{
  "replace": false,
  "values": [
    "dimension_expansion:deep_beneath/abandoned_mines"
  ]
}
```

```json
// data/dimension_expansion/tags/worldgen/biome/mining_features/mining_ores.json
{
  "replace": false,
  "values": [
    "dimension_expansion:mining_dimension"
  ]
}
```

These tags ensure the biome modifiers know where to inject ore features.

## Sharing and Extending

* Add more ores by appending to `deepBeneathOres` or `miningOres`.
* Adjust `yMin`, `yMax`, `veinSize`, and `count` for tuning.
* Comment out or remove ores you don’t want.
* netherrack and endstone layers only exist in the mining dimension, do not add them to the deep beneath array.

This code is meant to be shared—drop it into your modpack, tweak the ore lists, and expand your dimension’s mining variety.
Pop into our Discord and let us know if you need help or found this helpful!
