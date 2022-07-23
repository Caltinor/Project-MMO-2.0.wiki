Perks are a highly configurable system that allows users to trigger certain abilities when events happen in PMMO.  While PMMO ships with a number of built in perks, the API allows other mods to add their own, which you can then configure to your liking.

*For Developers go [HERE](https://github.com/Caltinor/Project-MMO-2.0/wiki/Perks-(API))*

## How do perks work
When a perk is configured, it will trigger during the specified event after the custom event trigger but before XP is awarded.  This means that perks do not fire if the requirements for an event are not met, and addons can intercept and even change information relevant to perks before they fire.  Lastly perks can also modify XP awards before they are given and change values of events that pmmo has permitted.  

In summary, perks allow any addon maker to add custom behavior to a pmmo event that the player can configure to their liking.

## Configuring Perks
all perk settings are in a server config located in your minecraft folder under `/saves/<save name>/serverconfig/pmmo-Perks.toml`.

the basic structure of the config looks like 
```toml
[Perks]
    [Perks.For_Event]
        [Perks.For_Event.EVENT_NAME]
            [Perks.For_Event.EVENT_NAME.skillname]
                perk = "modid:perkid"
            [Perks.For_Event.EVENT_NAME.skillname]
                perk = "modid:otherperkid"
            [Perks.For_Event.EVENT_NAME.otherskillname]
                perk = "modid:perkid"
        [Perks.For_Event.OTHER_EVENT_NAME]
            [Perks.For_Event.OTHER_EVENT_NAME.skillname]
                perk = "modid:perkid"
```
*Note that multiple perks for the same skill have their own skillname section, and that you can have multiple skills in the same event even with the same perk.*

### Individual Perk Configurations
Perks are very dynamic and each perk can have any number of settings.  Because of this, you should consult with the perk author about what settings their perks have.  the PMMO default perk settings are shown at the bottom of this page.  Once you know what settings exist, you can define them in the config file.  for example let's use the perk `pmmo:health` which gives extra hearts to the player based on their skill level
```toml
[Perks.For_Event.EVENT_NAME.endurance]
    perk = "pmmo:health"
    per_level = 1
    max_boost = 10
```
This perk has 2 settings `per_level` and `max_boost`.  Because we defined this perk under the "endurance" skill, when the `EVENT_NAME` event is triggered, this perk will be given the player's endurance level.  This particular perk is then going to give the player extra hearts according to the settings.  In this case it's one half-heart per 1 level of the skill.  So at 9 endurance, the player gets 4.5 hearts.  The max boost sets a cap on how much extra health the player can get from skills.  In this case it is set at 10, or 5 hearts.  

Suppose this was my configuration though 
```toml
[Perks.For_Event.EVENT_NAME.endurance]
    perk = "pmmo:health"
    per_level = 1
    max_boost = 10
[Perks.For_Event.EVENT_NAME.combat]
    perk = "pmmo:health"
    per_level = 1
    max_boost = 20
```
in this case the perk is calculated based on my endurance level AND my combat level.  And combat has a higher cap.  You can start to see how perks are dynamic.  

As noted above, if you want two perks for the same event and skill, you need to define them separately.  example:
```toml
[[Perks.For_Event.SKILL_UP.agility]]
    perk = "pmmo:speed"
[[Perks.For_Event.SKILL_UP.agility]]
    skill = "agility"
    perk = "pmmo:fireworks"
```

### Event Configuration
In the above section, we used a generic "EVENT_NAME", but you should be using actual event names.  The full list of event names can be found [HERE](https://github.com/Caltinor/Project-MMO-2.0/wiki/Award-Events#event-configuration).

It is important to know what your perks do, so that you know what events to put them under.  For example, it may not make sense to use "pmmo:jump_boost" under "BLOCK_BREAK" and have the player hop every time they break a block (as funny as that looks).

### PMMO Perks
These are all of the perks PMMO provides without any addons.  

 - pmmo:reach
   - how far the player can interact
   - "max_boost" the most extra reach this perk can give
   - "per_level" the amount of extra reach per level of the skill
 - pmmo:damage
   - an attribute modifier for the player's melee damage
   - "max_boost" the most damage boost this perk can add
   - "per_level" how much extra damage should be given per level of the skill 
 - pmmo:speed
   - an attribute modifier for the player's speed (has terminator)
   - "max_boost" the most sprint speed this perk can add
   - "per_level" how much extra speed per level of the skill
 - pmmo:health
   - Extra hearts on the player's health bar
   - "max_boost" the most extra hearts
   - "per_level" how many hearts should be given per level of the skill
 - pmmo:jump_boost
   - increases the jump height
   - "per_level" how much boost per level of the skill
   - "max_boost" the highest jump level permitted
 - pmmo:breath
   - restores a portion of the health bar after the last breath bubble dissapears
   - "cooldown" the time between when this perk should apply in miliseconds
   - "per_level" how much extra breath should the player get per skill level
 - pmmo:fall_save
   - reduces the damage from a fall by a certain amount
   - "per_level" how much damage should be saved per level of the skill
 - pmmo:damage_boost
   - increases damage to attacks.  is duplicative to "pmmo:damage" for melee attacks.  this is the only damage booster for archery, magic, and gunslinging.
   - "per_level" how much extra damage should be dealt per skill level
   - "applies_to" a list of item IDs that should get this benefit.
 - pmmo:night_vision
   - Gives the player night vision
   - "min_level" the minimum level to trigger this perk
   -  "duration" how much duration this perk should add when triggered.  this will refresh when the effect starts to run out up to this amount.
night vision from potions*
 - pmmo:regen
   - gives the player the regen effect for a specified time.
   - "per_level" how strong the regen effect shold be for every level of the skill
   - "duration" how long the regen should last
   - "cooldown" time between when this perk should actually apply in miliseconds.