Every Race entry offers three flags, `enabled`, `always` and `unique`, as well as a `chance` value.<br>
The flags are booleans, which means in terms of a `json` file, `1 = true` and `0 = false`.

Even though race tables are created through a json config file, they are all but read-only!<br/>
`Race` is _designed for manipulating these tables at runtime_.

There is a `get...` and a `set...` function for each single entry, property or value, a race table contains. This is especially true for the `flags` and the `chance`.

## enabled
Any item in a race table can be `enabled` or `disabled`.<br/>

The thought behind this flag is:<br/>
Say, you build a loot table of all weapons in your game (or all armor, or even all _monsters_). You would not want, that the player can find the "ultimate legendary raid boss endgame weapon" from beating a critter rabbit in the level 1 dungeon of the starting area of your game.

So, you will very likely have attributes on all those items, two of them might read `area_min_level` and `area_max_level` which shall define, in what level range this item can drop.<br/>
When calculating loot after a monster has been slain, you loop through the table and set all items to `enabled = 1` where their `area_min_level` and `area_max_level` covers the area level of the current region where your player is, all others to `enabled = 0` and et voilá: You can be sure, the player can _not_ find that legendary weapon inside this poor rabbit!

This example works 1:1, if you create random maps or want to spawn random monsters in a dungeon/an area. In a race-organized game you will have one or more race tables containing monsters, treasures, etc. So, when creating the level, you enabled/disable all monsters and treasures whose area_level fits (or does not fit) the area level you are just generating. And with such a simple loop you can generate entire random worlds with only a handful of race tables.



I said in the introduction of the Race pages, that Race is a _weighted_ randomizer. Let's take a closer look at this.