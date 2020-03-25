Bookshelf makes many additions to the loot table system. These changes are intended for mod authors however they can also be used by data packs.

## Quick Links
- [Loot Conditions](https://github.com/Darkhax-Minecraft/Bookshelf/wiki/Loot-Tables#loot-conditions)

## Loot Conditions
Bookshelf adds several new loot conditions which may be used while the mod is present.

### bookshelf:check_biome_tag (5.2.5+)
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

### bookshelf:check_dimension (5.2.5+)
This condition checks if the loot is being generated within a given dimension.

**Example:**
```json
{
  "condition": "bookshelf:check_dimension",
  "dimension": "minecraft:the_nether"
}
```

### bookshelf:check_village (5.2.5+)
This condition checks if the loot is being generated within the bounds of a village.

**Example:**
```json
{
  "condition": "bookshelf:check_village"
}
```

### bookshelf:check_raid (5.2.5+)
This condition checks if the loot is being generated within the bounds of an active raid.

**Example:**
```json
{
  "condition": "bookshelf:check_raid"
}
```

### bookshelf:slime_chunk (5.2.5+)
This condition checks if the loot is being generated within a slime chunk.

**Example:**
```json
{
  "condition": "bookshelf:slime_chunk"
}
```

### bookshelf:check_structure (5.2.5+)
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

### bookshelf:check_redstone_power (5.2.5+)
This condition allows you to check if the position the loot ie being generated at has been powered by redstone. An optional min and max value can be specified to limit the range of signal strengths accepted. The default range is 1 to 15 and is an inclusive range.

**Example:**
```json
{
  "condition": "bookshelf:check_redstone_power"
}
```

**Example 2:**
```json
{
  "condition": "bookshelf:check_redstone_power",
  "min": 9,
  "max": 12
}
```