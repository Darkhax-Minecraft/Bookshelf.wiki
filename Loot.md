## Contents
- [Loot Conditions](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#loot-conditions)
  - [In Biome Tag](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#check-biome-tag)
  - [In Dimension](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#check-dimension)
  - [In Village](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#check-for-village)
  - [Active Raid](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#check-for-raid)
  - [In Slime Chunk](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#check-for-slime-chunk)
  - [Redstone Power](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#check-redstone-power)
- [Loot Modifiers](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#global-loot-modifiers)
  - [Clear Loot](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#clear-items)
  - [Apply Silk Touch](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#apply-silk-touch)
  - [Convert Table](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot#convert-to-different-table)

## Loot Conditions
Bookshelf adds several new loot conditions which may be used while the mod is present.

### Check Biome Tag
**Only In:** 5.2.5+    
This condition checks if the loot is being generated within a biome that has a specified biome dictionary tag. Biome tags are defined by MinecraftForge and are generally all upper cased strings.

This is a list of all the biome tags included with Forge by default.
`
SNOWY, BEACH, SAVANNA, MESA, RARE, SPOOKY, WET, SPARSE, MOUNTAIN, DRY, RIVER, MAGICAL, NETHER, WATER, DENSE, JUNGLE, SANDY, OCEAN, HILLS, HOT, FOREST, MUSHROOM, OVERWORLD, PLATEAU, PLAINS, SWAMP, END, COLD, DEAD, MODIFIED, VOID, LUSH, CONIFEROUS, WASTELAND
`

**Example:**
```json
{
  "condition": "bookshelf:check_biome_tag",
  "tag": "OCEAN"
}
```

### Check Dimension
**Only In:** 5.2.5+    
This condition checks if the loot is being generated within a given dimension.

**Example:**
```json
{
  "condition": "bookshelf:check_dimension",
  "dimension": "minecraft:the_nether"
}
```

### Check For Village
**Only In:** 5.2.5+    
This condition checks if the loot is being generated within the bounds of a village.

**Example:**
```json
{
  "condition": "bookshelf:check_village"
}
```

### Check For Raid
**Only In:** 5.2.5+    
This condition checks if the loot is being generated within the bounds of an active raid.

**Example:**
```json
{
  "condition": "bookshelf:check_raid"
}
```

### Check For Slime Chunk
**Only In:** 5.2.5+    
This condition checks if the loot is being generated within a slime chunk.

**Example:**
```json
{
  "condition": "bookshelf:slime_chunk"
}
```

### Check For Structure
**Only In:** 5.2.5+    
This condition checks if the loot is being generated within the bounds of a structure. Vanilla structure names tend to be all lower case. Modded structures tend to be prefixed with the mod id.

This is a list of all vanilla structure names.
`
mansion, desert_pyramid, buried_treasure, igloo, stronghold, monument, pillager_outpost, fortress, shipwreck, swamp_hut, village, endcity, ocean_ruin, mineshaft, jungle_pyramid
`

**Example:**
```json
{
  "condition": "bookshelf:check_structure",
  "structure": "desert_pyramid"
}
```

### Check Redstone Power
**Only In:** 5.2.5+    
This condition allows you to check if the position the loot ie being generated at has been powered by redstone. An optional min and max value can be specified to limit the range of signal strengths accepted. The default range is 1 to 15 and is an inclusive range.

**Example: If Redstone Power is exactly 5**
```json
{
  "condition": "bookshelf:check_redstone_power",
  "value": 5
}
```

**Example 2: Redstone Power is 5 or greater**
```json
{
  "condition": "bookshelf:check_redstone_power",
  "value": {
    "min": 5
  }
}
```

**Example 3: Redstone Power is 5 or lower**
```json
{
  "condition": "bookshelf:check_redstone_power",
  "value": {
    "max": 5
  }
}
```

**Example 4: Redstone Power is between 5 and 10**
```json
{
  "condition": "bookshelf:check_redstone_power",
  "value": {
    "min": 5,
    "max": 10
  }
}
```

## Global Loot Modifiers
Bookshelf adds several new global modifier types which can be used while the mod is present.

### Clear Items
**Only In:** 5.2.5+    
This modifier will completely remove all drops from the table.

**example**
```json
{
  "type": "bookshelf:clear"
}
```

### Apply Silk Touch
**Only In:** 5.2.5+    
This modifier will apply silk touch if it did not already exist.

**example**
```json
{
  "type": "bookshelf:silk_touch"
}
```

### Convert To Different Table
**Only In:** 5.2.5+    
This modifier will convert each item dropped into the result of another loot table.

**example**
```json
{
  "type": "bookshelf:convert",
  "table": "minecraft:chests/simple_dungeon",
  "chance": 0.05
}
```
