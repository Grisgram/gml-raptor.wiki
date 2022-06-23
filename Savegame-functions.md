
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
