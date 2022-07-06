## Most important objects
In the diagram below you see some objects with a thick yellow border.<br/>
These are the most important objects when working with `raptor`, and you should consider making one of them the parent to each of the GameObjects you create.

### \_raptorBase
The base of all objects is the `_raptorBase`. It doesn't do much, but it ensures that you have a correct `log output` from the `Create` and `CleanUp` events so you can *see every created/destroyed object* in the log. It uses the [`MY_NAME`](https://github.com/Grisgram/gml-raptor/wiki/Utility-and-Helper-%23macros#my_name) macro to ensure that the instance id is part of the log.<br/>
Instead of `"None"`, consider making it at least a child of `_raptorBase` so your log output is complete.

### Saveable
All `Saveable` objects will automatically be part of the savegame. This (or one of its children) is by far the most important object to derive from. See the documentation of the [[Savegame System]] on how to work with objects of that type.

### LGTextObject
Is also `Saveable`, but it additionally offers an instance variable `text` that will automatically resolve to a localized string from the [[LG Localization]] subsystem.

### StatefulObject
This (or its child, the `RaceObject`) will very likely be the base object for all your living and interactive objects in the game whether they're switches, doors, monsters or even the player object itself. Use the power of the [[StateMachine]].

### RaceObject
Everything around random maps, random loot, random monster spawns and any dynamic content will utilize [[RACE (The Random Content Engine)]]. If this is your parent, you're ready to be spawned dynamically, right out of a `.json` loot table.

## Object Hierarchy
![raptor-objects](https://user-images.githubusercontent.com/19487451/175823197-e02c53f1-2ca7-45ec-9d71-9dabadc6d02e.png)

