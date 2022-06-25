# Macros
Race offers some `#macro` definitions that shall help you create better readable code.<br/>
They follow the same scheme as the functions: Some start with `RACE_` and are here for you to be used, some are internal and start with `__RACE`.

|Macro|Description|
|---|---|
|`RACE_TABLE_QUERIED`|Holds the struct of the topmost table, that started the current query.|
|`RACE_TABLE_CURRENT`|Holds the struct of the table where the dropped item here is contained in.|
|`RACE_ITEM_DROPPED`|Holds the race struct (race_result_entry) that just dropped.|

The `RACE_TABLE_*` macros _may_hold the same value, but in a recursive scenario, they might be different.

You might want to use those macros if you override (redefine) any of the `onQueryHit` or `onQueryStarted` callbacks in your race objects. The get invoked while the query runs and in this case, it might be of interest, "where you are" in the currently running query.<br/>
I decided to provide these values in macros to keep the signature of those methods simple and make redefining easier, instead of pushing three variables to each of them.

A second point in time, where these macros become handy, is the `Create` event of your `RaceObjects`. If `RACE_TABLE_CURRENT` is anything but `undefined` you know, that there is currently a query running, and if `RACE_ITEM_DROPPED == self` you know, that is was this currently running `Create` event that has just been dropped. There might be situations where this can be of interest.

# Functions

