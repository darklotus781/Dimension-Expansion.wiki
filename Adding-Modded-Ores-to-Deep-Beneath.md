# Adding Modded Ores to the Deep Beneath

Dimension Expansion allows you to include ores from other mods in the **Deep Beneath** dimension using datapack tags.
This document explains how to find those ores, reference them correctly, and adjust them if they don’t appear as expected.

---

## File Locations in Datapacks

To add ores, you edit:

```
data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/modded_ores.json
```

By default, this file is empty or non-existent, you typically use a mod like KubeJS or make a datapack to add this file to your pack. Add placed feature IDs from other mods here.

Example:

```json
{
  "replace": false,
  "values": [
    "mekanism:ore_fluorite_normal",
    "forbidden_arcanus:arcane_crystal_ore"
  ]
}
```

---

## How to Find Placed Features in Other Mods

Most mods provide **placed features** (not just blocks) for their worldgen. These are JSON files under:

```
data/<modid>/worldgen/placed_feature/
```

You can often browse them on the mod’s GitHub or by opening the mod JAR with a zip tool.

### Example: Mekanism

* Repo: [[Mekanism GitHub](https://github.com/mekanism/Mekanism/tree/1.21.x/src/datagen/generated/mekanism/data/mekanism/worldgen/placed_feature)](https://github.com/mekanism/Mekanism/tree/1.21.x/src/datagen/generated/mekanism/data/mekanism/worldgen/placed_feature)
* File: `ore_fluorite_normal.json`
* ID: `mekanism:ore_fluorite_normal`

### Example: Forbidden Arcanus

* Repo: [[Forbidden Arcanus GitHub](https://github.com/stal111/Forbidden-Arcanus/tree/1.21.x/src/generated/resources/data/forbidden_arcanus/worldgen/placed_feature)](https://github.com/stal111/Forbidden-Arcanus/tree/1.21.x/src/generated/resources/data/forbidden_arcanus/worldgen/placed_feature)
* File: `arcane_crystal_ore.json`
* ID: `forbidden_arcanus:arcane_crystal_ore`

---

## Why Some Ores Don’t Appear

Each placed feature defines its own **placement rules**:

* **Count** (veins per chunk)
* **Height range**
* **Spread**
* **Biome filters**

If the Deep Beneath doesn’t match those conditions, the ore may never spawn. Example: Mekanism’s fluorite only spawns between Y -32 and 48 in the overworld.

---

## Overriding Placement for the Deep Beneath

To make ores spawn across the whole Deep Beneath, create a new placed feature in your datapack that reuses the mod’s configured feature but with new rules.

### Example: Mekanism Fluorite

```json
// data/dimension_expansion/worldgen/placed_feature/ore_fluorite_deep_beneath.json
{
  "feature": "mekanism:ore_fluorite",
  "placement": [
    { "type": "minecraft:count", "count": 24 },
    { "type": "minecraft:in_square" },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "min_inclusive": { "absolute": -64 },
        "max_inclusive": { "absolute": 320 }
      }
    },
    { "type": "minecraft:biome" }
  ]
}
```

Then reference your new feature in the tag:

```json
{
  "replace": false,
  "values": [
    "dimension_expansion:ore_fluorite_deep_beneath"
  ]
}
```

### Example: Forbidden Arcanus Arcane Crystal

```json
// data/dimension_expansion/worldgen/placed_feature/arcane_crystal_deep_beneath.json
{
  "feature": "forbidden_arcanus:arcane_crystal_ore",
  "placement": [
    { "type": "minecraft:count", "count": 20 },
    { "type": "minecraft:in_square" },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "min_inclusive": { "absolute": -64 },
        "max_inclusive": { "absolute": 320 }
      }
    },
    { "type": "minecraft:biome" }
  ]
}
```

And add it to the tag:

```json
{
  "replace": false,
  "values": [
    "dimension_expansion:arcane_crystal_deep_beneath"
  ]
}
```

---

## Tips for Pack Makers

* Always reference **placed features**, not configured features or blocks.
* Use `/placefeature <id>` in-game to test if a feature is valid.
* Use `/reload` after changing datapacks to apply edits.
* To debug, temporarily increase `count` and widen the `height_range`.

---

By combining tags and datapack overrides, you can bring any modded ore into the Deep Beneath dimension with full control over how and where it spawns.