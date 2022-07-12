These functions will help you organize your `Animations` and provide some shortcut- and convenience functions for common tasks.

## animation_clear_pool
```JS
/// @function		animation_clear_pool()
/// @description	Instantly removes ALL animations from the global ANIMATIONS pool.
```

## animation_get_all
```JS
/// @function		animation_get_all(owner = self)
/// @description	Get all registered animations for the specified owner from the global ANIMATIONS pool.
/// @param {instance} owner  The owner whose animations you want to retrieve.
```

## animation_abort_all
```JS
/// @function		animation_abort_all(owner = self)
/// @description	Remove all registered animations for the specified owner from the global ANIMATIONS pool.
/// @param {instance} owner  The owner that will have its animations removed.
```

## is_in_animation
```JS
/// @function		is_in_animation(owner = self)
/// @description	Returns true, if there's at least one animation for the specified owner 
///			currently in the global ANIMATIONS pool
/// @param {instance}	owner  The owner to check.
/// @returns {bool}		true, if at least one animation for the specified owner is active
```

## animation_run
```JS
/// @function		animation_run(_obj_owner, _delay, _duration, _animcurve, _repeats = 1)
/// @description	Convenience constructor wrapper for when you don't need to keep your own pointer
/// @param {instance}	_obj_owner  The object to be animated
/// @param {int}	_delay      How many frames to wait until animation starts
/// @param {int}	_duration   Running time of (one loop) of the animation
/// @param {AnimCurve}	_animcurve  The AnimCurve providing the animated values
/// @param {int}	_repeats    Number of loops to perform. Default = 1, set to -1 for infinite repeats.
/// @returns {Animation}
```

## animation_run_ex
```JS
/// @function		animation_run_ex(_obj_owner, _delay, _duration, _animcurve, _repeats = 1)
/// @description	Runs an animation EXCLUSIVE (i.e. calls "animation_abort_all()" for the owner first.
///			Convenience constructor wrapper if you don't need to keep your own pointer
/// @param {instance}	_obj_owner  The object to be animated
/// @param {int}	_delay      How many frames to wait until animation starts
/// @param {int}	_duration   Running time of (one loop) of the animation
/// @param {AnimCurve}	_animcurve  The AnimCurve providing the animated values
/// @param {int}	_repeats    Number of loops to perform. Default = 1, set to -1 for infinite repeats.
/// @returns {Animation}
```

## animation_empty
```JS
/// @function			animation_empty(_obj_owner, _delay, _duration, _repeats = 1)
/// @description		Convenience function to create a delay/duration/callback animation
///				without an animcurve, but you have still ALL callbacks available
///				(started, finished, frames, etc). It just has no animation.
///				You can use this to easily delay or repeat actions without the need of
///				actually design a real animation.
///				Can be seen as a comfortable ALARM implementation with more options than the builtin alarms.
/// @returns {Animation}
```
