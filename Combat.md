# Summary
Combat is one of the three main mechanical components of the game. It involves pitting the player against enemies, with a maximum of four characters on both sides. Except in special cases, the player will always have Andre in the party, as well as 3 other main playable characters. Combat only occurs during [Vigilante Life](https://github.com/LiamMackenzie/DramaClubGame/wiki/Vigilante-Life). There are a set of Combat Stats that affect the way each character operates in combat - these stats can only be advanced through other means such as [Free Time] activities. The only form of stat progression that can be gained from combat is [Trust], which allows characters to perform certain feats in combat, as well as open up new [Dialogue] scenes between characters.

# Combat Stats Summary

### HP (Hit Points)
Hit Points are a character's life power. When it drops to 0, the character is out of the fight. HP can be regenerated with healing items or healing spells. A character with 0 hit points can be brought back into the fight with a spell **(either revive spells or any healing spell, TBD still)**. When combat is over, player characters are given the chance to take a breather, causing anyone who had dropped to 0 HP to be put back up to 1 HP.

### MP (Magic Points)
Magic Points are a representation of someone's reserve of magical energy. Using magical spells depletes MP. Spells that consume more MP than a character currently has cannot be cast.

### ATK (Attack)
Attack directly influences how much damage each character's physical attacks do. These attacks have no element (except for enemies, which may do elemental damage with their physical attacks), **UNLESS** the character has a spell that directly
allows them to use ATK for an elemental attack.

### DEF (Defence)
Defence directly influences how much damage is taken from physical attacks. Defence is subtracted from attack power to calculate damage done.

### MAG (Magic)
Magic directly influences how much damage each character's magical attacks do. Magic also influences how powerful healing spells are.

### RES (Resistance)
Resistance is Defence but for magical attacks. That's it really!

### SPD (Speed)
Speed affects the turn order in combat, as well as a character's evasion rate. The faster a character is, the less likely they are to get hit, and the more likely they are to go earlier in combat.

### SKL (Skill)
Skill affects a character's accuracy and critical hit ratio. The higher your skill, the less likely you are to miss an attack, and the more likely you are to deal massive damage on a physical attack (or on a spell that is capable of scoring a critical hit).

### LCK (Luck)
Luck is an odd stat. The most prominent thing it influences is the rewards reaped from combat (ie. money). It also reduces the chance of being hit by a critical hit and influences RNG in situations where it applies (ie. damage calculation and turn order determination) by raising the lowest possible number. Characters with low Luck will do damage that fluctuates between high and low, while characters with high Luck will more consistently do more damage - however, it should never influence damage or turn order more effectively than SPD, ATK and MAG should.

# Player Character Base Stats

![](https://i.gyazo.com/c3b54bca8fcfa4e7a66e24e9411eef71.png)


# Mechanics

## Affinities
Every character has an affinity. Whenever they cast a spell, the spell does elemental damage according to the character's affinity. Each affinity has certain weaknesses and resistances. For player characters, physical attacks do not have an affinity, and as such are neutrally effective against all targets.

### Advantages and Disadvantages
![](https://i.gyazo.com/fc8fc526c5d36751d25fa16808f110b3.png)
(Blue = neutral , green = defender takes additional damage, red = defender takes reduced damage. Left column = attacking, right column = defending)  
**(Calculations TBD)**

## Calculations and Rules
**Damage:**
* Default Physical attacks:   
`HP lost = (15/(15+DEF))*((x^2)/(Random(8 to (14-(LCK^2/200)))+6)+(Random((-1+(LCK/10) to 5))` 
* Magical attacks:   
`HP lost = (15/(15+RES))*((x^2)/(Random(7 to (10-(LCK^2/400))))+6)+(Random((3+(LCK/10)) to 15))`
* Default Healing:   
`HP gained = (MAG^2)/(Random(25 to (40-(LCK^2/160))))+(Random((10+(LCK/8)) to 15)`
* Using these formulas, Physical attacks and Magical attacks should scale quite well as STR and MAG increase. As such, skills do not need to scale that much, and instead, the utility of those skills should be focused on. However, healing does not scale incredibly well, and as such healing skills should become stronger throughout the game. **When creating combat skills, be wary of increasing their power.**
* Keep in mind that stats cap out at 40 and can be increased somewhat simply. If a stat ever reaches 40, HP should be around 400 on average for player characters and can fluctuate from 200 to 400 for generic enemies.

**Turn order:** 
* Base Speed * Action Priority
* Base Speed: sits around 3-10 in early 
* Action Priority: ranges, numbers randomly picked
  * Instant: 125
  * High: 80-85
  * Standard: 50-55
  * Low: 20-25
  * Last: 0

**Multihits:**
* Some moves will have a multihit effect - the first hit will do full damage, but every hit from that point on do reduced damage (0.25 times damage). Attacks with three multihits allow for a potential 1.5* damage, and moves that involve more hits can do up to 3.25* damage.

# Character Skills

## Andre
#### STR abilities
* Tri Flurry - Weak Rapier attack. 3 hits max. Regular priority, single target.
#### MAG abilities
* Air Slash - Weak Wind attack. 1 hit. Regular priority, single target. 3 PP.
* Strong Front - Weak Wind attack. 1 hit. Regular priority, all enemies. 8 PP.
#### Support abilities
* Tailwind - All Allies' SPD and SKL increased slightly for 3-6 turns. Regular priority. 6 PP.
#### Debuff abilities


## Amanda
#### STR abilities
* Hero Rush - Weak Sword attack. 3 hits max. Regular priority, single target.
#### MAG abilities
* Thunderbolt - Weak Electricity attack. 1 hit. Regular priority, single target. 3 PP.
#### Support abilities
* Shining Armour - Amanda's DEF increases (MAG) and she jumps in front of an ally, taking any hits directed at them for the turn. Regular priority. 8 PP.
#### Debuff abilities


## Anil
#### STR abilities
* Axe Blitz - Weak Axe attack (STR). 3 hits max. Regular priority, single target.
* Lion Strike - Strong Axe attack (STR*3). 1 hit. First priority: Anil starts focusing. If he is hit before
#### MAG abilities
* Fireball - Weak Fire attack. 1 hit. Regular priority, single target. 3 PP.
#### Support abilities
* Steady Flame - Anil focuses himself, increasing his ATK and SKL moderately (MAG*1.5).
#### Debuff abilities


## Caroline
#### STR abilities
* Parasol Assault - Weak Umbrella attack. 3 hits max. Regular priority, single target.
#### MAG abilities
* Water Pump - Weak Water attack. 1 hit. Regular priority, single target. 3 PP.
* Drizzle - Weak Water attack. 1 hit. Regular priority, all enemies. 8 PP.
#### Support abilities
* Refreshment - Weak healing spell. Regular priority, single target. 5 PP.
#### Debuff abilities
