# Tinkers Construct Data
This page documents the properties of content in the Tinkers Construct mod, and mods which add onto it. The information on this page will directly relate to the utilities offered by the [TinkersConstructUtils] (https://github.com/Darkhax-Minecraft/Bookshelf/blob/master/src/main/java/net/darkhax/bookshelf/modutils/TinkersConstructUtils.java) that are provided by Bookshelf. This page is not intended to document the entire Tinkers Construct mod, only the parts that relevant to the TinkersConstructUtils.


## Smeltery Fuel Data
The following is a table of known fuels for the Smeltery. The Fuel Name is a human readable name that represents the fuel, and the Fluid Name is the string based ID for the actual fluid used. The Temperature is the amount of heat added by the fuel, and the Duration is the amount of ticks that 15mb of the fuel will keep the Smeltery going for.   

| Fuel Name | Fluid Name | Temperature | Duration |   
|:--------:|:-----------:|:-----------:|:-------:|   
|Lava|lava|1300|80|   
|Pyrotheum|pyrotheum|5000|70|   

## Material Data
The following is a list of known tool materials. The Material Name is a human readable name for the material. The material ID is a numeric ID that represents the material, this can usually be configured so only the default value will be listed. The Durability is how many uses the material has. Mining speed is how fast the material can break blocks. Harvest Level is the tier of the tool being used. Attack is the base damage for the material. Handle Modifier is the durability modifier of this material when used as a handle. 

| Material Name | Material ID | Durability | Mining Speed | Harvest Level | Attack | Handle Modifier |
| :-----------: | :---------: | :--------: | :----------: | :-----------: | :----: | :-------------: |
|Wood|0|97|350|1|0|1.0|
|Stone|1|131|400|1|1|0.5|
|Iron|2|250|600|2|2|1.3|
|Flint|3|171|525|1|2|0.7|
|Cactus|4|150|500|1|2|1.0|
|Bone|5|200|400|1|1|1.0|
|Obsidian|6|89|700|3|2|0.8|
|Netherrack|7|131|400|2|1|1.2|
|Slime|8|500|150|0|0|1.5|
|Paper|9|30|200|0|0|0.3|
|Cobalt|10|800|1400|4|3|1.75|
|Ardite|11|500|800|4|3|2.0|
|Manyullyn|12|1200|900|5|4|2.5|
|Copper|13|180|500|1|2|1.15|
|Bronze|14|550|800|2|2|1.3|
|Alumite|15|700|800|4|3|1.3|
|Steel|16|750|1000|4|4|1.3|
|Blue Slime|17|1200|150|0|0|2.0|
|Pig Iron|18|250|600|3|2|1.3|

Materials can also have projectile data. The Material Name and ID are the same as the above table. The Draw Speed is how fast the material can be drawn back, like the draw speed on a bow. The Speed is how fast projectiles of the material can move. Mass is how heavy projectiles of the material will be. Fragility is how fragile projectiles of the material are. 

| Material Name | Material ID | Draw Speed | Speed | Mass | Fragility |
| :-----------: | :---------: | :--------: | :---: | :--: | :-------: |
