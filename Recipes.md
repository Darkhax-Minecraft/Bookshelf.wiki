# Content
- [Recipe Types](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#recipe-types)
  - [Shaped Damage Recipe](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#shaped-damage-recipe)
  - [Shapeless Damage Recipe](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#shapeless-damage-recipe)
- [Ingredients](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#ingredients)
  - [Mod ID](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#mod-id)
  - [Any Hoe](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#any-hoe)
  - [Any Pickaxe](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#any-pickaxe)
  - [Any Axe](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#any-axe)
  - [Any Shovel](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#any-shovel)
  - [Any Sword](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Recipes#any-sword)

# Recipe Types
Bookshelf expands the vanilla data pack specification to include several new types of recipes. As long as Bookshelf is installed you can use these recipe types in your mods, mod packs, data packs, maps, and servers.

## Shaped Damage Recipe
**Only in:** 5.6.37+    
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
**Only in:** 5.6.37+    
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

# Ingredients
Bookshelf expands the vanilla data pack specification to include several new types of ingredients. As long as Bookshelf is installed you can use these recipe types in your mods, mod packs, data packs, maps, and servers.

## Mod ID
**Only in:** 5.6.39+
This ingredient can be used to accept any item from a specific mod. This is done by checking the namespace of the item and comparing it against the provided modid. The namespace is the text before the colon character in the item ID.

```json
{
  "type": "bookshelf:modid",
  "modid": "darkutils"
}
```

## Any Hoe
**Only in:** 5.6.37+    
This ingredient can be used as a stand in for any hoe item. It will check if the item is defined as a hoe in the code. If it is not a fallback check for the `forge:hoes` or `forge:tools/hoes` item tag will be done.

```json
{
  "type": "bookshelf:any_hoe"
}
```

## Any Pickaxe
**Only in:** 5.6.37+    
This ingredient can be used as a stand in for any pickaxe item. It will check if the item is defined as a pickaxe in the code. If it is not a fallback check for the `forge:pickaxes` or `forge:tools/pickaxes` item tag will be done.

```json
{
  "type": "bookshelf:any_pickaxe"
}
```

## Any Axe
**Only in:** 5.6.37+    
This ingredient can be used as a stand in for any axe item. It will check if the item is defined as an axe in the code. If it is not a fallback check for the `forge:axes` or `forge:tools/axes` item tag will be done.

```json
{
  "type": "bookshelf:any_axe"
}
```

## Any Shovel
**Only in:** 5.6.37+    
This ingredient can be used as a stand in for any shovel item. It will check if the item is defined as a shovel in the code. If it is not a fallback check for the `forge:shovels` or `forge:tools/shovels` item tag will be done.

```json
{
  "type": "bookshelf:any_shovel"
}
```

## Any Sword
**Only in:** 5.6.37+    
This ingredient can be used as a stand in for any sword item. It will check if the item is defined as a sword in the code. If it is not a fallback check for the `forge:swords` or `forge:tools/swords` item tag will be done.

```json
{
  "type": "bookshelf:any_sword"
}
```