Award Events are all the different gameplay actions that PMMO watches for and provides XP to the player for.  In all cases, the xp awarded is based on the configuration of the item/block/entity relevant to that event.  Below are all of the events in PMMO.

## Event Configuration 
Event names are used to both define when XP is awarded but also may be gated by requirements.  For more information on requirements, see HERE.  For this page they are just listed for information. for the below list it will be the name of the requirement followed by which of item/block/entity is being checked.

- **ANVIL_REPAIR:** When an Item is repaired in an anvil
  - **Requirements:** None
  - **Xp Awarded:** from repaired item config.

- **BLOCK_BREAK:** When a block is actually broken (not when it is in the process of being broken)
  - **Requirements:** `BREAK`(block)
  - **Xp Awarded:** from block config.

- **BREAK_SPEED:** Controls how fast a block can be broken and also checks requirements in advance of the block being broken
  - **Requirements:** `TOOL`(item) and `BLOCK`(block)
  - **Xp Awarded:** None

- **BLOCK_PLACE:** When a block is placed in the world
  - **Requirements:** `PLACE`(block)
  - **Xp Awarded:** from block config

- **BREATH_CHANGE:** when the player's breath increases or decreases
  - **Requirements:** None
  - **Xp Awarded:** from ServerConfig

- **BREED:** when animals are bred to make a baby animal
  - **Requirements:** `BREED`(entity)
  - **Xp Awarded:** from entity config

- **BREW:** when a potion is brewed
  - **Requirements:** None
  - **Xp Awarded:** from item config (for output item, not the materials used)

- **CRAFT:** when an item is crafted
  - **Requirements:** None
  - **Xp Awarded:** from item config

- **RECEIVE_DAMAGE:** when the player receives damage that isn't captured by any of the below events
  - **Requirements:** None
  - **Xp Awarded:** from ServerConfig

- **FROM_MOBS:** when the player receives damage from an entity that is in the "pmmo:mobs" EntityTag.
  - **Requirements:** None
  - **Xp Awarded:** from entity config

- **FROM_PLAYERS:** when the player receives damage from another player.
  - **Requirements:** None
  - **Xp Awarded:** from "minecraft:player" entity config

- **FROM_ANIMALS:** when the player receives damage from an entity that is in the "pmmo:animals" EntityTag
  - **Requirements:** None
  - **Xp Awarded:** from entity config

- **FROM_PROJECTILES:** when the player receives damage from a projectile
  - **Requirements:** None
  - **Xp Awarded:** from projectile's entity config

- **FROM_MAGIC:** when the player receives damage from a damage source marked as magic.  this is potions in vanilla, but may be used by mods
  - **Requirements:** None
  - **Xp Awarded:** from ServerConfig

- **FROM_ENVIRONMENT:** when the player takes environmental damage such as burning, cold, lightning, berry bushes, anvils, etc.
  - **Requirements:** None
  - **Xp Awarded:** from ServerConfig

- **FROM_IMPACT:** when the player takes damage from hitting things to hard such as falling or flying into a wall
  - **Requirements:** None
  - **Xp Awarded:** from ServerConfig

- **DEAL_MELEE_DAMAGE:** when the player deals melee damage that is not captured by one of the below melee events
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from ServerConfig

- **MELEE_TO_MOBS:** when the player deals melee damage to an entity in the "pmmo:mobs" EntityTag
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from entity config

- **MELEE_TO_PLAYERS:** when the player deals damage to another player
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from "minecraft:player" entity config

- **MELEE_TO_ANIMALS:** when the player deals damage to an entity in the "pmmo:animals" EntityTag
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from entity config

- **DEAL_RANGED_DAMAGE:** when the player deals damage via ranged/projectiles that is not captured by any of the below ranged events
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from Server Config

- **RANGED_TO_MOBS:** when a player deals ranged damage to an entity in the "pmmo:mobs" EntityTag
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from entity config

- **RANGED_TO_PLAYERS:** when a player deals ranged damage to another player
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from "minecraft:player" entity config

- **RANGED_TO_ANIMALS:** when a player deals ranged damage to an entity in the "pmmo:animals" EntityTag
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from entity config

- **DEATH:** when an entity dies from a player (notice that damage and death will both fire and may have different settings)
  - **Requirements:** `WEAPON`(item) and `KILL`(entity)
  - **Xp Awarded:** from entity config

- **ENCHANT:** when an item is enchanted in a crafting table
  - **Requirements:** None
  - **Xp Awarded:** from item config (the config setting will be scaled according to the max enchant level of the enchantment for every enchantment.  So if the config setting is 100 xp and you get mending, which has one level, you get 100 xp.  However, if you get Efficiency 1 which has a max of 3, you get 33 experience instead.  If both enchantments were added, you would get 133)

- **FISH:** when an item is obtained from fishing
  - **Requirements:** `TOOL`(item)
  - **Xp Awarded:** from item config

- **SMELT:** when an item is smelted
  - **Requirements:** None
  - **Xp Awarded:** from the ingredient item config

GROW
HEALTH_CHANGE
JUMP
SPRINT_JUMP
CROUCH_JUMP
WORLD_CONNECT
WORLD_DISCONNECT
HIT_BLOCK
ACTIVATE_BLOCK
ACTIVATE_ITEM
ENTITY
RESPAWN
RIDING
SHIELD_BLOCK
SKILL_UP
SLEEP
SPRINTING
SUBMERGED
SWIMMING
DIVING
SURFACING
SWIM_SPRINTING
TAMING
VEIN_MINE
DISABLE_PERK