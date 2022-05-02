For those familiar with PMMO's features called "extra chance", "rare mob drops", "rare fish loot", and "treasure", This section covers how PMMO 2.0 implements those same features.  Instead of individual configs, you now have 3 new PMMO-related conditions you can use in loot tables to define drops.  These conditions let you set specific drops for an entity or block to be conditional on a player's skill.  The most basic conditions are `pmmo:skill_level` and `pmmo:skill_level_kill`.  The latter works for kills, while the former works on everything else, including chest loot.  That's right, you can make chests give different loot based on a player's skills.  the format for this condition in the loot table is:
```json5
{"type":"pmmo:skill_level",
 "skill":"skillname",  //required
 "level_min": 10,      //optional
 "level_max": 20       //optional
}
```
*leaving out both optional keys is pointless since the condition will always be true in that case.*  

The third condition is `pmmo:highest_skill` which returns true only if the target skill is the highest of those it's compared to.
```json5
{"type":"pmmo:highest_skill",
 "target_skill":"skillname",
 "comparable_skills": ["skill1", "skill2"]
}
```
All keys are required.  The comparable skills are those that the target skill is compared against.  if the target skill has the highest level of all the comparables, the condition will return true.  You can use this to give different items based on a player's highest skill.  for example a strong bow for an archer, but a strong sword to a combatant.  Or a pickaxe to a miner, an axe to a lumberjack, and a shovel to an excavator.