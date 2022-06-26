The `StateMachine` is an easy-to-use but very powerful class that will help you controlling your objects and the entire game. It builds a pair with the [[Animation]] class, because if you use those two together, most of your game will happen in the state machines and you don't even have to worry much about your sprites, animations and many other things related to the rendering of your game.

Before we dive deeper into the `StateMachine`, please take a minute or two to read about the [[ListPool]] class. This will increase your understanding of how the `StateMachine` works.

I assume, that you already know, what the concept of a _finite state machine_ is. If I am wrong, you can read the theory of state machines [here at wikipedia](https://en.wikipedia.org/wiki/Finite-state_machine).

# The StateMachine class
[[StatefulObject]]


# The StatefulObject
All children of this object automatically own a `StateMachine`. The variables' name is `states` and it already exists, when your `Create` event runs as it is declared in the `Variable definitions`.
`raptor` declares two children of the `StatefulObject`: The `RaceTable` and the `RaceObject`, which creates the benefit of random content being automatically stateful too.