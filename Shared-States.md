Shared states are more a concept than a physical existing class.<br/>
As States are just struct classes, they are _references_. And references can be linked in multiple destinations. The problem hereby is the `data` member of the `StateMachine`, that is shared with all states the `StateMachine` knows.

If we would assign the same `State` reference to multiple `StateMachines`, we would create a chaotic mix of the `data` pointers, and you could never be sure, whose `data` you are currently working with.

But exactly this is managed by the `StateMachine`. It assigns its own `data` member to a `State` immediately before the `on_enter`, `on_leave` or `step` callbacks are invoked. So, you _may_ use the same `State` in multiple `StateMachines`!

With that said, let's look at the `State` class.

## State constructor
```JS
/// @function		State(_name, _on_enter = undefined, _on_step, _on_leave = undefined)
/// @description	Defines a state for a StateMachine.
/// @param {string} _name	The name of the state
/// @param {func} _on_enter	Callback to be invoked when this state becomes the active state
/// @param {func} _on_step	Callback to be invoked on every frame
/// @param {func} _on_leave	Callback to be invoked when this state is no longer the active state
```

You see, the signature is quite similar to the [add_state](https://github.com/Grisgram/gml-raptor/wiki/StateMachine-Functions#add_state) method of the `StateMachine`, and behind the scenes, `add_state` does nothing else, than just creating an instance of this class and assigning it internally to the `StateMachines`' collection of known states.

Now, to create a _shared state_, you simply create one of these instances by yourself, store it in any variable and then you can assign this one `State` to multiple `StateMachines` by invoking [add_state_shared](https://github.com/Grisgram/gml-raptor/wiki/StateMachine-Functions#add_state_shared) on the `StateMachine`.