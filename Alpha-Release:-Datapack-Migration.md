This is the third alpha and revolves around one key feature, Datapacks.  All but three of the configs from `config/pmmo/` have been removed.  "skills", "perks", and "globals" (a feature of NBT Compat that's being merged) have all remained in the config/pmmo folder.  

Here's the full breakdown of what's in this release:
1. Datapacks for configuration
   1. datapack structure
   2. file formats
   3. datapack behavior 
2. Fireworks!! (yay! no text yet though)
3. Technical Changes (fixes and backend work)

### Datapacks for Configuration
As mentioned in the opening paragraph, datapacks are being used instead of json files in a config folder.  There are a few reasons for this change:
1. The rework introduced an even greater level of configurability, which caused an explosion of files under the current system.  Since users were already intimidated by the current number of files, it made sense to find a way to trim down the total file count.  Initially, the `config/pmmo` was still going to be used, but with fewer files.  This turned out to be equally worse because the files themselves became enormous, which would have been a nightmare to troubleshoot.  Since syntax errors can invalidate an entire file, this route was immediately impractical.  So a hybrid was made, where content would still be merged (you'll see what that means in 1.ii), but we still had too many files.  Keep the file count issue in mind through the next points.
2. Certain features of PMMO were already moving to datapack.  The extra chance, treasure, fishing loot, fishing enchant, and mob drops features were all custom implementations of Minecraft's loot table system.  Currently, though, there is no loot predicate for skill level, so these configs make sense.  But since this system reinvents the wheel, and MC already has a feature that handles this, the rework is going to implement a pmmo loot predicate allowing all drops to be handled by loot tables, which gives pack makers and players more consolidated control over mob drops.  Another feature moving to datapack is the level-up commands.  These will use MC Functions, which are more performant and more powerful than the current implementation.  So with datapacks already being used, it made sense to have all configuration move to datapack.
3. Datapacks themselves have two features that make them advantageous: 1. they have a load order.  2. they allow for compartmentalization.  On the topic of load order, mod datapacks (those built into the mod itself) load first, then player datapacks load.  This means that pmmo is going to load its defaults, then your player pack will load on top. So if your player pack has data that pmmo already adds, you will override the defaults, but only those which you define.  So there is no need to pour through the pmmo config to find the setting you want.  You now just set what you want in your datapack and if pmmo has a setting, it will be overwritten.  Next, we have compartmentalization.  Let's assume you play with a unique mod that you want to configure, you only need to build a datapack for the extra items from this mod.  There is no need to modify the pmmo configuration at all, unless you want to override something.  And you can have as many datapacks as you want, which is the point.  Suppose you make a datapack for each mod in your pack.  You can unload just that pack to make changes, or if you remove the mod, you don't need to go in and remove all the entries for that mod from you pack *(you wouldn't need to anyways, but if you're like me and don't like clutter, you might)*.  You only need to remove that pack.  It also makes sharing configurations easier since datapacks can be hosted on CurseForge now.
4. The last point is more for packmakers, but there are two technical reasons datapacks make sense.  If you have a server, your datapack is not included in the modpack, which means players can't peek into your configuration to cheese your setup.  Second, datapacks automatically sync to the client when they join, so there is no need for any settings to be present on the client beforehand, adding more exclusivity to your content.  You can still use OpenLoader or Global Data and Resourcepacks to share your datapacks if you want.

onto the meat of the changes!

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
