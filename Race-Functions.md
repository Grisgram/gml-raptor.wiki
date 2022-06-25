# Macros
Race offers some `#macro` definitions that shall help you create better readable code.<br/>
They follow the same scheme as the functions: Some start with `RACE_` and are here for you to be used, some are internal and start with `__RACE`.

|Macro|Description|
|---|---|
|`RACE_TABLE_QUERIED`|Holds the struct of the topmost table, that started the current query.|
|`RACE_TABLE_CURRENT`|Holds the struct of the table where the dropped item here is contained in.|
|`RACE_ITEM_DROPPED`|Holds the race struct (race_result_entry) that just dropped.|

The `RACE_TABLE_*` macros _may_hold the same value, but in a recursive scenario, they might be different.

You might want to use those macros if you override (redefine) any of the `onQueryHit` or `onQueryStarted` callbacks in your race objects. They get invoked while the query runs and in this case, it might be of interest, "where you are" in the currently running query.<br/>
I decided to provide these values in macros to keep the signature of those methods simple and make redefining easier, instead of pushing three variables to each of them.

A second point in time, where these macros become handy, is the `Create` event of your `RaceObjects`. If `RACE_TABLE_CURRENT` is anything but `undefined` you know, that there is currently a query running, and if `RACE_ITEM_DROPPED == self` you know, that it was this currently running `Create` event that has just been dropped. There might be situations where this can be of interest.

# Functions
Here is a full list of all functions, `race` offers.

## race_load_file
```JS
/// @function		race_load_file(filename_to_load, overwrite_existing = true)
/// @description	Loads race tables from the specified file into __RACE_GLOBAL. 
///			NOTE: If you (re)load a file that has already been loaded, all tables
///			in memory that match tables in that file will be replaced by a new instance of the struct!
///			(in other words: reloading a file overwrites in-memory values and your pointers become invalid).
///			If you do not want that (if you want to preserve in-memory values, set the second
///			parameter of this function (overwrite_existing) to false.
/// @param {string} filename_to_load	The file to load. RACE_ROOT_FOLDER will be used as prefix for the path
///					(default is "race/". See Race_Configuration script!). ".json" will be appended for you.
/// @param {bool} overwrite_existing	Defaults to true. If true, any already loaded table in memory will be reset
///					to the values loaded from file. Set to false to preserve any existing in-memory states.
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

```JS
```

