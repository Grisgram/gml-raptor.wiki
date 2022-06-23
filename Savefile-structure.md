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
This information is saved for each object instance in addition to the `data` variable. You do not need to store position or movement information in data. It's taken directly from the object instance.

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

In addition to the list above: All `raptor` platform objects (like the Race...objects) will automatically save their states and even restore their instance links (like the `RaceController` variable on a `RaceTable` object)!<br/>
You do not need to save `race_table_name` and other `RACE` variables manually.

Continue reading in [[Workflow and User Events]].