This is the third alpha and revolves around one key feature, Datapacks.  All of the configs from `config/pmmo/` have been removed.

## Datapack structure
```
data/namespace/pmmo/
  items/
  blocks/
  entities/
  biomes/
  dimensions/
  players/
  skills.json
  perks.json
```
now your files will simply be `dirt.json` and the folder you put them in holds the namespace for the mod for that item.

what follows is the format for each of the configs

### Items, Blocks, and Entities
```json
{
  "xp_values": {
    "BLOCK_BREAK": {
      "skill": 1,
      "skill2": 2
    },
    "DEAL_MELEE_DAMAGE": { "combat": 15 }
  },
  "bonuses": {
    "WORN": {
      "skill": 0.5,
      "skill2": 2.1
    },
    "HELD": {"skill": 1.5}
  },
  "requirements": {
    "skill": 10,
    "skill2": 15
  },
  "nbt_requirements": [
    {"NBT logic entry":"see NBT Compat wiki for details"}
  ],
  "salvage": {
    "modid:name": {
      "baseChance": 0.25,
      "chancePerLevel": {
        "skill": 0.01,
        "otherskill": 0.25
      },
      "levelReq": {
        "skill": 30
      }
      "maxChance": 1.0,
      "xpPerItem": {
        "skill": 10
      },
      "salvageMax": 1
    },
    "modid:othername": {
      "salvage":"data"
    }
  }
}
```
Note that every root key (eg. "xp_values", "salvage", etc) is optional.  For example if you are not using NBT for this item, there is no need to have a blank `"nbt_requirements": []`.  you can't salvage entities, so that section can be omitted.
