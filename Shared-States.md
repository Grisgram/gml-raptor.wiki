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

## Examples
There are many situations where this might become handy.<br/>
_Of course_, you can create base objects and childs of those bases and you declare the common states in the base and add more custom states in each of the childs, but this way of working has limitations: What if one standard state shall be used by multiple base objects? `GML` does not support multiple inheritance (and this is good!), so you would have to declare the same base-state in multiple places.

Imagine a state like `ev:mouse_enter` that shall do... maybe some sound effect when the mouse touches the object. This shall be used on any npc, any monster, but not on the player character, because this one has it's own sound effect. Oh, and on any interactive furniture too, but not on the stash, because it has it's own effect too.

It doesn't matter, how many "parents" such a shared state has. You declare it, maybe in the `Create` event of the `RoomController` or even global in some script, and the key point is:

_You have only one single code copy of the code of this state in your game!_ 

No copy/paste sessions and no horrible _"omg, no, I don't change this, I would need to replace that in 100 places"_ anymore.

```JS
// Somewhere in a script
global_mouse_enter = new State("ev:mouse_enter", 
    function(sdata, prev_state) {
        // Play a sound effect
        return prev_state; // And return to the state, the object had before
    }
}
```

With such a simple construct you can declare a game-wide state for an event, and then assign it to any `StateMachine` you want.

**Remember:** To use events as states, your object must be a child of [[StatefulObject]].

## Redefining event states (like dynamic key bindings)
Most games offer at least a little configuration UI and it is quite common, to allow the player to redefine key bindings. While I have seen some games, where "WASD" seemed to be hardcoded and I could not redefine them, most other keys, like _Inventory_, _Map_, and several other actions could be rebound. Some players prefer `I` for inventory, others like `B` for _Bag_ more. We, as developers, should respect that.

So, now we have that cool shared states, and they are used in an unknown amount of `StateMachines` and now the player redefines _Inventory_ to be opened with `B` instead of `I`... How can we find all those, and more important, how can we adapt?

First of all, if you use a _shared state_, you only have _one single instance_!
So, just set 
```JS
global_mouse_enter.name = "ev:key_press_B"
```
and you have renamed it _everywhere_. That's the big benefit on shared states!

But of course, there might be other situations, where such a state is _not_ shared. Where an unknown amount of objects in your game owns a state that listens for a specific key (imagine a game like Diablo, when you press the `Alt` key, many many loot objects on the ground start rendering their name so you can see, what has dropped).

To solve this, I want to refresh your memory on the [[ListPool]] class and the fact, that all `StateMachine` instances are globally managed by the `RoomController`. We have a global macro available, the [`STATEMACHINES`](https://github.com/Grisgram/gml-raptor/wiki/Global-%23macros#statemachines), and the [[ListPool]] offers a [`process_all`](https://github.com/Grisgram/gml-raptor/wiki/ListPool#process_all) method.<br/>
We can remember, that the `StateMachine` offers a [`rename_state`](https://github.com/Grisgram/gml-raptor/wiki/StateMachine-Functions#rename_state) method.

Now let's put 2 + 2 together, and we have everything we need, to adapt to dynamically changed keyboard shortcuts!
```JS
function rebind_key(old_key, new_key) {
    STATEMACHINES.process_all("rename_state", "ev:key_press_" + old_key, "ev:key_press_" + new_key);
}
```
Call this as `rebind_key("I", "B");` and _all states in all state machines, that listened for the `I` key will now listen for `B`_!

---

That's it for the [[StateMachine]].

Let me repeat, that I _highly recommend_ to look at the source code of the [[Example Project]] to see how the `StateMachine` is used!