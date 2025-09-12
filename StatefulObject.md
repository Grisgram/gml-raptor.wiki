`StatefulObjects` are `Saveable` as they are normally your living objects and items in the game and should be part of your savegames.<br/>
They add three more variable definitions:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/8513aea3-63fe-4262-a136-f99c6373859f)

### states
All children of this object automatically own a `StateMachine`. The variable's name for this StateMachine is `states`, and it already exists when your `Create` event runs since it is declared in the `Variable Definitions`.
> [!CAUTION] 
> Do **not** rename this variable to anything else! The name `states` is used internally in many places and in several classes and objects!

### protect_ui_events
The flag `protect_ui_events` prevents all `mouse_*` events from being sent to your object, if one of these conditions is true:
* it is not visible
* a popup layer group is open and your object is not in any of the popup layers
* it is not enabled (`is_enabled` is set to false)

This is `true` by default to avoid, that your buttons in the normal UI layer receive click events while a popup message (like a `MessageBox`) is shown to the user.

### mouse_events_are_unique
The flag `mouse_events_are_unique` ensures, that the object won't receive a mouse event, when it is already in the state, the event would set.
The event only arrives, if the object is currently in a _different_ state than the one that would be set by the event.

---

> [!TIP]
> If you use [[Shared States]], you can edit the defined variable in your child of `StatefulObject` to load the predefined states when the object is created.<br/>
> Simply change the `new StateMachine(self)` to a constructor call that contains the predefined states, like `new StateMachine(self, standard_idle, standard_spawn, standard_die)` or something similar.

Read more on the concept of [[Shared States]].

---

# Reacting on state changes
There may be situations, when you'd like to get informed, when the state of the object changes.

An example could be a state, which runs a specific animation (like attacking or jumping), and you'd like to know, when it finished. Of course, you could simply use the `on_leave` function of the state or invoke a method, when the animation finished, but what, if you have _many_ states, attacking, moving, defending, jumping, falling, etc... There could be a dozen states or more, and all you want to know is, when the state _changes to something else_.

You don't want the same code a dozen times in each leave function of every state.

For this scenario, the `StatefulObject` defines a callback function:
```js
/// @func	on_state_changed(_state, _prev_state)
/// @desc	This callback gets invoked, when the state changed.
///			Useful to react on state changes, independent of the state.
///			The arguments are string; the name of the new and previous state.
on_state_changed = function(_state, _prev_state) {
```

It gets invoked directly from the state machine, whenever the current state changed. You receive the new and the previous state name as string arguments.
Just declare this method in your child object of StatefulObject and you will be informed.

# Reacting on sprite broadcasts
One often underrated feature of GameMaker is its ability to broadcast string messages from sprites (and sequences), while they are running.

Those can be very valuable to synchronize sounds to frames and other things, they are like _frame triggers_ on animations. Raptor's animation system is kind of a replacement of the sequences, so the `StatefulObject` will react only on _sprite broadcasts_, not on _sequence broadcasts_.

If you placed some broadcasts in a sprite like here...
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/3d452f2d-434f-43d7-a12e-e1e1ecdfd383)

...then, like with keyboard and mouse events, you will receive a `Broadcast state`. It's optional, like the input events, but you _may_ listen to a sprite broadcast in your object, if you want.

> [!TIP]
> To send multiple broadcasts from one sprite frame, create a _comma seperated list_, like `footstep, crunch`.

> [!TIP]
> _Sprite broadcasts_ are prefixed with `bc:` from the `StatefulObject`, followed by the string of the broadcast.<br/>
> In the example above, the state you receive, would be `bc:footstep`

The code reacting on this, could look like this:
```js
states
.add_state( // ... some other states ... )
.add_state("bc:footstep",
	function(sdata, prev_state) {
		play_sound(SFX_Knight_Walk1);
		return prev_state;
	}
);
```

# Reacting on input events
A simple single variable definition would not be enough to justify an entire object; there must be more in a `StatefulObject`. And there is!<br/>
_Much, much more._<br/>

When you click the `Events` buttons in GameMaker Studio on a `StatefulObject`, it shows a huge list of defined events on the screen.

No worries, this will not cost you performance! Most of those events fire rarely (or never). The `StatefulObject` just implements all of them with a one-liner call to `set_state(...)` when one of these events occurs. If you look closely at the picture, you can see in the description next to each event which state will be set.<br/>
This is the great interactivity feature of the `StateMachine`. You can receive inputs as states! And you can directly change to the follow-up state based on the input.

See how this works and why this is a really cool time-saver when you develop your game in the example below!

## The pre-declared events
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/bc02a5eb-a568-459b-bf07-dbcbd6f8f4b3)

## A real example
So, how can we use this?

```JS
// This is the Create event - you do not need to override ANY other event!

states
.add_state("idle", function() { sprite_index = my_idle_animation; })
.add_state("jump", function() { sprite_index = my_jump_animation; })
.add_state("run",  function() { sprite_index = my_run_animation; })
.add_state("walk", function() { sprite_index = my_walk_animation; })
.add_state("ev:key_press_W", function { vspeed = -4; return keyboard_check_pressed(vk_shift) ? "run" : "walk"; })
.add_state("ev:key_press_A", function { vspeed =  4; return keyboard_check_pressed(vk_shift) ? "run" : "walk"; })
.add_state("ev:key_press_S", function { hspeed = -4; return keyboard_check_pressed(vk_shift) ? "run" : "walk"; })
.add_state("ev:key_press_D", function { hspeed =  4; return keyboard_check_pressed(vk_shift) ? "run" : "walk"; })
.add_state("ev:key_press_vk_space", function { direction = 45; speed = 6; return "jump"; })
.set_state("idle);
```

So, what's going on here? 
We created _event states_. These are states that trigger when an event occurs. Their name always starts with `ev:` followed by the event name.<br/>
You can see in the screenshot above which events can be used and how they are named.

Let me explain the `key_*` events explicitly:
* The name is `key_press_*`
* The `*` is either an alphanumeric character, as shown above,
* Or any of the `vk_*` constants, GameMaker offers. See a full list [here in the GameMaker manual](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/Keyboard_Input.htm) 
* Function keys are named `vk_f1` through `vk_f12`

Of course, mouse events can be done in the same way. `mouse_enter` and `mouse_leave` are especially very useful because the object might want to change its rendering (or switch to an outlined view, maybe through the [Outline Shader Drawer](https://github.com/Grisgram/gml-outline-shader-drawer)?) when the mouse comes and goes.

---

Now let's drive this idea one step further.

_What if we could define such event states only once and have all the objects switch to an outlined view when the mouse enters them and back to normal when the mouse leaves them?_

_What if I have some more complex mixtures of animations, particle effects, and shaders going on in a state and I don't want to recode that several times?_

Well... Let me introduce you to [[Shared States]]!
