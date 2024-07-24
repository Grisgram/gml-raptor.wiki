### You are here:
✔`Race` - [[Race Flags|Race Flags and the Chance]] - [[Race File Specs|Race File Specifications]] - [[Race Functions]] - [[Race Item Filters]] - [[RaceResult]]

---

# Introduction

Race comes with a bunch of functions that will make your life easier when it comes to random content.<br/>
RACE will help you with your game development in all of these situations (and more!):

* Generate Random Maps
* Drop Loot (Chests, Daily Login Bonus, Dying Monsters, ...)
* Spawn Monsters
* Fill any board/array with random objects
* Roll dice

> [!NOTE]
> The most important thing about RACE is:\
> **The elements have different chances to be picked. It is a *weighted* randomizer!**

# Race classes
|Class|Description|
|---|---|
|`Race`|The main class, create a new random content engine with `var race = new Race()`|
|`RaceTable`|Represents one single loot table|
|`RaceItem`|Used in the result sets of dropped loot and contains the item data and the dropped object instance|
|`RaceItemFilter`|Used to create subsets of items in a `RaceTable`. Aquired through [[Race Item Filters]]|
|`RaceResult`|Contains the result of a `.query()` on a `RaceTable`, see [[RaceResult]]|

# How Race works
Race is organized into tables (loot-tables). These are created in `.json` files or in code.\
An example table is contained in the project template in the file `race/demotable.json` in the `Included Files` folder. This demo file contains all the most important options you have with a `RaceTable`:

* Different `item types` to drop
* The `Enabled`, `Unique`, `Always` and `Chance` flags
* Custom `attributes`
* Table `link` references
* Table `copy` references

Don't get confused about all these new terms. We will go through them one by one.

# How to drop things
This is as easy as invoking the `race.query_table(table, layer, pool);` method, or simply call `query` on a `RaceTable` class in your code.

With the knowledge that dropping loot is a one-liner, you'll have a powerful randomization tool at your disposal by the end of this section. Let's read on in [[Race Flags and the Chance]].

---

### You are here:
✔`Race` - [[Race Flags|Race Flags and the Chance]] - [[Race File Specs|Race File Specifications]] - [[Race Functions]] - [[Race Item Filters]] - [[RaceResult]]
