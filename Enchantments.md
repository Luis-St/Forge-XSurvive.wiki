# Enchantments
## Multi Drop
### Properties
Max level: 1\
Enchantable items: all Tools\
Tradeable: false\
Discoverable: false\
Treasure: true\
Golden book level: 2
### Usage
When a Block is destroyed by an Item with this Enchantment,\
the Block's loot will be multiplied by the enchantment level.
## Ender Slayer
### Properties
Max level: 5\
Enchantable items: Sword, Axe\
Not compatible with: Bane of Arthropods, Impaling, Sharpness, Smite\
Tradeable: true\
Discoverable: true\
Golden book level: 6
### Usage
When an End Entity is hit by an Item with this Enchantment,\
the damage will be multiplied by 2.5.\
End Entities: Ender Man, Endermite and Shulker
## Frost Aspect
### Properties
Max level: 2\
Enchantable items: Sword\
Not compatible with: Fire Aspect, Thunderbolt\
Tradeable: true\
Discoverable: true\
Golden book level: 3
### Usage
When an Entity is hit by an Item with this Enchantment, the hit Entity gets the Forst Effect,\
the duration of the Effect is calculated as follows:\
`100 * frostAspectLevel`
## Poison Aspect
### Properties
Max level: 2\
Enchantable items: Sword\
Not compatible with: Thunderbolt\
Tradeable: true\
Discoverable: true\
Golden book level: 3
### Usage
When an Entity is hit by an Item with this Enchantment, the hit Entity gets the Potion Effect,\
the duration of the Effect is calculated as follows:\
`100 * poisonAspectLevel`
## Experience
### Properties
Max level: 4\
Enchantable items: Sword, Bow, Crossbow, all Tools\
Tradeable: true\
Discoverable: true\
Golden book level: 5
### Usage
When a Block is destroyed by an Item with this Enchantment,\
the experience dropped by the Block will be modified as follows: \
`(experience * ((experienceLevel + 1) * ((experienceLevel * 2) + fortuneLevel))) * (multiDropLevel + 1)`\
\
When an Entity is killed by an Item with this Enchantment,\
the experience dropped by the Entity will be modified as follows: \
`experience * ((experienceLevel + 1) * ((experienceLevel * 2) + lootingLevel))`
## Smelting
### Properties
Max level: 1\
Enchantable items:\
Not compatible with: Fortune, Silk Touch, Blasting\
Tradeable: false\
Discoverable: true\
Treasure: true
### Usage
When a Block is destroyed by an Item with this Enchantment,\
the Block drops it's furnace smelting result.
## Curse of Breaking
### Properties
Max level: 1\
Enchantable items: Sword, Shield, Bow, Crossbow, all Tools, vanilla Armor pieces\
Curse: true\
Tradeable: true\
Discoverable: true\
Treasure: true
### Usage
If an Item has this Enchantment the Item will be damaged every 5 seconds,\
the damage is calculated as follows:\
`breakingCurseLevel * 2`
## Curse of Harming
### Properties
Max level: 1\
Enchantable items: Sword, Bow, Crossbow\
Curse: true\
Tradeable: true\
Discoverable: true\
Treasure: true
### Usage
When a Entity is hit by an Item with this Enchantment,\
the damage from the hit Entity is reflected back to the attacker.\
The reflected damage is calculated as follows:\
`(amount / 2) * harmingCurseLevel`
## Void Walker
### Properties
Max level: 1\
Enchantable items: Boots\
Not compatible with: Depth Strider, Frost Walker\
Tradeable: false\
Discoverable: false\
Treasure: true
### Usage
If an Entity wears boots with this Enchantment, this Entity is be able to fly.\
If a player is sneaking while flying the he will slowly float down.
## Growth
### Properties
Max level: 5\
Enchantable items: vanilla Armor pieces\
Tradeable: true\
Discoverable: true\
Golden book level: 6
### Usage
When a Entity is wearing a Armor with this Enchantment,\
the entities health will be increased by the sum enchantment levels of all armor pieces.
## Blasting
### Properties
Max level: 4\
Enchantable items: all Tools\
Not compatible with: Silk Touch, Smelting\
Tradeable: true\
Discoverable: true\
Golden book level: 5
### Usage
When a Block is destroyed by an Item with this Enchantment,\
an explosion occurs at the position of the destroyed Block.\
The strength of the explosion is calculated as follows:\
`2 * (blastingLevel + 1)`
## Thunderbolt
### Properties
Max level: 1\
Enchantable items:\
Not compatible with: Fire Aspect, Knockback, Frost Aspect, Poison Aspect\
Tradeable: true\
Discoverable: true
### Usage
When an Entity is hit by an Item with this Enchantment,\
a lightning strikes at the position of the Entity.
## Void Protection
### Properties
Max level: 4\
Enchantable items:\
Not compatible with: Blast Protection, Feather Falling, Fire Protection, Projectile Protection, Thorns\
Tradeable: false\
Discoverable: false\
Treasure: true\
Golden book level: 5\
Upgradeable: true\
Upgrade level: 4
### Usage
When a Entity is wearing an Elytra with this Enchantment\
and the Entity takes void damage, the Damage will be reduced and calculated as follows:\
`1 - (voidProtectionLevel * 0,2)`
## Harvesting
### Properties
Max level: 5\
Enchantable items: Axe\
Tradeable: true\
Discoverable: true\
Golden book level: 6
### Usage
When an Entity destroys a Log Block in a Tree by an Item with this Enchantment,\
the tree will be automatically felled up to a specific height.\
The felled height will be calculated as follows:\
`harvestingLevel * 4 + (harvestingLevel / 2)`
## Replanting
### Properties
Max level: 1\
Enchantable items: Hoe\
Tradeable: true\
Discoverable: true
### Usage
When a Plant block is destroyed by an Item with this Enchantment,\
at the position of the destroyed Block a Plant will be replanted with  the lowest age.\
The following Blocks are Plant blocks:\
Wheat, Carrot, Potato, Beetroot, Sweet Berries, Cocoa Beans, Nether Wart, Sugar Cane,\
Cactus, Bamboo, Pumpkin-, Melon- and Honey Melon stem
## Aspect of The End
### Properties
Max level: 4\
Enchantable items: Sword\
Tradeable: false\
Discoverable: false\
Treasure: true\
Golden book level: 5\
Upgradeable: true\
Upgrade level: 4
### Usage
When a Item with this Enchantment is right clicked,\
the Player will be teleported in it's looking direction.\
After the teleport all Items with this Enchantment have a 1 second cooldown.\
The teleport distance is calculated as follows:\
`6.0 * aspectOfTheEndLevel`
## Explosion
### Properties
Max level: 4\
Enchantable items: Bow\
Tradeable: true\
Discoverable: true\
Golden book level: 5
### Usage
When a this Enchantment is applied on a Bow,\
the shooten arrow will explode when the arrow hits a Block
## Reaching
### Properties
Max level: 3\
Enchantable items: Sword, all Tools\
Tradeable: false\
Discoverable: false\
Treasure: true\
Golden book level: 4\
Upgradeable: true\
Upgrade level: 3
### Usage
When a this Enchantment is applied on a Sword or a Tool,\
the reach and attack range will be increased by a half Block per level
# Vanilla Enchantment Modifications
## Punch
### Modified Properties
Max level: 3
## Protection
### Modified Properties
Enchantable items: vanilla Armor pieces
## Fire Protection
### Modified Properties
Enchantable items: vanilla Armor pieces
## Blast Protection
### Modified Properties
Enchantable items: vanilla Armor pieces
## Projectile Protection
### Modified Properties
Enchantable items: vanilla Armor pieces
## Quick Charge
### Modified Properties
Max level: 3
## Thorns
### Modified Properties
Max level: 4
### Modified Usage
The damage of the Thorns Enchantment is increased,\
the damage is now calculated based on all armor pieces with the Thorns Enchantment.\
The damage is calculated as follows:\
`(0.2 * pieceThornsLevel) * armorThornsLevel`
## Impaling
### Modified Properties
Enchantable items: Sword, Axe\
Not compatible with: Bane of Arthropods, Sharpness, Smite, Ender Slayer
### Modified Usage
When an Water Entity is hit by an Item with this Enchantment,\
the damage will be multiplied by 2.5.\
Water Entities: All Fish types, Squid, Glow Squid, Guardian, Elder Guardian, Drowned and Turtle
