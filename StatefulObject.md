`StatefulObjects` are `Saveable` as they are normally your living objects and items in the game and should be part of your savegames, and they add one more variable definition.

![image](https://user-images.githubusercontent.com/19487451/175823388-cdcafa65-e4d5-42b7-bc32-dd3477e64411.png)

All children of this object automatically own a `StateMachine`. The variables' name is `states` and it already exists, when your `Create` event runs as it is declared in the `Variable Definitions`.
`raptor` declares two children of the `StatefulObject`: The `RaceTable` and the `RaceObject`, which creates the benefit of random content being automatically stateful too.

All functions of the `StateMachine` are chainable, so you can declare all your states in one go in the `Create` event of your objects.

Lets start with the basic concepts and options you have with the `StateMachine`.<br/>
Put simple, you just declare a list of named states your object can have.
Each of those states supports three methods: 
* `onEnter`
* `step` 
* `onLeave`

Each of those allow you different things. All of them are optional.

## onEnter
Invoked when the object _enters_ a state.<br/>
You may return a `string` from this function, which must be the name of another state. If you do, the object will immediately `leave` the current state and `enter` the state you returned.<br/>
If you do not return a `string` from this method, the object will stay in this state and process the `step` beginning with the next frame.

## step
Invoked every frame.<br/>
In most cases, you will leave this function `undefined`, but there are states (like Monsters looking for a player or wandering around randomly) where a new decision might be available each frame.
This method allows you returning of a `string` too, as the `onEnter` method does. If you do, the object will `leave` its current state immediately and even `enter` the new state immediately (in the same frame!).

## onLeave
Invoked when the object _leaves_ a state.<br/>
This method allows you to return a `boolean` value (or nothing - if you don't return anything, `true` is assumed), indicating whether it is ok to leave the state. If you want to forbid the state change, return `false`, otherwise return `true` or don't return anything.

With this return value you can implement your transition rules by accepting or cancelling a state change away from the current state.

