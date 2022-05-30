This page details the configuration details for jsons placed under `/data/namespace/pmmo/items/`.  

## File Naming Convention
Like all datapack jsons, the file name corresponds to the object path under the nested namespace.  this means that `data/minecraft/pmmo/items/stone.json` corresponds to `"minecraft:stone"`.  

## Base Template
This template lists all root fields for this configuration. all fields are optional
```json
{
    "isTagFor":[],
    "xp_values":{},
    "nbt_xp_values":{},
    "requirements":{},
    "nbt_requirements":{},
    "bonuses":{},
    "nbt_bonuses":{},
    "negative_effect":{},
    "salvage":{},
    "vein_data":{}
}
```
the sections that follow will elaborate on each section

## "isTagFor": []
When this tag is used, the file naming convention is ignored.  Instead, the members of this array are used and all configurations in this file are applied to all of them.  For example, if we wanted to give the same xp value for crafting stone tools we would define
```json
"isTagFor": [
  "minecraft:stone_pickaxe",
  "minecraft:stone_shovel",
  "minecraft:stone_axe",
  "minecraft:stoen_hoe"
]
```

## "xp_values":{} and "nbt_xp_values":{}
These setting determine what xp is given for this item for specific events.  These two settings are mutually exclusive.  If you have them both it won't crash anything, but the NBT setting will always supersede the regular one.  An example default implementation for "xp_values" looks as follows:
```json
"xp_values":{
  "CRAFT": {
    "crafting": 100,
    "smithing": 55
  },
  "ENCHANT": {
    "magic": 150
  }
}
```
In this example if we craft the item we will get 100 crafting XP and 55 smithing XP.  if we enchant the item we get 150 magic XP.  if we Smelt the item we get nothing since it is not defined.  The NBT variant uses the same root=>Event structure however, instead of skills and experience there is an entirely different structure.  You can read about that structure [HERE](https://github.com/Caltinor/PMMO-and-NBT-Compat/wiki/Config-Structure-Overview)

## "requirements":{} and "nbt_requirements":{}
