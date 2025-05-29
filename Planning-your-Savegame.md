`Savegame` is a very powerful tool that will take away most, if not all, of the pain that awaits you when it comes to persisting and loading your running contents. To allow `Savegame` to do this for you, it is necessary that you set up a plan for your data.

There are some simple but mandatory rules to follow:
### Does the object need to be saved/restored? 
* Make it a child of `Saveable` or any object derived from `Saveable` (see [[raptor's object model]]).

### Always keep in mind that everything you put into `data` will be part of the savegame file
* For your _Controllers_, this means storing your "score", "lives", _and all running values your game has_ in `data`.
* For your _Levels_, store their "Fields", "Chests", and all the contents in `data`.
* Your _living objects/characters_ should store their "Buffs", "Equipment", and all values that describe them in `data`.

### This even includes _other object instances_
* When saving, a marker is put in the savegame file on each object instance.
* This marker is part of a _reference table_ that `Savegame` uses when loading the file in order to reconnect object instances.
* **BUT** all those sub objects must _also be `Saveable`_ objects and _must_ be part of the savegame file.

### `Savegame` _can handle object links for you_. 
* No matter how deep your `data` structure goes, it will detect other object instances in there, and it _will_ be able to restore them on load, including their references.
    * Example: If your main character has a "Shield" object that surrounds him, put a reference to the shield into `data` (like `data.shield = ....`)
    * Make sure, the "shield" is also `Saveable` and has `add_to_savegame` set to `true`.
    * That's all! `Savegame` _will_ detect this reference, store the objects, and even recreate and relink them on load!

## The golden rule
`Savegame` has no chance to restore an object link that it isn't aware of. Therefore, let me **repeat this as the golden rule**:

---

If your object holds pointers to other objects in the `data` member, or if it puts them into the savegame somehow, those other objects **also must be `Saveable`** and part of the savegame file or it will be impossible to restore the pointers and links when loading the game!<br/>
(In other words: _Your savegame will not work if you do not follow this requirement_).

---

### Final words
* Plan your `data` for each object.
* Take care, that you always keep control over the contents of `data`.
* Use `User Event 14` and `User Event 15` to store/recover your instance-specific data upon save/load.
* Use the `GLOBALDATA` macro to store any global variables or structs in your savegame.
* In the `Create` event of your saveable objects, use the `if (!SAVEGAME_LOAD_IN_PROGRESS)` macro to initialize things only, when there's not a restore currently running.
---

Continue reading in [[Savegame Versioning]].
