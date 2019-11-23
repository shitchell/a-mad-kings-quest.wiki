## Basic sequence of events upon program launch

### Creating a new Game object

Upon game launch, a new Game() class is created. It is passed the path to a [configuration file](https://github.com/shitchell/a-mad-kings-quest/wiki/Configuration#game-configuration-file) to load game settings. The default configuration file is "config.json", although a custom configuration file can be specified on the command line:

`python tworld.py`  
`python tworld.py /path/to/config.json`

Upon game creation, a command controller is registered to define how lines of input are parsed. A view object conforming to the View interface is also created to define how input is obtained from the user and how output is returned to the user.

To help control when the game should end, the Game() object defines an is_active attribute that can be modified to stop processing user input.

### Loading configuration settings

Upon game start, the specified configuration file defines a map name. This map is loaded from the "/project_root/python/maps/" directory. It should define all door and room entities. Each room entity will define a list of items and monsters defined in entity configuration files located in the "/project_root/python/entities/" directory.

Upon game start and before the game map is built, all entity definitions found in both the "/project_root/python/maps/" and "/project_root/python/entities/" directories are loaded into an EntityFactory class. This class stores all entity definitions and creates entities upon demand using a create_entity() method. The create_entity() method will return an Entity() class--Armor(), Weapon(), Food(), Puzzle(), Chest(), Monster(), Key(), or Door()--as appropriate. Some items (notably chests) can contain other items. For this purpose, a recursive _create_entities() method is used by create_entity() to build all items within items (within items (within items (within...))).

### Map

After all entity definitions are loaded into the EntityFactory, the entities are created by recursively creating all doors and rooms found in the maps file including all items located in the room definitions. This creates the map. A Map() object, besides containing all rooms and their items, contains a history of all rooms visited. This allows the player to flee to the previous room. It also tracks the current room (by returning the most recent room in the room history). Methods exist to move the player between various rooms located on the map and find room objects based on room name or ID.

### Main game loop

Once the game is started and all entities are loaded, the Game() object's registered command controller is used to process lines of input. Different command controllers can be registered throughout gameplay to alter available commands.

During each loop, a line of input is parsed by the command controller. It determines the command being executed and finds the appropriate method defining that command's functionality. Commands are mapped to CommandController methods that begin with a "do_" (e.g. GameCommandController.do_inspect(), PuzzleCommandController.do_solve(), etc). Once the relevant method is found, the method is called, and an array of arguments is passed to the method. If the method returns any output, that output is passed to the View() and displayed to the user. Additionally, if the game configuration files specifies a win condition based on command output, that output is checked to see if the winning condition is satisfied and whether or not the game has been won.

Once Game.is_active is false or a PlayerIsDead exception is thrown, the main game loop exits. The user will be prompted to either start a new game or exit the game. If they choose to start a new game, the start menu is presented again. If they choose to quit the game, the program immediately exits.

### Loading / saving

Upon game start, the player can create a new game or load a saved game. Saved games are serialized Game() objects stored in the current directory.

During gameplay, the player can save the current game state or load a previously saved game state. Saving serializes the Game() object and stores it in an appropriately named file in the current directory. Loading a game finds the relevant save file in the current directory and attempts to load a serialized Game() object into a temporary variable. If this is successful, the current Game() object copies the data from the temporary variable using the Game.copy() method.