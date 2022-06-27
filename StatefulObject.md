`StatefulObjects` are `Saveable` as they are normally your living objects and items in the game and should be part of your savegames, and they add one more variable definition.

![image](https://user-images.githubusercontent.com/19487451/175823388-cdcafa65-e4d5-42b7-bc32-dd3477e64411.png)

All children of this object automatically own a `StateMachine`. The variables' name is `states` and it already exists, when your `Create` event runs as it is declared in the `Variable Definitions`.

---

⚠️ **PRO-TIPP**: If you use predefined `State` instances, you can edit the defined variable in your child of `StatefulObject` to load the predefined states when the object gets created.
Simply change the `new StateMachine(self)` to a constructor call that contains the predefined states, like `new StateMachine(self, standard_idle, standard_spawn, standard_die)` or something similar.

Read more on the concept of predefined states in [[Shared States]].

---

`raptor` declares two children of the `StatefulObject`: The `RaceTable` and the `RaceObject`, which creates the benefit of random content being automatically stateful too.

