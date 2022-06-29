`StatefulObjects` are `Saveable` as they are normally your living objects and items in the game and should be part of your savegames, and they add one more variable definition.

![image](https://user-images.githubusercontent.com/19487451/175823388-cdcafa65-e4d5-42b7-bc32-dd3477e64411.png)

All children of this object automatically own a `StateMachine`. The variables' name is `states` and it already exists, when your `Create` event runs as it is declared in the `Variable Definitions`.

---

⚠️ **PRO-TIPP**: If you use predefined `State` instances, you can edit the defined variable in your child of `StatefulObject` to load the predefined states when the object gets created.
Simply change the `new StateMachine(self)` to a constructor call that contains the predefined states, like `new StateMachine(self, standard_idle, standard_spawn, standard_die)` or something similar.

Read more on the concept of predefined states in [[Shared States]].

---

`raptor` declares two children of the `StatefulObject`: The `RaceTable` and the `RaceObject`, which creates the benefit of random content being automatically stateful too.

# Reacting on input events
A simple single variable definition would not be enough to justify an entire object, there must be more in a `StatefulObject`. And there is!<br/>
_Much, much more._<br/>

When you click the `Events` buttons in GameMaker Studio on a `StatefulObject` it shows a huge list of defined events on the screen.

No worries, this will not cost you performance! Most of those events fire rarely (or never). The `StatefulObject` just implements all of them with a one-liner call to `set_state(...)` when one of these events happens. If you look closely at the picture you can see in the description next to each event, which state will be set.<br/>
And this is the great interactivity feature of the `StateMachine`. You can receive inputs as states! And directly change to the follow-up state based on the input.

See the example below, how this works out, and why this is a really cool time-saver when you develop your game!

## The pre-declared events
![image](https://user-images.githubusercontent.com/19487451/175947707-9ca50aed-2acb-4d5f-9b8f-2a52a58007e4.png)

## Wildcard events & data.last_key
There are two special event groups that can create additional `Wildcard event states`: The `key_press` and `key_up` events.

Whenever a key is pressed or released, this happens:
* The `StatefulObjects` checks, whether a specific state for this key exists (like `ev:key_press_W` or `ev:key_up_W`)
* If `Yes`, the `set_state(...)` function is invoked for exactly this key/button event
* If `No`, the wildcard state `set_state("ev:key_press_?")` (Note the question mark - which means "Any") is invoked.
* This is true for
    * `ev:key_press_?`
    * `ev:key_up_?`

In addition, _all key events_ will set `data.last_key` to the string representation of the key pressed or released.<br/>
For an alphanumeric key it will contain the key character (like `W`, `A`, `S`, `D`) and for named keys it contains the constance _as a string_, like `"vk_space"` or `"vb_escape"`.


## A real example
So, now how can we use this?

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
We created _event states_. These are states that trigger when an event happens. Their name always starts with `ev:` followed by the event name.<br/>
You can see in the screenshot above, which events you can use and how they are named.

Let me explain the `key_*` events explicitly:
* The name is `key_press_*`
* The `*` is either an alphanumeric character, as shown above,
* Or any of the `vk_*` constants, GameMaker offers. See a full list [here in the GameMaker manual](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/Keyboard_Input.htm) 
* Function keys are named `vk_f1` through `vk_f12`

Of course, mouse events can be done in the same way, especially `mouse_enter` and `mouse_leave` are very useful, because the object might like to change its rendering (or switch to an outlined view, maybe through the [Outline Shader Drawer](https://github.com/Grisgram/gml-outline-shader-drawer)?) when the mouse comes and goes.

---

Now let's drive this idea one step further.

_What if we could define such event states only once, and all the objects would switch to an outlined view when the mouse enters them, and back to normal, when the mouse leaves them?_

_What, if I have some more complex mixtures of animations, particle effects and shaders going on in a state and I don't want to recode that several times?_

Well... then I'd say: Welcome to [[Shared States]]!
