# Introduction

Race comes with a bunch of functions that shall make your life easier, when it comes to random content.<br/>
RACE will help you with your game development in all of these situations (and more!):

* Generate Random Maps
* Drop Loot (Chests, Daily Login Bonus, Dying Monsters, ...)
* Spawn Monsters
* Fill any board/array with random objects
* Roll dice

But the most important thing about RACE is:

**The elements have different chances to be picked. It is a *weighted* randomizer!**

In general, there are two types of functions: 

* Functions that start with `race_` are end-user-functions and are here for you to be called.
* Functions that start with two underscores `__race` are internal functions and should not be called directly.

In addition, Race offers some `#macro` definitions that shall help you create better readable code.<br/>
They follow the same scheme: Some start with `RACE_` and are here for you to be used, some are internal and start with `__RACE`.

# How Race works
Race is organized in tables (loot-tables). These are created in `.json` files.<br/>
An example table is contained in the project template in the file `race/demotable.json` in the `Included Files` folder. This demo file contains all the most important options you have with a `RaceTable`:

* Different `item types` to drop
* The `Enabled`, `Unique`, `Always` and `Chance` flags
* Custom `attributes`
* Table `link` references
* Table `copy` references

Don't get confused about all these new terms, we go through them, one by one.

# Race and Savegames
As I said on the landing page of the wiki, the systems of `raptor` work closely together. This is especially true for `Race` and the [[Savegame System]].
If you already read the pages about Savegames, you know, that every `Saveable` object contains a `data` member, that holds all values, that shall be part of the savegame file. 

I also mentioned, that all `RaceObjects` _automatically_ save their data in the savegame. Well, we know, that software does nothing _automatically_ unless a developer tells it to do so. In this case, the _automatic saving_ is implemented as `data.race_data`.
Every `RaceObject` instance adds a `race_data` struct in the `data` struct of the `Saveable` object.
The following pages will explain the contents of `race_data` in detail. Read on.

# How to drop things
It's as easy as invoking the `race_query(table, layer);` method or simply call `query` on a `RaceTable` object in your room (Spawner objects jump to mind... If they were `RaceTables`, they would create their instances on the fly when they spawn something. No further code required!)

So, with the information, that dropping loot is a one-liner, and a big benefit for your randomization waits at the end of this road-to-race-knowledge, lets, read on in [[Race Flags and the Chance]].


# Macros
|Macro|Description|
|---|---|
|`RACE_TABLE_QUERIED`|Holds the struct of the topmost table, that started the current query.|
|`RACE_TABLE_CURRENT`|Holds the struct of the table where the dropped item here is contained in.|
|`RACE_ITEM_DROPPED`|Holds the race struct (race_result_entry) that just dropped.|

The `RACE_TABLE_*` macros _may_hold the same value, but in a recursive scenario, they might be different.

