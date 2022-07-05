`Savegame` is a very powerful tool, that will take away most (almost all, to be honest) of the pain that awaits you, when it comes to persisting and loading your running contents. To allow `Savegame`, to do this for you, it is necessary, that you set up a plan for your data.

There are some simple but mandatory rules to follow:
### Does the object need to be saved/restored? 
* Make it a child of `Saveable` or any object derived from `Saveable` (see [[raptor's object model]]).

### Always keep in mind, that everything, you put into `data`, will be part of the savegame file
* For your _Controllers_ this means, store your "score", "lives", _all your running values_ your game has, in `data`.
* For your _Levels_, store their "Fields", "Chests" and all the contents in `data`.
* Your _living objects/characters_ should store their "Buffs", "Equipment" and all values that describe them, in `data`.

### This even includes _other object instances_
* When saving, a marker is put in the savegame file on each object instance.
* This marker is part of a _reference table_, `Savegame` uses when loading the file to be able to reconnect object instances.
* **BUT** all those sub objects must _also be `Saveable`_ objects and _must_ be part of the savegame file.

### `Savegame` _can handle object links for you_. 
* No matter, how deep your `data` structure goes, it will detect other object instances in there and _will be able_ to restore them on load, including their references.
    * Example: If your main character has a "Shield" object that surrounds him, put a reference to the shield into `data` (like `data.shield = ....`)
    * Make sure, the "shield" is also `Saveable` and has `add_to_savegame` set to `true`.
    * That's all! `Savegame` _will_ detect this reference, store the object and even recreate and relink them on load!

## The golden rule
`Savegame` has no chance to restore an object link, that it does not know. Therefore, let me **repeat this as the golden rule**:

---

If your object holds pointers to other objects in the `data` member or puts them into the savegame somehow, those other objects **also must be `Saveable`** and part of the savegame file or it will be impossible to restore the pointers and links when loading the game!<br/>
(In other words: _Your savegame will not work if you do not follow this requirement_).

---

### Final words
* Plan your `data` for each object.
* Take care, that you always keep control over the contents of `data`.
* `Savegame` can not recreate your objects with [instance_create-structs](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_create_layer.htm). This new parameter from Version 2022.5 and onwards is currently not supported. When loading the game, your objects will be created without that struct parameter.

---

Continue reading in [[Workflow and User Events]].
