`StatefulObjects` are `Saveable` as they are normally your living objects and items in the game and should be part of your savegames, and they add one more variable definition.

![image](https://user-images.githubusercontent.com/19487451/175823388-cdcafa65-e4d5-42b7-bc32-dd3477e64411.png)

All children of this object automatically own a `StateMachine`. The variables' name is `states` and it already exists, when your `Create` event runs as it is declared in the `Variable Definitions`.
`raptor` declares two children of the `StatefulObject`: The `RaceTable` and the `RaceObject`, which creates the benefit of random content being automatically stateful too.

