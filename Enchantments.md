Enchantments are placed under the `data/namespace/pmmo/enchantments/` folder of your datapack.  These configurations let you define what experience is required to use specific enchantments regardless of the item it is on.

## Example and Format
example `data/minecraft/pmmo/enchantments/unbreaking.json`
```json5
{
  "1": { //the level of the enchantment that the following skills apply to.
    "mining": 10,
    "smithing": 5
  },
  "2": {
    "mining": 20,
    "magic": 5
  },
  "3":{
    "magic": 40
  }
}
```
In this example the unbreaking enchantment requires 10 levels in mining and 5 levels in smithing to use.  Level 2 unbreaking requires 20 levels in mining and 5 levels in magic.  Level 3 Unbreaking requires 40 levels in magic.

If you have an enchantment from another mod, be sure to nest it under the proper namespace folder.  Unlike other areas of pmmo's config, there is no "isTagOf" for enchantments.  for example "thermal:holding" would be under `data/thermal/pmmo/enchantments/holding.json`