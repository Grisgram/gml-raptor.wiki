When you organize the behavior of your game object in [[StateMachine]]s (what you _should_ do!), you will very soon recognize, that the `on_enter` function for a state is by far the most important one. This is, where the magic happens.
* A monster entering the "hunting" state will likely draw its weapon (an `Animation`!), make some groaning sound and start running towards the player.
* Any living object getting "hit" will also play a Hit-`Animation`.
* Anything _spawning_ or _dying_ very likely also,
* and a chest, that gets _opened_, will likely play its Open-`Animation`.

So, you have a very good reason to design many animations, which are sometimes simply other sprites, but sometimes, like the _spawn_ event, are simple modifications of the idle version of the game object and can be covered with an `Animation` and a good `AnimCurve` quite good.

## Some real examples
I want to show you here again a bit of the source code from [One (K)night alone](https://github.com/Grisgram/gjam-one-knight-alone) with some of the states and how they utilize the `Animation` class in their `on_enter` event.

### Example: Unfolding a map field
In this game, when the player enters a field, the neighbor fields of the entered one get unfolded (the "fog" disappears).<br/>
This is the `on_enter` of the "unfold" state of a map field in the game.
```JS
.add_state("unfold",
    function(sdata) {
	GAME.player_data.gain_xp(1);
	var despawn_anim = sdata[$ "despawn_anim"] ??        // get the stored animation or create a new one
	    new Animation(self, 0, 30, acFogDisappear)       // "self" is always the owner (=the object) - the callbacks are scoped!
		.add_finished_trigger(function() {           // .add_finished_trigger gets invoked when animation finishes
			image_alpha = 0;
			states.set_state("open");            // set another state when the unfold-anim finishes
			if (contents != undefined)
			    with(contents) event_user(game_event.field_unfolded); // game-internal -- ignore for this example
		});
		sdata.despawn_anim = despawn_anim;           // save the animation in the sdata of the StateMachine
		despawn_anim.reset();		             // .reset() the animation which will restart it.
	}
)
```

### Example: Spawn of the "Bat" enemy (fade-in)
When spawned, the Bat simply fades in from alpha 0 to 1 and switches into the "idle" state when spawning is complete.
```JS
.add_state("spawn",
    function(data) {
	sprite_index = sprVampireBat;
	image_index = 0;
	image_speed = 1;
	image_alpha = 0;
		
	abort_anim(data, "idle_anim");
	var spawn_anim = data[$ "spawn_anim"] ?? 
	    new Animation(self, 0, 90, acLinearAlphaIn)
		.add_finished_trigger(function() { 
			states.set_state("idle"); 
		});
	    data.spawn_anim = spawn_anim;
	    spawn_anim.reset();
	}
)
```

With these two examples you can imagine the scheme that is going on for most game objects:
* When _entering_ a state, the matching `Animation` for that state is played
* Normally you'd want to add a _finished_ trigger (more on Triggers in [[Animation Triggers]]) to do, whatever is the next step after the animation

## Pausing and Resuming an Animation
During the running game, many events can happen, and it may be necessary to pause some (or all) of your running `Animations`. Be it, because a full-screen overlay has been opened, or simply the _Pause Key_ has been pressed in your game.

To allow you to pause and later resume an `Animation` _at the exact frame where it got paused_, `Animation` holds a set of functions ready at hand, which should cover those scenarios:
* `pause()`
* `resume()`
* `set_paused(paused)`
* `is_paused()`

## Call scoping
As mentioned in then [[StateMachine]] and [[Animation]] main pages, both of these rely on the [[ListPool]] and are globally managed by the `RoomController`, so both behave identical.

Call scoping means, that the [[ListPool]] controls, who is `self` when invoking a callback.<br/>
In both cases, inside an `on_enter`, `step` and `on_leave` event of a `State` as well as in _any trigger_ of an `Animation`, the `self` pointer always points to the `owner` of the object, which is the game object (in the example above: _The Bat_) that holds these instances.

---

**NOTE:** There is no limit on the count of parallel `Animations` running for one object. The `RoomController` manges _all active animations_, and if you have 2 independent `Animations` running on the same object (like one for fading in/out and parallel one that rotates the object or changes the _blend\_color_, than this is perfectly ok!

---

Next to read: [[Animation Triggers]]
