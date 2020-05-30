## What It Does
Using the add character function you can save a character and their stats in memory for combat. As shown the character's HP is saved along side their current, character strength for melee damage, different armor sections, and weapon stats. Currently there are features missing since it does not fully apply the rule set from GURPS. In the future I will implement the full array of armor a character can equip i.e hands, feet, face, visor, etc , multiple weapon sets, and other stats such as FP and DEX. Currently the stats seen here are because this program was designed for my homebrew game.



![](https://i.imgur.com/gYVHddc.png)

 _Alaric the Goth lightly armored warrior with a laser cannon_


![](https://i.imgur.com/Litc9OK.png)

 _A power host of warriors!_

## Technical Stuff 
This is achieved using a list of classes where each position in the list is a character and each character has two sub classes one for the armor and the other for weapons. Using tkinter the add character spawns a new top level window that has entry fields and a drop-down menu to gather user input. Once finish character is clicked the class constructor is called to save the entries into the class then the class is placed inside the list. From the list then name is extracted and placed in names field in the main menu. 