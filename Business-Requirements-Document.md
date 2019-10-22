# Wizard Warriors
## Type of Game
2D Overhead Zerg RPG

## Description:
An over head 2D role-playing game where the character must use physical attacks and magic spells to ward of enemies and help allies to save humanity. As the player levels up the strength and number of enemies will increase. Some levels will have allies that either need help or help the player. Every so many levels the player will encounter boss type monster with in size and strength than normal.

## Team
* Ricardo Mendoza: Project Lead and Sr. Developer
* Johnny: Developer
* Gage: Developer
* Alex: Developer
* Carlos: Developer

## Project Tools
* SDLC: Agile w/ Kanban
* SVN: Git @ GitHub https://github.com/rimendoz86/WizardWarriors

## Timeline
* 10/21/19: Demo
* 10/28/19: Game Unit spawn methods,
* 11/1/19: Add enemies, allies
* 11/7/19: Game Unit Interaction (Attack/Heal)
* 11/14/19: level progression
* 11/21/19: Encrypt user info and save state => CRUD to DB using AJAX/REST API
* Dec '19: Production: 

## Required Features
### Movement
* Move a character with the WASD and UDRL keys in a map.
* Aim magic spells with mouse, the player sprite should look at the mouse when a target is not selected and then look at a target when one is selected.
### Damage
* Cast spells to attack enemies and heal self/allies
* Damage spells will reduce the enemies health based on attack factors and mitigating factors.
* Attacking factors include the attackers attack power plus or minus a small percentage with a low chance Critical Hit rate that will increase the damage dealt by a multiplier
* Mitigating factors will reduce the damage received by an attacker based on things like defense, armor etc,
* Attacking and Healing will be done instantaneously or over time.
* Attacking and Healing will be done to an individual target or multiple targets within an area of effect. 
### Leveling Up
* The character will increase in level after accumulating experience points surpassing the players max experience.
* The player max experience will be based on the players level. example [PlayerLevel] * 120, a player 1 character would need 120 experience to attain level 2, a level 10 player would need to accumulate 1200 experience to attain level 13.
* If the player character dies, he must start over at level 1.
* The levels are limitless 
### Save State
* The player will play the game until the player character dies,
* If the player exits the game, the player can resume at the level he/she was, not the instance. example, the player may have attained level 5 and continued to play. any experience gained after level 5 will not be saved unless the player attains level 6.
* The save state information should be located in a database.
### Goal
* The goal is to attain the highest level without dying
* Persons will be able to see a list of top 100 players
### Security
* Players will need a way to save their information, Player Name, Highest Level, Encrypted Security Key and so on
