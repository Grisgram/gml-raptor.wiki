## Contents of the savegame

-------------------------------------------------------------------------------------------------------------

**NOTE:** The `Savegame` system can always iterate only over the *current room* and *persistent objects*!<br/>
So, if you want to save some data from the main menu before the game starts, you should save the main menu
state in a savegame file and during the level save the level data to another save game file.<br/>
Think in room-scope!

-------------------------------------------------------------------------------------------------------------

By default, all `Saveable` objects will be part of the savegame file.<br/>
Use the declared instance variable `add_to_savegame` and set it to false if you want to skip specific instances from being saved.

`raptor` defines these objects as children of `Saveable`:
* LGTextObject
* StatefulObject -> RaceObject
* RaceTable
* RaceController

All `RaceTable` objects known at the time of saving the game will be part of the savegame.<br/>
They are implemented to be saved and restored automatically with all required data.

## Data in the file
| | |
|---|---|
|`seed`|The current seed of the randomizer|
| | |
|INSTANCE FIELDS| |
|`obj`|The object type|
|`id`|The instance id (as reference for restoring)|
|`x` and `y`|The current position|
|`direction` and `speed`|Movement information|
|`layer` and `depth`|The name of the layer (if available) and/or depth where it exists|
| | |
|OBJECT FIELDS| |
|`visible`, `persistent`, and `solid`|Object flags|
| | |
|SPRITE/IMAGE FIELDS| |
|`sprite_index` and `image_index`|Sprite and Frame number|
|`image_speed`|Sprite animation speed|
|`image_alpha` and `image_blend`|Transparency and color blend|
|`image_angle`, `image_xscale` and `image_yscale`|Rotation and scaling|
	
IN ADDITION: All instance variables of indie platform objects (like the Race...
objects) will automatically save their states and even restore their instance
links (like the RaceController variable on a RaceTable object)!
You do not need to save "race_table_name" and other race variables manually.
	
NOTE: The user event 14 (onGameSaving) will be invoked before the contents of
the data variable (or whatever onGameSaving returns, if you override it)
are written to the savegame file.
The function onGameSaving below will be called by the savegame
scripts when the game gets saved. Override this event and (re)declare that
function and return any struct you like. It will be part of the savegame!
Use it to store more important data than the default properties saved by
the savegame script.
	
NOTE: If you create a instance variable called "data", it will be automatically
saved and loaded, as long as it's a struct.
	
The same is true for the onGameLoaded function and user event 15 (onGameLoaded). 
It receives the exact struct you returned from onGameSaving.
	
In addition, there is a post-save function onGameSaved which gets invoked after
ALL data has been written to the file and an onGameLoading function which will
by default assign the struct from the savegame to the data variable.
Override an re-declare this function if you need another behavior.
	