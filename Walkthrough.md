## Starting the game

After launching the game, the player is presented with a start menu and the option of starting a new game or loading a saved game.

`create game_name`  
`load game_name`

## Basic gameplay

### Doors

**Using doors**  
The player will navigate through rooms by going through doors.

`go through door door_id`

**Puzzles**  
Some doors are blocked by puzzles. After attempting to go through a door with a puzzle, the puzzle is activated and the list of available commands changes. Users will have access to commands that display the puzzle problem, display a hint, attempt to solve the puzzle, or ignore the puzzle.

If the player chooses to ignore the puzzle, the puzzle is de-activated, normal gameplay commands become available again, and the puzzle remains unsolved. The player will have to return to the puzzle and successfully solve it to use the door.

`inspect`  
`hint`  
`solve guess`  
`ignore`

**Keys**  
Some doors are locked and require a key to be in the player's inventory in order to use them. If the door requires a key that is not in the player's inventory, the required key will be displayed to the player, and the player will have to find that key before using the door.

### Rooms

After entering each room, the user is shown a description of the room, including any items, monsters, and doors. The player may receive a description of the room at any point using the inspect command.

`inspect room`

### Items

The game is populated with various weapons, armor, food, and keys to help the player beat the game. Items in the current room can be picked up and placed in the user's inventory. Items in the player's inventory can be dropped and placed in the current room. The player will be able to inspect any item in the room or in their inventory using the inspect command.

`pickup item_name`  
`drop item_name`  
`inspect item_name`

**Weapons**  
Weapons can be picked up and equipped (only one weapon at a time can be equipped). Weapons add a certain attack value to the player's combat damage.

`equip weapon_name`  
`unequip weapon_name`

**Armor**  
Armor can be picked up and equipped (only one armor at a time can be equipped). Armor reduces any damaged dealt to the player by a certain multiplier value.

`equip armor_name`  
`unequip armor_name`

**Food**  
Food can be picked up and, once in the player's inventory, used. Once the food item is used, the player's health is increased by a certain value and the food item is removed from the game.

`use food_name`

**Keys**  
Keys can be picked up and help the user go through certain locked doors or unlock certain locked chests. If a door is locked, it is enough for the required key to be in the player's inventory for the user to go through the door--no additional action is necessary. If a chest is locked, the player will need to (1) have the key in their inventory and then (2) unlock the chest using the open command.

`open chest_name`

Once a chest is unlocked, it remains unlocked for the duration of the game. However, in order for a player to go through a locked door, they will always need to have the key in their inventory. It is impossible to permanently unlock a door.

### Monsters

Upon entering a room, there is a chance that a monster will appear. If a monster appears in the room, a player must defeat it in order to go through one of the room's doors. Players will attack the monster using the attack command. After attacking the monster, if the monster is killed, it will potentially drop items into the room for the player to pickup. If the monster is not killed, it will attack the player. If the player is killed, the game ends, and the user is presented with the option of restarting the game.

If the player lacks either the health or strength to defeat the monster, they have the option of fleeing to their last room to escape the fight.

The player will be able to receive a description of the monster in the current room using the inspect command.

`attack`  
`flee`  
`inspect monster_name`

### Saving

During gameplay, players will be able to save their current game state using the save command. They will also be able to load a previously saved game state using the load command.

`save game_name`  
`load game_name`

### Quitting

At any point, the player may use the quit command to exit the game immediately without saving.

`quit`

### Help

The player will be able to use the help command at any point during the game to view a list of currently available commands or help with a specific command.

`help`  
`help command_name`

### Misc

**Tab Completion**  
The game features tab completion for commands. When pressing \<tab> on an empty line, all available commands are displayed. When pressing \<tab> after typing a few letters, all available commands that start with those letters are displayed

`: <tab>`  
`access   attack   drop   ...`  
`: a<tab>`  
`access   attack`  
`: at<tab>`  
`: attack`

**Item / Monster name matching**  
The player needn't type an item's or monster's full name to interact with it. It is enough to type a part of the name. The first item or monster name that matches will be used.

E.G.:
* Room contains a "Loaf of Bread" and "Basic Key". User types "inspect loaf".
  * Game returns information about the "Loaf of Bread"
* Room contains a "Basic Key" and "Loaf of Bread". User types "pickup a".
  * The "Basic Key" is added to the player's inventory