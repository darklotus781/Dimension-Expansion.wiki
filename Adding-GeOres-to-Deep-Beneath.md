# Adding GeOre Geodes to the Deep Beneath

The **Deep Beneath** dimension supports integration with the [[GeOre mod](https://www.curseforge.com/minecraft/mc-mods/geore)](https://www.curseforge.com/minecraft/mc-mods/geore) via datapack tags.
By default, the tag is **empty** — meaning Dimension Expansion does not add any GeOre geodes on its own.
Pack makers can then add whichever GeOre geodes they want.

---

## File Location

GeOre geodes are controlled using this tag:

```
data/dimension_expansion/tags/worldgen/placed_feature/deep_beneath/geores.json
```

---

## Adding GeOre Geodes

To add GeOre geodes, simply list the placed feature IDs inside `geores.json`. For example:

```json
{
  "replace": false,
  "values": [
    "geore:tin_geode",
    "geore:copper_geode"
  ]
}
```

This will add **tin** and **copper** geodes to the Deep Beneath.

---

## Removing All Geodes

If you want to ensure no geodes generate (the default behavior):

```json
{
  "replace": true,
  "values": []
}
```

---

## Notes for Pack Makers

* Only **placed features** go in this tag.
* GeOre provides placed features (like `geore:tin_geode`). Use those IDs directly.
* You can mix and match any GeOre geodes you want in this tag.
* Use `/reload` to apply datapack changes without restarting.

---

# Sample GeOre Geode Datapack

```
DeepBeneathGeodes/
 ├─ pack.mcmeta
 └─ data/
     └─ dimension_expansion/
         └─ tags/
             └─ worldgen/
                 └─ placed_feature/
                     └─ deep_beneath/
                         └─ geores.json
```

### `pack.mcmeta`

```json
{
  "pack": {
    "pack_format": 48,
    "description": "GeOre geodes in the Deep Beneath"
  }
}
```

### `geores.json`

```json
{
  "replace": false,
  "values": [
    "geore:tin_geode",
    "geore:copper_geode"
  ]
}
```

---

By default, Dimension Expansion adds **no GeOre geodes**.
Pack makers can enable them with simple datapack overrides.