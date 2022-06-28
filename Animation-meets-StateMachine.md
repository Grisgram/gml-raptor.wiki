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