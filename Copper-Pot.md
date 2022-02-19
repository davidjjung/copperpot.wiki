# What is the Copper Pot?
**This little guy!** ![](https://cdn.discordapp.com/attachments/526150195873054731/944622153637171220/copper_pot_block_1.png)

The Copper Pot is meant to serve as a quirky utility item, and holds various trade-offs relative to the [Cooking Pot](https://github.com/vectorwing/FarmersDelight/wiki/Cooking-Pot) from [Farmer's Delight](https://www.curseforge.com/minecraft/mc-mods/farmers-delight). It also needs a heat source (specifically blocks within the tag `farmersdelight:heat_sources`) in order to properly function. Like their real-life counterparts, their ability to evenly and quickly heat things makes them a specialty in the kitchen.

## Attributes ![](https://cdn.discordapp.com/attachments/526150195873054731/944624828546162778/writable_book.png)
### Crafty
Intuitively enough, the pot is crafted with copper ingots, bricks, and a stone shovel. Note that unlike the cooking pot, it is not assumed to have water in its recipes. This makes it a relatively difficult endeavor to cook traditional soups/stews, but enables access to wholly new items.

### Speedy
For specific recipes, the copper pot enhances the **speed** at which they will cook, as well as their **output counts**. They may need an unconventional extra ingredient in order to produce additional items:

![](https://cdn.discordapp.com/attachments/526150195873054731/943549860173479954/unknown.png)
* Ex) Two tomatoes and an onion will produce two tomato sauce bowls at a time.

### Short-Stacked
The copper pot is a bit smaller than the cooking pot. (But it still has a lot of heart!) As a result, it only has three recipe slots, and can only carry up to 16 meals at a time.

### Conductive
The copper pot's cooking can be toggled with a redstone signal. Using a redstone clock, you can ensure that a certain recipe's status effect will remain activated in the pot's radius indefinitely.

## Leaching ![](https://cdn.discordapp.com/attachments/526150195873054731/944627250349899786/poison.png)
### Effects Abound
When making certain acidic types of recipes, copper pots may leach toxic compounds into what they're cooking. This is roughly translated into the mod by having many different recipes cause entities in the surrounding area to acquire certain status effects while the pot is active. This can prove very useful for trapping other players using redstone contraptions, as well as giving mobs certain status effects. With enough work, you can crudely mimic the benefits of a beacon across your entire base!

Every food can trigger a different effect cloud while being cooked up; not all of them are necessarily negative. Mousing over the bubbles in the JEI recipe GUI will show you the associated status effect, if there is one.

### Fume Inhibitors
Currently there are two blocktags that can influence the leaching radius of an active copper pot: `fume_inhibitors`, and `partial_fume_inhibitors`. When blocks from either of these are placed within a small distance of the copper pot, they will actively absorb an amount of the fumes, making it slightly less dangerous to cook tomato sauce in the kitchen.
* Blocks belonging to the `partial_fume_inhibitors` tag will restrict leaching to a 1x1x2 box around the pot.
* Blocks belonging to the `fume_inhibitors` tag will completely negate all leaching. Good luck finding them, though!