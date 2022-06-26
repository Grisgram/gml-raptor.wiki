This is a quite simple class contained in the `Tools` folder of the `_gml_raptor_` section of the project template.<br>
The `StateMachine` and the `Animation` class, both create one of these to manage their living instances.

`raptor` defines two macros (with a global variable behind), which are called `STATEMACHINES` and `ANIMATIONS` respectively.<br>
The [`ROOMCONTROLLER`](https://github.com/Grisgram/gml-raptor/wiki/Global-%23macros#roomcontroller) owns those two `ListPools` and processes them in its `Step` event.

---

This means, the `StateMachine` and `Animation` classes only work, if you use a `RoomController` object (or a child of it) in your room!

A `ListPool` uses a `ds_list` internally, so you have to make sure, to call the `destroy` method on the ListPool when you no longer need it or you risk a memory leak in your game!

---

The key element in this class (which you can use for your own purposes too, of course) is the `process_all` method, which will invoke a method on each instance contained in the pool.<br/>
The `RoomController` does exactly that in its `Step` event for all active `StateMachines` and all active `Animations`. Without that, no `Animation` would run and no `StateMachine` would receive a `onStep` callback.

In most `Animations` and `StateMachines` there is no need for a specific `Step` event, so under normal circumstances, this is no performance loss, as the `Step` methods are simply `undefined` in the `Animations` and `StateMachines`. But in those cases, where you need to do things each step, especially in the `StateMachines`, it is extremely handy, that you do not have to write extra code and declare an extra event (which would have to check the current state) to make this work.

# ListPool functions
