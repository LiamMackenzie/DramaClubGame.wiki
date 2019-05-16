# Summary
Combat is one of the three main mechanical components of the game. It involves pitting the player against enemies, with a maximum of four characters on both sides. Except in special cases, the player will always have Andre in the party, as well as 3 other main playable characters. Combat only occurs during [Vigilante Life](https://github.com/LiamMackenzie/DramaClubGame/wiki/Vigilante-Life). There are a set of Combat Stats that affect the way each character operates in combat - these stats can only be advanced through other means such as [Free Time] activities. The only form of stat progression that can be gained from combat is [Trust], which allows characters to perform certain feats in combat, as well as open up new [Dialogue] scenes between characters.

# Base Combat Stats

![](https://i.gyazo.com/c3b54bca8fcfa4e7a66e24e9411eef71.png)


# Mechanics

## Typing Advantages and Disadvantages
![](https://i.gyazo.com/fc8fc526c5d36751d25fa16808f110b3.png)
(Blue = neutral , green = defender takes additional damage, red = defender takes reduced damage. Left column = attacking, right column = defending)  
**(Calculations TBD)**

## Calculations and Rules
Damage:
* Physical attacks: HP lost = 5 + STR - DEF _Modifiers 
* Magical attacks: HP lost = 5 + MAG - RES _Modifiers
* Healing: HP gained = 15 + MAG _Modifiers
* _ represents a blank function - ie. depending on the modifier it could be add, subtract, multiply or divide

Turn order: 
* Base Speed * Action Priority
* Base Speed: sits around 3-10
* Action Priority: ranges, numbers randomly picked
  * Instant: 125
  * High: 80-85
  * Standard: 50-55
  * Low: 20-25
  * Last: 0

Multihits:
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
