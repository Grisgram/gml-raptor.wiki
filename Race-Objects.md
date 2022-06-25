Race comes with three objects:

| | |
|---|---|
|`RaceController`|A `Saveable` controller object that auto-loads and manages a race file for you|
|`RaceTable`|A `Saveable` race table that connects to a `RaceController` and offers a `query(...)` method|
|`RaceObject`|A `Saveable` item that can drop. _All_ your lootables must be `RaceObjects`!|

<br/>**NOTE:** `RaceTable` and `RaceObject` are also `StatefulObjects`. See [[StateMachine]] for details on this.

# onQueryStarted / onQueryHit callbacks
There are two method variables defined in those objects, which you may override (redefine) to have code executed, when `Race` is active.<br/>
When you inherit any of those objects, look into the parent's `Create` event to see, which of them are available for the object you are currently working with.

Here is the documentation and signature of those two callbacks:

### onQueryStarted
```JS
/// @function		onQueryStarted(first_query_table, current_query_table)
/// @description	A query started (on this table or controller / depends on the parent object)
/// @param {race_table} first_query_table	The struct of the topmost table, that started the current query
/// @param {race_table} current_query_table	The struct of the table that is currently queried
```

### onQueryHit
```JS
/// @function		onQueryHit(first_query_table, current_query_table, item_dropped)
/// @description	An item got dropped
/// @param {race_table} first_query_table	The struct of the topmost table, that started the current query
/// @param {race_table} current_query_table	The struct of the table where the dropped item here is contained in
/// @param {race_item} 	item_dropped		The race struct (race_result_entry) that just dropped.
```

# RaceController
This is a controller item that will load a json-table when it gets created. The name of the file is specified in the `race_table_file_name` instance variable of this object.

---

** NOTE:** Usage of a RaceController in your game is totally optional!

---

If you do not use a controller item, you must load your json tables in code by calling `race_load_file(...)`.
It will receive `onQueryHit` and `onQueryStarted` callbacks for _every_ `RaceTable` object, that has set this controller in its `race_controller` instance variable.
Treat them like kind of global watchdog events to have one central point, where all those events come together to count up achievement progress, centralized logging, or any other information to track.

### Functions
None.
		
### Instance variables
| | |
|---|---|
|`race_table_file_name`|Holds the file name of the json file this controller shall load when created.|
		
### Callbacks
| | |
|---|---|
|`onQueryStarted`|Whenever any `RaceTable`, that has this controller set in its `race_controller` instance variable get queried, this callback is invoked|
|`onQueryHit`|Whenever any item, that is contained in any `RaceTable`, that has this controller set in its `race_controller` instance variable get dropped, this callback is invoked|

# RaceTable
This object is that, what games call a _loot table_.<br/>
It can receive both callbacks, `onQueryStarted` and `onQueryHit`.

Race is a recursive System, so a table can be contained in another table, limited only by the maximum depth of structs in GameMaker (128 levels, as far as I know at the time of writing this).
	
### Functions
| | |
|---|---|
|`query(drop_on_layer)`|To make the table "drop loot", call this function. The `drop_on_layer` parameter is optional and be used to override the `race_drop_on_layer` instance variable of this table, in case you have a special loot situation that shall not follow the normal loot rules.<br/>This function returns the same array of [[Race Result Entry]] structs as it's function counterpart [race_query](https://github.com/Grisgram/gml-raptor/wiki/Race-Functions#race_query)|
|`set_table(table_name)`|Change the table this object is controlling. This table _must_ be contained in the same race file as the previous table, if you have attached this `RaceTable` object to a `RaceController` instance. A `RaceController` always controls only one single race file!|
		
### Instance variables
| | |
|---|---|
|`race_controller`|If this variable is set to a `RaceController` object instance, all callbacks (`onQueryStarted` and `onQueryHit`) will also be forwarded to this controller instance|
|`race_table_name`|The name of the table this object shall use, when query() is invoked|
|`race_drop_on_layer`|The layer name where to drop item loot. This variable may be overruled (but not overwritten) with the optional parameter of the `query()` function|
		
### Callbacks
| |
|---|
|`onQueryStarted`|
|`onQueryHit`|

---

⚠️ **PRO TIPP**<br/>
A great possibility of use for this object are _spawners_. Create a child of a `RaceTable`, set the variables and let it act as a normal living game item in your game, that reacts on events, has its states (see [[StateMachine]]) and spawns new items/enemies by simply invoking `query()`.<br/>
You can even _drop_ `RaceTable` instances (or childs of) from a query in another table to have random spawners dropped in your scene.

---

# RaceObject
A `RaceObject` is a `Saveable` `StatefulObject` (see [[Savegame System]] and [[StateMachine]]) and must be the parent of all objects that you want to drop through a `RaceTable`.<br/>
It can receive the `onQueryHit` callback.

### Functions
None.
		
### Instance variables
None.
		
### Callbacks
| |
|---|
|`onQueryHit`|

---

Continue reading in [[Race Functions]].