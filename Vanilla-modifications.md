# Vanilla modifications
## Modifications
### Shulker box
A shulker box can be placed inside another shulker box.\
The shulker box tooltip displays the full contents of the stored inventory.
### Anvil xp cost reduction
Adding too many enchantments to an item will increase the xp cost in the anvil for the next enchantment.\
To reduce this cost, place the item alone in the anvil and you will be able to halve the repair cost for a cost of 5 xp.
### Anvil break chance reduction
Reduced the default anvil break chance from 12% to 6%.\
If a golden book is used in the anvil, the break chance is 0%.
### Monster spawner
Made the monster spawner unbreakable
### Block break speed
The block break speed has been reduced by 75%.
### Sleeping
Sleeping in bed to skip the night has been completely disabled.\
The only way to skip the night is to use the /time command.\
The bed has another use, it can be used (right-clicked) to clear the weather when it rains or thunders.\
It is possible to reset the phantom spawn after a certain amount of time by right-clicking on the bed.\
The time is based on the difficulty:
- Peaceful: 6 - 10 minecraft days
- Easy: 7 - 11 minecraft days
- Normal: 8 - 12 minecraft days
- Hard: 9 - 13 minecraft days

### Armor items
Right-clicking an armor item while wearing an armor item in the corresponding slot will swap the items.\
Note that this feature will be removed in 1.20, as it will be added by minecraft.
### Ender chest
The number of slots in the ender chest has been increased from 27 to 54.
### Entities
Increased the attributes of all entities\
**Max health**\
Sets the maximum health of the following entities to 1000:
- Ender dragon
- Wither
- Elder guardian
- Warden

The maximum health of all hostile entities is multiplied by 5.0 and the maximum health of all friendly entities is multiplied by 2.0.\
Golems are an exception. Their maximum health is also multiplied by 5.0.\
\
**Follow range**\
The follow range of all hostile entities is multiplied by 2.0.\
\
**Attack damage**\
The attack damage of all entities is multiplied by 2.0.\
\
**Armor**\
The armor strength of all entities is multiplied by 2.0.\

### Blaze
The number of fireballs that can be fired from a blaze has been increased from 1 to 3.
### Creeper
Charged creeper will be able to spawn naturally in a world.
### Spider
Spiders will be hostile to players during the day as well.
### Vex
The iron sword of the vexes will be enchanted based on the local chunk difficulty.
### Pillager
The crossbow of the pillagers will be enchanted based on the local chunk difficulty.
### Vindicator
The iron axe of the vindicators will be enchanted based on the local chunk difficulty.
### Game settings
The flight allowed game option is automatically set to true, as a false value would cause problems with the void walker enchantment.
### Lava
Lava will be able to create source blocks like water in the nether.
### World spawn
The world spawn point will be placed near a village.
### Bedrock
The bedrock that is part of the top layer in the nether can be removed by igniting tnt on the block.
### Conduit
The conduit will attack hostile entities if you use at least 30 valid blocks instead of 42.\
Increased damage range to 24 blocks in each direction, and it is based on number of blocks:
|Block count|Damage|
|:---------:|:----:|
|  30 - 41  |  4   |
|    >41    |  8   |

Doubled the range in which players get the conduit effect.\
Using the conduit with the maximum block count of 42 will also double the duration of the effect.
### Enchantment compatibility
The following enchantments are compatible with each other:
- Infinity & Mending
- Piercing & Multishot
- Loyalty & Channeling

### Punch enchantment
Increased the maximum level of punch enchantment from 2 to 3.
### Protection enchantments
Protection enchantments can be applied to the elytra
### Quick charge enchantment
Increased the maximum level of quick charge enchantment from 3 to 4.
### Thorns enchantment
Increased the maximum level of thorns enchantment from 3 to 4.\
The damage of the thorns enchantment has been increased. The damage is now calculated based on all armor items with the thorns enchantment.
### Impaling enchantment
The impaling enchantment can be applied to swords and axes to inflict 2.5 times the amount of damage to water entities.
- Cod
- Salmon
- Tropical fish
- Pufferfish
- Squid
- Glow squid
- Guardian
- Elder guardian
- Drowned
- Turtle
- Dolphin

### Evoker
The evoker can spawn 3 to 8 vexes.
### Villager trades
The number of maximum use has been quintupled if the number is not 1.\
The minimum number of cost items is limited to 85% of the base cost, and the maximum number is limited to 150%.
### Villager
Villagers with the profession nitwit can be converted back by giving them an enchanted golden apple.\
Quintupled the amount of XP required for a villager to reach the next level.
|  Level   |Old xp|New xp|
|:--------:|:----:|:----:|
|Apprentice|  10  |  50  |
|Journeyman|  70  | 350  |
|  Expert  | 150  | 750  |
|  Master  | 250  |1.250 |

### End crystal
End crystals have been made invulnerable to indirect damage and any type of projectile.
### Ender dragon
The ender dragon's xp is added directly to the player, but the logic of the mending enchantment is taken into account.\
In each battle, the ender dragon will drop the same amount of xp.\
Increased the speed at which the ender dragon regenerates health.
### Phantom
Phantoms will not burn in the sun.
### Wither
The wither can only take damage from an arrow fired from a piercing 5 crossbow.\
Reduced the wither's invulnerability spawn time to 4 seconds.
### Wither skeleton
Wither skeletons have a rare percentage to spawn with a bow.\
If wither skeletons are equipped with a bow, the bow will shoot arrows with the wither effect.\
The wither skeleton's main weapon is enchanted based on the local chunk difficulty.
### Wither skull projectile
When a target is hit by a wither skull, the shoot wither heals 10 hearts.\
The explosion that occurs when the wither skull hits a block is increased from 1 to 4.\
The duration and the amplifier of the wither effect caused by the wither skull is now based on the difficulty:
|Difficulty| Duration |Amplifier|
|:--------:|:--------:|:-------:|
|   Easy   |10 seconds|    0    |
|  Normal  |25 seconds|    1    |
|   Hard   |40 seconds|    2    |

### Zombie villager
The convention from a zombie villager to a villager requires an enchanted golden apple instead of a normal golden apple.
### Shulker box
Shulker boxes can be placed inside another shulker box.\
The full inventory is displayed in the shulker box tooltip.
### Ender eye
The eye of ender has a 40% chance of spawning an cursed eye of ender that does not point to the next stronghold.
## Dragon fight
The End Stone has been removed from the end biome.\
The crystal pillars, the spawn platform and the exit portal are still in the same positions.\
Hint: You should take some (more) blocks to the end.
### Phantom spawn
Increased the number of phantom spawn in each difficulty.
|Difficulty|Old spawns|New spawns|
|:--------:|:--------:|:--------:|
|   Easy   |  1 - 3   |  2 - 5   |
|  Normal  |  1 - 4   |  2 - 6   |
|   Hard   |  1 - 5   |  2 - 7   |

### Raid
Increased spawn rate of all raiders.
### Wither spawn
The wither cannot spawn under the following conditions:
- In the end dimension
- In the nether below 5 and between 121 and 128
- In the overworld below -59
- In a cube which is smaller than 5x4x5 (x, y, z)

## Additions
### Zombies
Spawn equipment for zombies is based on the local chunk difficulty.\
The equipment is applied to the following types of zombies: Zombie, Drowned, Husk
### Skeletons
Spawn equipment for skeletons is based on the local chunk difficulty.\
The equipment is applied to the following types of skeletons: Skeleton, Stray
### Zombiefied piglins
Spawn equipment for zombiefied piglins is based on the local chunk difficulty.
### Raid command
Vanilla's raid command has been activated.
### Fire color
The color of the fire will be the color of the fire that has been in contact.
### Sugar cane
Sugar cane can be bonemealed up to a height of 5 blocks.
### Elder guardian
The Elder Guardian will destroy any blocks that come in contact with him.
### Ender man
Ender men will be able to freeze water to reach players trying to save themselves in the water.
## Deactivations
### Chat reporting system
We have decided to disable the chat reporting system because it is inappropriate in a game like Minecraft where we have a friendly community.\
In our opinion, the chat reporting system needs to be overhauled, if you want to report players in the game, you need to remove our mod.
### Blaze
The blocking of fireballs from the blaze has been disabled.
### Ender man
The ability to trap ender mans in boats and minecarts has been disabled.
### Raiders
Raiders such as Pillagers, Vindicators, Evokers, Ravagers, and Witches cannot be trapped in boats and minecarts during a raid.
