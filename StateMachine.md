The `StateMachine` is an easy-to-use but very powerful class that will help you controlling your objects and the entire game. It builds a pair with the [[Animation]] class, because if you use those two together, most of your game will happen in the state machines and you don't even have to worry much about your sprites, animations and many other things related to the rendering of your game.

Before we can dive deeper into the `StateMachine`, I need to explain, what a `ListPool` is, because the StateMachine and the Animation rely on it. It's one of the core elements that make those two classes so great.

# The ListPool
This is a quite simple class contained in the `Tools` folder of the `_gml_raptor_` of the project template.<br>
The `StateMachine` and the `Animation` class, both create one of these to manage their living instances.

`raptor` defines two macros (with a global variable behind), which are called `STATEMACHINES` and `ANIMATIONS` respectively.<br>
The [`ROOMCONTROLLER`](https://github.com/Grisgram/gml-raptor/wiki/Global-%23macros#roomcontroller) owns those two ListPools and processes them in its `Step` event.

---

This means, the `StateMachine` and `Animation` classes only work, if you use a `RoomController` object (or a child of it) in your room!

---

## ListPool constructor
```JS
/// @function			ListPool(_name = "listPool")
/// @description		Create a new ListPool. You must destroy this due to the use
///				of a ds_list internally or you risk a memory leak!
/// @param {string} _name	The name of the pool. For logging purposes only.
```

## add
```JS
/// @function		add(obj)
/// @description	Adds an object to the pool
/// @param {any} obj	The object to add
```

## remove
```JS
/// @function		remove(obj)
/// @description	Removes an object from the pool
/// @param {any} obj	The object to remove
```

## size
```JS
/// @function		size()
/// @description	Get the number of elements in the pool
```

## clear
```JS
/// @function		clear()
/// @description	Remove all elements from the pool
```

## destroy
```JS
/// @function		destroy()
/// @description	Destroy the ds_list that is used internally
```

## process_all
```JS
/// @function		process_all(function_name = "step")
/// @description	Invokes the named function on each element in the pool.
///			This is done via self[$ function_name]() and NOT through.
///			NOTE: The function is called SCOPED in a with(list[| i])
///			statement, which means, "self" in the function is the owner
///			of the function.
///			script_execute, which would be very slow.
/// @param {string} function_name The function to invoke on each element
```

