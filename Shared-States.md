Shared states are more a concept than a physical existing class.<br/>
As States are just struct classes, they are _references_. And references can be linked in multiple destinations. The problem hereby is the `data` member of the `StateMachine` that is shared with all states the `StateMachine` knows.

If we would assign the same `State` reference to multiple `StateMachines`, we would create a chaotic mix of the `data` pointers, and you could never be sure, whose `data` you are currently working with.

But exactly this is managed by the `StateMachine`. It assigns its own `data` member to the state immediately before the `on_enter`, `on_leave` or `step` callbacks are invoked. So, you _may_ use the same `State` in multiple `StateMachines`!


