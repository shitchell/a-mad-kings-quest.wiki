**Admin commands** are enabled by setting your player's name to "admin".

### Global

| Command | Usage | Description |
| ------- | ----- | ----------- |
| `whoami` | `whoami` | root |
| `commands` | `commands` | Returns all command names and associated functions |
| `eval` | `eval code` | Execute a line of python |

### Gameplay

| Command | Usage | Description |
| ------- | ----- | ----------- |
| `look` | `look` | Returns a description of the current room |
| `set_health` | `set_health value` | Sets the player health to value (integer) |
| `set_attack` | `set_attack value` | Sets the player base strength to value (integer) |
| `rooms` | `rooms` | Returns a list of all room ids and room names |
| `room` | `room roomID1 roomID2...` | Returns details about each given room |
| `teleport` | `teleport roomID` | Move to the given room and return a description of it |
| `debug` | `debug value` | Set the debug level to value (integer) |
| `give` | `give itemID1 itemID2...` | Add each item to the player's inventory |
| `items` | `items` | Return a list of all items and their locations |
| `monsters` | `monsters` | Return a list of all monsters and their locations |

### Puzzle

| Command | Usage | Description |
| ------- | ----- | ----------- |
| `solution` | `solution` | Returns the puzzle solution |
