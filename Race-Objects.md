Race comes with three objects:

| | |
|---|---|
|`RaceController`|A `Saveable` controller object that auto-loads and manages a race file for you|
|`RaceTable`|A `Saveable` race table that connects to a `RaceController` and offers a `query(...)` method|
|`RaceObject`|A `Saveable` item that can drop. _All_ your lootables must be `RaceObjects`!<br/>**NOTE:** `RaceObjects` are also `StatefulObjects`. See [[StateMachine]] for details on this.|

# onQueryStarted / onQueryHit callbacks
There are two method variables defined in those objects, which you may override (redefine) to have code executed, when `Race` is active.<br/>
When you inherit any of those objects, look into the parent's `Create` event to see, which of them are available for the object you are currently working with.

Here is the documentation and signature of those two callbacks:

### onQueryStarted
```JS
/// @function		onQueryStarted(first_query_table, current_query_table)
/// @description	A query started (on this table or controller / depends on the parent object)
/// @param {race_table} first_query_table	Holds the struct of the topmost table, that started the current query
/// @param {race_table} current_query_table	Holds the struct of the table where the dropped item here is contained in
```

### onQueryHit
```JS
/// @function		onQueryHit(first_query_table, current_query_table, item_dropped)
/// @description	An item got dropped
/// @param {race_table} first_query_table	Holds the struct of the topmost table, that started the current query
/// @param {race_table} current_query_table	Holds the struct of the table where the dropped item here is contained in
/// @param {race_item} 	item_dropped		Holds the race struct (race_result_entry) that just dropped.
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
		
### Instance Variables
| | |
|---|---|
|`race_table_file_name`|Holds the file name of the json file this controller shall load when created.|
		
### Callbacks
| | |
|---|---|
|`onQueryStarted`|Whenever any `RaceTable`, that has this controller set in its `race_controller` instance variable get queried, this callback is invoked|
|`onQueryHit`|Whenever any item, that is contained in any `RaceTable`, that has this controller set in its `race_controller` instance variable get dropped, this callback is invoked|
