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
When a block is destroyed by an item with this enchantment, the loot from the block is multiplied by the level of the enchantment.
## Ender Slayer
### Properties
Max level: 5\
Enchantable items: Sword, Axe\
Not compatible with: Bane of arthropods, Impaling, Sharpness, Smite\
Tradeable: true\
Discoverable: true\
Golden book level: 6
### Usage
When a entity is hit by an item with this enchantment, the damage is multiplied by 2.5.\
End Entities: , Endermite and Shulker
- Ender man
- Endermite

## Frost Aspect
### Properties
Max level: 2\
Enchantable items: Sword\
Not compatible with: Fire aspect, Thunderbolt\
Tradeable: true\
Discoverable: true\
Golden book level: 3
### Usage
When an entity is struck by an item with this enchantment, the struck entity gains the frost effect, the duration of the effect calculated as follows:\
`100 * FrostAspectLevel`
## Poison Aspect
### Properties
Max level: 2\
Enchantable items: Sword\
Not compatible with: Thunderbolt\
Tradeable: true\
Discoverable: true\
Golden book level: 3
### Usage
When an entity is struck by an item with this enchantment, the struck entity receives the potion effect, with the duration of the effect calculated as follows:\
`100 * PoisonAspectLevel`
## Experience
### Properties
Max level: 4\
Enchantable items: Sword, Bow, Crossbow, all Tools\
Tradeable: true\
Discoverable: true\
Golden book level: 5
### Usage
When a block is destroyed by an item with this enchantment, the experience dropped by the block is modified as follows:\
`(Experience * ((ExperienceLevel + 1) * ((ExperienceLevel * 2) + FortuneLevel))) * (MultiDropLevel + 1)`\
\
When an entity is killed by an item with this enchantment, the experience dropped by the entity is modified as follows:\
`Experience * ((ExperienceLevel + 1) * ((ExperienceLevel * 2) + LootingLevel))`
## Smelting
### Properties
Max level: 1\
Enchantable items:\
Not compatible with: Fortune, Silk touch, Blasting\
Tradeable: false\
Discoverable: true\
Treasure: true
### Usage
When a block is destroyed by an item with this enchantment, the block drops it's furnace smelting result.
## Curse of Breaking
### Properties
Max level: 1\
Enchantable items: Sword, Shield, Bow, Crossbow, all Tools, all Armor pieces\
Curse: true\
Tradeable: true\
Discoverable: true\
Treasure: true
### Usage
When an item has this enchantment, it will take damage every 5 seconds.\
The damage is calculated as follows:\
`BreakingCurseLevel * 2`
## Curse of Harming
### Properties
Max level: 1\
Enchantable items: Sword, Bow, Crossbow\
Curse: true\
Tradeable: true\
Discoverable: true\
Treasure: true
### Usage
When an entity is hit by an item with this enchantment, the damage is reflected back to the attacking entity.\
Reflected damage is calculated as follows:\
`(Amount / 2) * HarmingCurseLevel`
## Void Walker
### Properties
Max level: 1\
Enchantable items: Boots\
Not compatible with: Depth strider, Frost walker\
Tradeable: false\
Discoverable: false\
Treasure: true
### Usage
If a entity wears boots with this enchantment, that entity can fly.\
If a player is sneaking while flying, they will slowly float down.
## Blasting
### Properties
Max level: 4\
Enchantable items: all Tools\
Not compatible with: Silk touch, Smelting\
Tradeable: true\
Discoverable: true\
Golden book level: 5
### Usage
When a block is destroyed by an item with this enchantment, an explosion occurs at the location of the destroyed block.\
The strength of the explosion is calculated as follows:\
`2 * (BlastingLevel + 1)`
## Thunderbolt
### Properties
Max level: 1\
Enchantable items:\
Not compatible with: Fire aspect, Knockback, Frost aspect, Poison aspect\
Tradeable: true\
Discoverable: true
### Usage
When an entity is hit by an item with this enchantment, a bolt of lightning strikes the entity's location.
## Void Protection
### Properties
Max level: 4\
Enchantable items: Chestplate, Elytra, Elytra Chestplate\
Not compatible with: Blast protection, Feather falling, Fire protection, Projectile protection, Thorns\
Tradeable: false\
Discoverable: false\
Treasure: true\
Golden book level: 5\
Upgradeable: true\
Upgrade level: 4
### Usage
If a entity wears an elytra with this enchantment and it takes void damage, the damage is reduced.\
Damage reduction is calculated as follows:\
`1 - (VoidProtectionLevel * 0,2)`
## Harvesting
### Properties
Max level: 5\
Enchantable items: Axe\
Tradeable: true\
Discoverable: true\
Golden book level: 6
### Usage
When a entity destroys a block of wood in a tree with an item with this enchantment, the tree is automatically cut down to a certain height.\
The felled height is calculated as follows:\
`HarvestingLevel * 4 + (HarvestingLevel / 2)`
## Replanting
### Properties
Max level: 1\
Enchantable items: Hoe\
Tradeable: true\
Discoverable: true
### Usage
When a plant block is destroyed by an item with this enchantment, a plant of the lowest age is replanted in the place of the destroyed block.\
The following blocks are plant blocks:
- Wheat
- Carrot
- Potato
- Beetroot
- Sweet berries
- Cocoa beans
- Nether wart
- Sugar cane
- Cactus
- Bamboo
- Pumpkin stem
- Melon stem
- Honey melon stem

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
When an item with this enchantment is right-clicked, the player is teleported in the direction they're looking.\
After the teleport, all items with this enchantment have a 1 second cooldown.\
The teleport distance is calculated as follows:\
`6.0 * AspectOfTheEndLevel`
## Explosion
### Properties
Max level: 4\
Enchantable items: Bow\
Tradeable: true\
Discoverable: true\
Golden book level: 5
### Usage
When applied to a bow, this enchantment causes the arrow to explode when it hits a block.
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
When applied to a sword or tool, this Enchantment increases the range by half a block per level.
## Growth
### Properties
Max level: 5\
Enchantable items: vanilla Armor pieces, Elytra Chestplate\
Tradeable: true\
Discoverable: true\
Golden book level: 6
### Usage
When a entity wears armor with this enchantment, the entities health is increased by the sum of the enchantment levels of all armor items.
