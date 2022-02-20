# [WIP]
# Items
Many of Copper Pot's foods interact with status effects the player may possess at the time of consumption. Check [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) in-game to see their recipes!
## Meringues
Meringues (somewhat inconsistently) are themed around intensification of effects.

| Item | Intensifies/Extends |  Notes |
| ---- | ----------- |  ----- |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/raw_meringue.png) Raw Meringue | N/A | May grant Hunger upon consumption. Undercooked eggs are risky business |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/meringue.png) Meringue | N/A | Crunchy. |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/tropical_meringue.png) Tropical Meringue | Agility, Spitting |  Requires [Atmospheric](https://www.curseforge.com/minecraft/mc-mods/atmospheric) and [Neapolitan](https://www.curseforge.com/minecraft/mc-mods/neapolitan) to be craftable. |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/mint_meringue.png) Mint Bark Meringue | Berserking, Sugar Rush | Requires [Neapolitan](https://www.curseforge.com/minecraft/mc-mods/neapolitan) to be craftable. | 
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/carrot_cupcake.png) Carrot Cupcake | Jump Boost | Smells like springtime. | 
## Effect Extenders
### Seasonal Agars
Seasonal agars are cooked from ingredients that loosely correspond to their growing season, as well as kelp. They have a chance to extend certain associated effects by either 10 or 20 seconds. Note that what they extend can be [configured](https://github.com/davidjjung/copperpot/wiki/Technical-Details#config-), and may include effects from other mods.
| Item | Extends (by default) |
| ---- | ----- |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/autumnal_agar.png) Autumnal Agar | Resistance, [Nourished](https://github.com/vectorwing/FarmersDelight/wiki/Effects#nourishment), Absorption, Persistence |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/brumal_agar.png) Brumal Agar | [Comfort](https://github.com/vectorwing/FarmersDelight/wiki/Effects#comfort), Invisibility, Fire Resistance, Slow Falling | 
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/vernal_agar.png) Vernal Agar | Regeneration, Jump Boost, Haste, Vibing (from [Upgrade Aquatic](https://www.curseforge.com/minecraft/mc-mods/upgrade-aquatic)) |
| ![](https://github.com/davidjjung/copperpot/blob/master/src/main/resources/assets/copperpot/textures/item/aestival_agar.png) Aestival Agar | Relief (from [Atmospheric](https://www.curseforge.com/minecraft/mc-mods/atmospheric)), Night Vision, Water Breathing, Strength |
### Others
Fragrant Pork Sandwich, Spiced Apple Jam
(wait dang, I removed maple bacon fudge and adzuki paste so these are all that's left lol)

## Oddballs
### Sourdough
When consumed, the player is cleared of all status effects, and summons tamed creepies (from [Savage & Ravage](https://www.curseforge.com/minecraft/mc-mods/savage-and-ravage)) around themselves. Each creepie will be imbued with one effect according to whatever the player had.
 * Ex) If somebody consumes sourdough with Mining Fatigue, Wither, and Speed III, they will summon three creepies, each with one of the effects.

### Creeping Yogurt
An explosion will occur at the player's location upon consumption, rocketing them upwards and forwards at a somewhat risky trajectory. The more active effects the player possesses at a given time, the larger the consequence. The player is also cleared of all effects; those will be left behind in a little cloud where the player blasted off.
* Fun fact: consuming sourdough or creeping yogurt makes a relatively unexpected noise. I cannot legally advise you to take advantage of this around other players in order to cause chaos.

### Mooncake
The player acquires the Harmony effect; the duration of this is determined by the phase of the moon, as well as the time of day. The closer to midnight and a full moon the mooncake is eaten, the duration will be.

### Guardian Puffcake
If the player is "wet" in some capacity (usually by standing in rain, water, or a bubble column), they are healed for x hearts depending on how many negative status effects they possess at the time. This can be particularly useful when conquering ocean monuments, and, well, other use cases may be in short order, eheh.

### Royal Jelly
If the player is poisoned, eating a royal jelly will revert it to Regeneration I (regardless of the original Poison level), albeit with a shorter duration.

Alternatively, if this is fed to a bee, it will acquire Absorption, Speed, and Resistance, as well as regaining its stinger if it happened to be missing it. Royal jelly will also reduce the amount of time required to grow baby bees by a large amount.

***
*(For info on Baked Alaska slices, check out the entry on the Baked Alaska.)*

# Blocks
Meringue Blocks
Baked Alaskas