## Most important objects
In the diagram below you see some objects with a thick yellow border.<br/>
These are the most important objects when working with `raptor` and you should consider making one them the parent to each of your GameObjects you create.

### \_raptorBase
The base of all objects is the `_raptorBase`. It doesn't do much, but it ensures that you have a correct `log output` from the `Create` and `CleanUp` events, so you can *see every created/destroyed object* in the log. It uses the [`MY_NAME`](https://github.com/Grisgram/gml-raptor/wiki/Utility-and-Helper-%23macros#my_name) macro to ensure, that the instance id is part of the log.<br/>
Instead of "None", consider to make it at least a child of `_raptorBase`, so your log output is complete.

### Saveable
All `Saveable` objects will be automatically part of the savegame. This (or one of its children) is by far the most important object to derive from. See the documentation of the [[[Savegame System](https://github.com/Grisgram/gml-raptor/wiki/Savegame-System)]] on how to work with objects of that type.

### LGTextObject
Is also `Saveable` but in addition offers an instance variable `text` that will automatically resolve to a localized string from the [[LG Localization]] subsystem.

### StatefulObject
This (or its child, the `RaceObject`) will very likely be the base object for all your living and interactive objects in the game. Be it switches, doors, monsters or even the player object itself. Use the power of the [[StateMachine]].

### RaceObject
Everything around random maps, random loot, random monster spawns and any dynamic content will utilize [[RACE - The Random Content Engine]]. If this is your parent, you're ready to be spawned dynamically, right out of a `.json` loot table.

## Object Hierarchy
![raptor-objects](https://user-images.githubusercontent.com/19487451/175257382-6d69b7e7-1c7d-4c08-9cca-aecd0f2acfd6.png)
