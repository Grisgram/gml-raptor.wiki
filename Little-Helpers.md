This is a group of helper functions that did not fit anywhere else and are too few (and too small) to get their own script for each.

## is_between<br/>is_between_ex
Test, if the specified `value` is between the `lower_bound` and the `upper_bound`, where<br/>`is_between` tests the range `including` both bounds, and<br/> `is_between_ex` tests `excluding` both bounds.
```jsdoc
/// @function			is_between[_ex](val, lower_bound, upper_bound)
/// @description		test if a value is between lower and upper bounds
/// @param {real/int} value
/// @param {real/int} lower_bound
/// @param {real/int} upper_bound
/// @returns {bool} y/n
```

## is_any_of
```jsdoc
/// @function			is_any_of(val, ...)
/// @description		Specify any number of parameters after "val".
///				Determines if val is equal to any of them.
/// @param {any} val	The value to find
/// @param {any} ...	List of values to search
/// @returns {bool}	y/n
```

## percent<br/>percent_mult
Gets, how many % `value` is of `total`.<br/>
`percent` returns the full value (Example: val 30, total 50 -> returns 60(%)) and<br/>
`percent_mult` returns a multiplier for the value, so `0.6` instead of `60`.
```jsdoc
/// @function		percent(val, total)
/// @description	Gets, how many % "of" is of "total"
/// @param {real} val	The value
/// @param {real} total	100%
/// @returns {real}	How many % of total is val. Example: val 30, total 50 -> returns 60(%)
```

## is_child_of
GameMaker's `object_is_ancestor` has a little flaw: It returns `false` if the object _is exactly the ancestor_. If you test `object_is_ancestor(myGameObject, myGameObject)` you receive `false` because it is not _derived_ from `myGameObject`.<br/>
This function here will return true in this case (and also uses `object_is_anchestor`, so you get the same results, except that the case `child==parent` also returns `true`).
```jsdoc
/// @function					is_child_of(child, parent)
/// @description				True, if the child is exactly parent type or derived from it
/// @param {object_index} child
/// @param {object} parent
/// @returns {bool}
```

## run_delayed<br/>run_delayed_ex<br/>run_delayed_exf
Executes the specified `func` after a waiting time of `delay` frames.

**NOTE:** The `Animation ListPool` is used to count the frames, as the functionality uses an internal `raptor` function to achieve the delay. Keep in mind, that calling `animation_abort_all` on the `owner` specified here will also stop this delayed execution.<br/>
`run_delayed_ex` runs the function _exclusively_, and invokes `animation_abort_all` before starting the waiter.<br/>
`run_delayed_exf` runs the function _exclusively_, and invokes `animation_finish_all` before starting the waiter.

See [[abort() vs finish()]], if you are unsure, what that means.

```jsdoc
/// @function		run_delayed[_ex](owner, delay, func, data = undefined)
/// @description	Executes a specified function in <delay> frames from now.
///			Behind the scenes this uses the __animation_empty function which
///			is part of the ANIMATIONS ListPool, so if you clear all animations,
///			or use animation_run_ex while this is waiting for launch, 
///			you will also abort this one here.
///			Keep that in mind.
/// @param {instance} owner	The owner of the delayed runner
/// @param {int} delay		Number of frames to wait
/// @param {func} func		The function to execute
/// @param {struct} data	An optional data struct to be forwarded to func. Defaults to undefined.
```

## method_exists<br/>invoke_if_exists
```jsdoc
/// @function 		method_exists(_instance, _method)
/// @description 	Checks, whether a method with the specified name exists in _instance
/// @returns {bool}	True, if a method with that name exists, otherwise false
```

```jsdoc
/// @function 		invoke_if_exists(_instance, _method, ...)
/// @description 	Invoke the method, if it exists, with all arguments specified after the
///			_instance and _method arguments.
///			NOTE: GameMaker supports a maximum of 16 arguments, 2 are already used for
///			_instance and _method, so this leaves a maximum of 14 arguments for your call
/// @returns {any} 	The return value of the method or undefined, if the method does not exist
```

## with_tag
```jsdoc
/// @function 		with_tag(_tag, _func, _data = undefined)
/// @description 	Executes the specified function for all object instances that are tagged
///			with the specified tag.
///			NOTE: The function is temporary bound to the instance, so
///			the code IN the function will run in the scope of the instance!
///			You may also specify any _data object to be sent into each of 
///			the invoked functions
```