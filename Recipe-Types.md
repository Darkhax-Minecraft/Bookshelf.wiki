Bookshelf expands the vanilla data pack specification to include several new types of recipes. As long as Bookshelf is installed you can use these recipe types in your mods, mod packs, data packs, maps, and servers.

## Shaped Damage Recipe
This recipe type is an extension of the shaped crafting recipe which does durability damage to damageable inputs rather than completely consuming them. If an item has the Unbreakable NBT tag it will be accepted but won't be damaged or consumed.

The format for this recipe is the same as the vanilla shaped recipe however there are two optional values.
- `damageAmount` - The amount of durability damage to do to input items. The default is 1 if this is not specified.
- `ignoreUnbreaking` - Whether or not the recipe should ignore the unbreaking enchantment. The default is false if this is not specified.

```json
{
  "type": "bookshelf:crafting_shaped_with_damage",
  "damageAmount": 8,
  "ignoreUnbreaking": false,
  "pattern": [
    "DDD",
    "DHD",
    "DDD"
  ],
  "key": {
    "D": {
      "item": "minecraft:dirt"
    },
    "H": {
      "item": "minecraft:iron_hoe"
    }
  },
  "result": {
    "item": "minecraft:farmland",
    "count": 8
  }
}
```

## Shapeless Damage Recipe
This recipe type is an extension of the shapeless crafting recipe which does durability damage to damageable inputs rather than completely consuming them. If an item has the Unbreakable NBT tag it will be accepted but won't be damaged or consumed.

The format for this recipe is the same as the vanilla shapeless recipe however there are two optional values.
- `damageAmount` - The amount of durability damage to do to input items. The default is 1 if this is not specified.
- `ignoreUnbreaking` - Whether or not the recipe should ignore the unbreaking enchantment. The default is false if this is not specified.

```json
{
  "type": "bookshelf:crafting_shapeless_with_damage",
  "damageAmount": 2,
  "ignoreUnbreaking": false,
  "ingredients": [
    {
      "item": "minecraft:iron_sword"
    },
    {
      "item": "minecraft:bread"
    }
  ],
  "result": {
    "item": "minecraft:wheat",
    "count": 3
  }
}
```