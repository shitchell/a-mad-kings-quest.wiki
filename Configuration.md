All configuration files are JSON files. JSON doesn't allow for comments, however, **A Mad King's Quest** configuration files can include comments by starting a line with a "#".

## Game configuration file

Game configuration files include a few basic settings and point to a map file

### Location

/project_root/python/config.json

### Description

| Setting | Description | Type |
| ------- | ----------- | ---- |
| name | Game name | string |
| version | Game version | float |
| ask_name | Whether or not to prompt the user for their name at the beginning of the game | bool |
| welcome | An optional message to display at the beginning of the game | string |
| map | The name of a map file to use for rooms and doors. Map files are found in the "maps/" directory. | string |
| win | A dictionary of possible win conditions for the game | dictionary |
| win.message | The message to print on game win | string |
| win.output_contains | If the game output contains this string, the game is won | string |
| win.output_equals | If the game output equals this string, the game is won | string |
| start | The room ID of the room to start in | string |

### Files

[config.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/config.json)  
[test.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/test.json)

## Map configuration files

The map configuration file defines all doors and rooms.

**Door definitions**
* Door ID *required*
* Key ID *optional if door is locked*
* Puzzle ID *optional if door has a puzzle*

**Room definitions**
* Room ID *required*
* Room name *required*
* Room description *required*
* Items *optional if room includes items*
* Monsters *optional if room includes monsters*
* Doors *optional but required for the room to be accessible*

Only one map configuration file is loaded during any game.

### Location

/project_root/python/maps/*.json

### Description

| Setting | Description | Type |
| ------- | ----------- | ---- |
| name | Map name | string |
| entities | A list of door dictionaries and room dictionaries defining all doors and rooms on the map | list |
| entities[x] | A door or room dictionary. | dict |
| | Door dicts follow the format: | |
| | `{"id": "door_id", "key": "key_id", "puzzle": "puzzle_id"}` | |
| | Room dicts follow the format: | |
| | `{"id": "room_id", "name": "Room Name", "description": "Room Description", "items": ["item_id1", "item_id2"], "monsters": ["monster_id1", "monster_id2"], "doors": ["door_id1", "door_id2"]}` | |

### Files

[a_mad_map.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/maps/a_mad_map.json)  
[test.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/maps/test.json)

## Entity files

Entity files contain a list of entity definitions that will be used by the map file. These should include weapons, armor, keys, food, chests, puzzles, and monsters.

**All entity definitions**
* Entity ID *required*
* Entity name *required*
* Entity description *required*

**Food specific definitions**
* Use *optional*

**Armor specific definitions**
* Use *optional*

**Weapon specific definitions**
* Use *optional*

**Chest specific definitions**
* Items *optional*

**Monster specific definitions**
* Health *optional*
* Armor *optional*
* Attack *optional*
* Items *optional*

**Puzzle specific definitions**
* Solutions *required*
* Hints *optional*

Every game will load all entity files in the entities directory. That is, every map will be able to use and share all defined entities. It is up to the map file itself to define which entities it will use.

### Location

/project_root/python/entities/*.json

### Description

| Setting | Description | Type |
| ------- | ----------- | ---- |
| entities | A list of dictionaries defining entities | list |
| entities[x] | A food, armor, weapon, chest, key, puzzle, or monster dictionary. | dict |
| | Food dicts follow the format: | |
| | `{"id": "food_id", "name": "Food Name", "description": "Food description"}, "use": {"health": int}}` | |
| | Armor dicts follow the format: | |
| | `{"id": "armor_id", "name": "Armor Name", "description": "Armor description"}, "equip": {"armor": int}}` | |
| | Weapon dicts follow the format: | |
| | `{"id": "weapon_id", "name": "Weapon Name", "description": "Weapon description"}, "equip": {"attack": int}}` | |
| | Key dicts follow the format: | |
| | `{"id": "key_id", "name": "Key Name", "description": "Key description"}}` | |
| | Puzzle dicts follow the format: | |
| | `{"id": "puzzle_id", "description": "Puzzle description"}, "solutions": ["solution1", "solution2"], "hints": ["hint1", "hint2"]}` | |
| | Monster dicts follow the format: | |
| | `{"id": "monster_id", "name": "Monster Name", "description": "Monster description"}, "health": int, "armor": int, "attack": int, "items": [{"id": "item_id1", "probability": float}, {"id": "item_id2", "probability": float"}]}` | |

### Files

[items.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/entities/items.json)  
[keys.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/entities/keys.json)  
[monsters.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/entities/monsters.json)  
[puzzle.json](https://github.com/shitchell/a-mad-kings-quest/blob/master/python/entities/puzzles.json)
