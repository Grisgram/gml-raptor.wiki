The `Savegame` subsystem offers some helper functions, you can look up the source code in the `Tools` folder of the `_gml_raptor_` section in the project template. 


## savegame_save_game
```JS
/// @function			savegame_save_game(filename, cryptkey = "")
/// @description		Saves the entire game state to a file.
///				See docu in Saveable object for full documentation.
/// @param {string} filename	Relative path inside the working_folder where to save the file
/// @param {string=""} cryptkey	Optional. The key to use to encrypt the file.
///				If not provided, the file is written in plain text (NOT RECOMMENDED!).
```

## savegame_load_game
```JS
/// @function			savegame_load_game(filename, cryptkey = "")
/// @description		Loads a previously saved game state (see savegame_save_game).
/// @param {string} filename	Relative path inside the working_folder where to find the file
/// @param {string=""} cryptkey	Optional. The same key that has been used to encrypt the file.
///				If not provided, the file is expected to be plain text (NOT RECOMMENDED!).
/// @returns {bool}		True, if the game loaded successfully or false, if not.
```

```JS
```


## array_map_get_id_array_of
```JS
/// @function				array_map_get_id_array_of(instance_array)
/// @description			Maps an array of object instances to an array of their id's only.
///					Useful if you want to persist linked objects in a savegame.
/// @param {array} instance_array	An array of object instances.
/// @returns {array}			Returns an array containing the ids of the instances (in the same order).
```


## array_map_get_instance_array_of
```JS
/// @function				array_map_get_instance_array_of(id_array)
/// @description			Maps an array of object ids to an array of instances.
///					NOTE: Only works with stored ids of savegames!
/// @param {array} id_array		An array of object ids.
/// @returns {array}			Returns an array containing the instances (in the same order).
```
