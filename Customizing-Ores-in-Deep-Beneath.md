# Customizing Ore Generation in the Deep Beneath

The **Deep Beneath** dimension in Dimension Expansion is **fully datapack-driven**.  
This means modpack makers can easily add, remove, or replace ores simply by overriding **tags** in a datapack.

---

## File Locations

Ores are grouped using tags under:

```
data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/
```

- **`vanilla_ores.json`** → default set of vanilla ores (coal, diamond, etc).  
- **`modded_ores.json`** → empty by default; for modded ores.  
- **`all_ores.json`** → merges both vanilla + modded ores.  

The **biome modifier** that injects ores looks like this:

```json
// data/dimension_expansion/neoforge/biome_modifier/deep_beneath_ores.json
{
  "type": "neoforge:add_features",
  "biomes": "#dimension_expansion:mining_features/mining_biomes",
  "features": "#dimension_expansion:deep_beneath/all_ores",
  "step": "underground_ores"
}
```

---

## How It Works

- **Configured Feature** → defines what the ore looks like (block, size, discard chance).  
- **Placed Feature** → defines how the ore is distributed (count per chunk, height, biome filter).  
- **Tags** → group placed features together for convenience.  
- **Biome Modifier** → attaches the tag to Deep Beneath biomes at the `underground_ores` stage.  

👉 Pack makers only need to edit the **tags**, never the features or modifiers.

---

## Adding a Modded Ore

Example: add `alltheores:ore_tin` (a placed feature from AllTheOres):

```json
// data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/modded_ores.json
{
  "replace": false,
  "values": [
    "alltheores:ore_tin"
  ]
}
```

This keeps defaults and **adds tin ore**.

---

## Removing a Vanilla Ore

Example: disable emerald ore:

```json
// data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/vanilla_ores.json
// Note:  We doubled Ore Gen in the Deep Beneath, so all vanilla ores use the dimension_expansion namespace!
{
  "replace": true,
  "values": [
    "dimension_expansion:ore_coal",
    "dimension_expansion:ore_diamond",
    "dimension_expansion:ore_ancient_debris"
    // emerald omitted
  ]
}
```

---

## Removing All Vanilla Ores

If you want only modded ores:

```json
// data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/vanilla_ores.json
{
  "replace": true,
  "values": []
}
```

---

## Full Override

Advanced: completely replace `all_ores`:

```json
// data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/all_ores.json
{
  "replace": true,
  "values": [
    "dimension_expansion:ore_coal",
    "mekanism:ore_osmium",
    "alltheores:ore_silver",
    "dimension_expansion:quartz_ore"
  ]
}
```

This bypasses vanilla/modded splits.

---

## Notes for Pack Makers

- **Always reference placed features** (`worldgen/placed_feature`), not configured features.  
- If a mod doesn’t ship placed features, you’ll need to define your own `configured_feature` + `placed_feature` JSONs.  
- Use `/reload` to apply datapack changes without restarting.  
- Use `replace: false` to *add* to defaults, or `replace: true` to *override*.  

---

# Sample Datapack

A working example datapack is available here:  
[DeepBeneathExample.zip](https://lithiumcraft.com/files/DeepBeneathExample.zip)

```
DeepBeneathExample/
 ├─ pack.mcmeta
 └─ data/
     └─ dimension_expansion/
         └─ tags/
             └─ worldgen/
                 └─ placed_feature/
                     └─ deep_beneath/
                         ├─ vanilla_ores.json
                         ├─ modded_ores.json
                         └─ all_ores.json
```

Edit `vanilla_ores.json` and `modded_ores.json` to add/remove ores as needed.  
Run `/reload` in-game to apply changes.
