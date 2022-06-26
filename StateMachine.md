The `StateMachine` is an easy-to-use but very powerful class that will help you controlling your objects and the entire game. It builds a pair with the [[Animation]] class, because if you use those two together, most of your game will happen in the state machines and you don't even have to worry much about your sprites, animations and many other things related to the rendering of your game.

Before we dive deeper into the `StateMachine`, please take a minute or two to read about the [[ListPool]] class. This will increase your understanding of how the `StateMachine` works.

I assume, that you already know, what the concept of a _finite state machine_ is. If I am wrong, you can read the theory of state machines [here at wikipedia](https://en.wikipedia.org/wiki/Finite-state_machine).

# The StateMachine class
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




---

Now read on in [[StatefulObject]] to see how this power is brought to your game objects.
