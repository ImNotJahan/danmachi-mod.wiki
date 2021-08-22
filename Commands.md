# dungeon

Teleports you into the dungeon, or to babel depending if you were previously inside of it or not.

# danmachilog <parameter>

A command used mostly for debugging.

## danmachilog floor

Says which floor you're currently on

## danmachilog hasgeneratedbabel

Returns true or false, or "Failed to grab world data" if it couldn't get the information storing wether babel has been generated or not. If you get "Failed to grab world data", add an [issue](https://github.com/ImNotJahan/mod/issues) as this isn't supposed to ever happen.

## danmachilog babelpos

Tells you the exact position of babel, as its position will sometimes vary slightly

## danmachilog refresh

Re-syncs the server and player capabilities. If your status seemed to of reset after changing dimensions or dying, try running to command to see if it fixes itself, but still add an [issue](https://github.com/ImNotJahan/mod/issues).

## danmachilog status

This command is for getting or setting your status

### danmachilog status get

You can get an element of your status with this in the format:
`danmachilog status get <stat>`

### danmachilog status set

You can set an element of your status with this in the format:
`danmachilog status set <stat> <value>`

### Stats for danmachilog status get & set
* falna
* strength
* endurance
* dexterity
* agility
* magic