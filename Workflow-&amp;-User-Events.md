I've tried to simplify the workflow for the complicated task of creating a savegame file as much as possible and ended up with only two user events that need attention while the game is saved or loaded.

In addition to that, some objects might need to know, when they are created, whether it is a regular object spawn or if the instance just got created during the game load workflow.<br/>
An example for this could be an object that creates additional child instances when it is created (like preparing some bullets so it can shoot or some animated objects surrounding it). If the object just gets restored from a save game, it does not need to create those childs, as they are probably part of the savegame anyway and will get created by the `Savegame` system.<br/>
This is the moment, where you might want to query the [`SAVEGAME_LOAD_IN_PROGRESS`](https://github.com/Grisgram/gml-raptor/wiki/Global-%23macros#savegame_load_in_progress) or [`SAVEGAME_SAVE_IN_PROGRESS`](https://github.com/Grisgram/gml-raptor/wiki/Global-%23macros#savegame_save_in_progress) macros to skip that part in this case.

The next logical thought is now "Ok, but when those child objects are also created for me, how can the `Savegame` know, that these 25 Bullets are **my** Bullets? What about the links between objects, restoring pointers to other instances?".<br/>
This very complex question is answered. `Savegame` can do that!<br/>
But before I go into detail on that, let's take a look on the timing in the workflow, especially the two `*_IN_PROGRESS` macros mentioned above. You need to know, when they are `true` or `false` to understand how instance link save and restore works.

| | |
|---|---|
| Saving				| Loading				|
| `SAVEGAME_SAVE_IN_PROGRESS = true`	| `SAVEGAME_LOAD_IN_PROGRESS = true`	|
| onGameSaving (User Event 14)		| onGameLoading (function)		|
| onGameSaving (function)		| `SAVEGAME_LOAD_IN_PROGRESS = false`	|
| `SAVEGAME_SAVE_IN_PROGRESS = false`	| onGameLoaded  (function)		|
| onGameSaved  (function)		| onGameLoaded  (User Event 15)		|

You can see, the present time `...ing` (Sav_ing_, Load_ing_) functions are invoked while the progress variables are `true` and the past tense `...ed` function are invoked, after the flags returned to `false`. So, from a timing view, after the process has completed, but before the control is given back to the game. On a call stack view, we are still in the `save` or `load` function respectively.


