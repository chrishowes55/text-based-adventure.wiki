# Basic gameplay example
```Hello Player! What's your name?
>>>Chris
Hello there Chris
For a tutorial and list of buildings/areas, please see the tutorial at: https://github.com/chrishowes55/text-based-adventure/wiki/Tutorial
```
This is the text that will appear when you start the game, and links you straight to this page
```>>>explore
Which way do you want to go? (N/E/S/W)E
This is where you were created... The Mii Creation Screen where you, the saviour of your kind, were born
```
When you explore, you will be asked whether you want to go North, South, East or West, and when you enter the next room you will be greeted with a longer story-based description the first time you visit the room, and a shorter blurb on subsequent visits
```Enemies in this room: 
'Billy: Health: 10'
You must choose an enemy to target
1). Billy
Who would you like to target?1
```
When you enter a new room, you will be notified of any enemies in the room and asked to target one of them
```Contents of this room: 
'Room 2 MiiRecoverii'
```
It will also tell you any buildings / areas in this room so you can visit them later
```>>>attack
Chris attacks Billy
Billy took 6 damage
Billy attacks Chris
Chris took 2 damage
Chris has 13 hit points remaining
Billy has 4 hit points remaining
>>>defend
Chris is now defending
Billy attacks Chris
Chris took 0 damage
Chris has 13 hit points remaining
```
When you attack, the enemy will either attack, defend or run, and you will be greeted by text giving you a narrative of the action
```>>>run
Chris attempts to run from Billy
Chris's escape attempt failed
Billy attacks Chris
Chris took 1 damage
Chris has 12 hit points remaining
>>>run
Chris attempts to run from Billy
Chris's escape attempt failed
Billy is now defending
>>>run
Chris attempts to run from Billy
Chris's escape attempt failed
Billy attacks Chris
Chris took 2 damage
Chris has 10 hit points remaining
>>>run
Chris attempts to run from Billy
Chris has escaped successfully!
```
Running has a 50% chance of working, which can sometimes work in your favour and sometimes not
```>>>go
You may choose somewhere to visit
1). 2R
Where would you like to go? (Type 0 for none of these)1
Welcome to MiiRecoverii! Would you like to be healed? (Y/N)Y
3
2
1...Aaaaand voila! You have been healed
Your health is now 15
```
Going to a MiiRecoverii will return you to full health
```>>>explore
Which way do you want to go? (N/E/S/W)W
This is where you were created... The Mii Creation Screen where you, the saviour of your kind, were born
Enemies in this room: 

Contents of this room: 
'1R', '1B'
>>>go
You may choose somewhere to visit
1). 1R
2). 1B
Where would you like to go? (Type 0 for none of these)2
Are you shopping for items, weapons or armour?items
Choose an item to buy!
1). Bonjour, Price: 10
Which would you like to buy? (Type 0 for none)1
You cannot buy this
```
Going to a MiiBuyy will allow you to buy items if you have enough money (which we do not, as we did not kill Billy) 

---
## Commands that you can use in the game:
### Combat Commands
* Attack - Deal damage to your target
* Defend - Lowers the amount of damage done the next time an enemy hits you
* Run - Escape battle (Hopefully! There is a 50% chance of your escape attempt being successful)
* Target - Target an enemy (When you enter a room you will automatically be prompted to target an enemy if there is one in the room)
---
### Inventory Commands
* Backpack - Check the contents of your backpack. You can remove items from your backpack or equip / use them
* Search - Search the current room for any weapon, armour or items that may be on the floor
---
### Navigation Commands
* Explore - Navigate to another room
* Go - Go to a building / area in your current room
---
### Miscellaneous Commands
* Help - Print all available commands to you
* Stats - Print out your stats
* Quit - Quit the game
---
## Buildings present in the game
### MiiRecoverii
* Come here to recover your health after a fight, or to upgrade your full health after levelling up
---
### MiiBuyy
* Come here to buy new items, but make sure you have some money first
---
### MiiDestroyy
* Come here to grind enemies and gain money and XP