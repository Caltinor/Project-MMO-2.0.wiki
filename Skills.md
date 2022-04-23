Skills are one of the core features of Project MMO.  They allow you to separate out how experience is collected.  Unlike vanilla experience which accumulates into one experience bar, PMMO accumulates experience into specific, named, skills.  There is no limit to the number of skills you can have and you can name them whatever you like.

## Using Skills
To use a skill in PMMO, all you need to do is use it in a config.  That's it.  

If you configure dirt to give 10 experience when broken, whatever skill name you put will be given to the player.  You can use the default "excavation". You can use "digger".  You can even put something ridiculous like "dirty hands".  No matter what you put, when the player breaks a block of dirt, they will get 10 experience in that skill.  This rule applies to anywhere that skills are used in a configuration like requirements and bonuses.

*Note that PMMO will use the skill exactly how you have written it, so beware that "combat" and "Combat" are different skills (notice the capitalization)*.  

## Defining Skills Settings
Simply adding a custom skill name to a config is simple enough, but it isn't pretty.  for example if I use the skill "testing" in my configuration and do nothing else, then when i earn xp in that skill, my skill list will display "pmmo.testing" in white.  That isn't very pretty, so let's fix that.

There are three settings you can configure for each skill: formatted name, color, and AFK Penalty

### Formatted Name
If you don't want your skill to display as "pmmo.skillname", you need to add a language entry to a resource pack and use that resource pack on your server or personal game.  you language entry just needs to look like `"pmmo.myskillname":"My Skill Name Beautified"`.  If you are unfamiliar with creating resource packs, you can read more about them [HERE](https://minecraft.fandom.com/wiki/Resource_Pack)

### Color and AFK Penalty
By default, skills display in white.  If that is okay with you, then you don't need to do anything here.  If you do want a custom color though, You will need to add your custom skill to the `pmmo-Skills.toml` file.  This is a server config.  You will find it in your Minecraft folder under `/saves/<save name>/serverconfig/`.  You will then add an entry for your new skill that should look like: 
```toml
[Skills.Entry.skillname]
    color = 16777215
    noAfkPenalty = false
```
The color is a hex color in integer form.  if you know your hex color you can get the int value [HERE](https://www.scadacore.com/tools/programming-calculators/online-hex-converter/).  You want the value from `UINT32 - Little Endian (DCBA)`

`noAfkPenalty` lets you decide if this skill is exempt from the afk penalty applied by the anti-cheese system.  If set to true, an afk player will not be given reduced XP in this skill if they go afk for too long.

*Note that both fields are required.  the values in the above example are the defaults for white color and regular penalties, which you can drop into your own configs as applicable*