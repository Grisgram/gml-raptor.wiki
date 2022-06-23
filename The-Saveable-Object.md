![image](https://user-images.githubusercontent.com/19487451/175268689-debfdd8c-8748-4827-a36b-5469d6c374b2.png)

The object itself has a very simple structure, where the most important part are the `Variable definitions`.

Two variables are provided on each `Saveable` object:

| | |
|---|---|
|add_to_savegame|A boolean (default: `true`) telling the `Savegame` engine to persist this object to a file. If you don't want to save this object, set it to false.<br/>In [[raptor's object model]] you can see, that even the UI controls are children of `Saveable`. This could not be avoided due to the need, that they all have to be `LGTextObjects` to make the UI localizable. However, this `add_to_savegame` variable is set to `false` by default beginning with the `_baseControl` object and from there for all its children.|
|data = {}|The allmighty `data`.<br/>Everything you put into `data` will be serialized into the savegame. So just store your variables that shall be persisted inside data and not in the root of your game object. It's as easy as that!|

Here is a code example to show how it works.
```JS
// This is the Create event of your object

// those values will automatically be saved in the savegame
data.inventory = new Inventory();
data.hp = 10;
data.max_hp = 10;

// this value will NOT be part of the savegame (because it's not part of data.xxx)
last_enemy_slain = undefined;

```

Details on the `User Events` and when you want to (or *have to*) inherit them are covered in [[Workflow & User Events]].

That's it! It's as easy as that: If you want something to be persisted in the savegame, put it in `data`.<br/>
If you want the entire object to be excluded from the savegame, set `add_to_savegame` to `false`.

Continue reading in [[Savefile structure]].