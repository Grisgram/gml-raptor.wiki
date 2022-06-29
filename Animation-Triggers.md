Triggers are an extremely useful feature of `Animation`. You can define several points in time during the lifetime of a running `Animation` where you'd like to get informed to perform some action, like playing a sound or changing state (as shown in the examples of the previous page). You can even create a synchronization between multiple concurrent running `Animations` on different objects through triggers, when you set/change the state of other objects (like starting the "Hit" animation on an enemy when the own "Strike" animation reaches frame X, where the sword touches the enemy).

This is the list of available triggers in `Animation`:

| Trigger | Function | Description |
|---|---|---|
|Started|`add_started_trigger(func)`|Invoked on the first frame of an `Animation`.<br/>`func` receives 1 parameter: `data`.|
|Finished|`add_finished_trigger(func)`|Invoked on the last frame of an `Animation`.<br/>`func` receives 1 parameter: `data`.|
|Frame|`add_frame_trigger(frame,func,interval)`|Invoked on a specified _frame_ and if you set _interval_ to `true`, then _every x frames_ (The default for _interval_ is `false`).<br/>**IMPORTANT:** A trigger set up as _interval_ will fire _every x frames_, independent of the animation length, if it is looping!<br/>Example: Your animation runs _20 frames, 3 repeats_ and you set an interval trigger every _8 frames_. Then the trigger will fire on frames 8, 16, 24, 32,... and so on. It does _not_ reset when a loop is finished!<br/>`func` receives 2 parameters: `data, frame`.|
|Loop|`add_loop_trigger(func)`|If the `Animation` has more than 1 _repeats_ set, this gets invoked every time, one _loop_ of the `Animation` is finished (= the last frame has been reached).<br/>`func` receives 1 parameter: `data`.|

## ...and again: The allmighty data
You know that each `Saveable` object and each `StateMachine` own a `data` member to store any data in the instance you like.<br/>
The very same is true for the `Animation`. It also contains a `data` member and this member will be forwarded as first parameter to each `Trigger` callback. So you can easily share data between the triggers.

### Scoping of Triggers
Triggers are scoped to the `owner`, the game object holding the `Animation` in the same way as the state callbacks in a `StateMachine` are scoped to its owner. 

Each `Animation` puts one member into the `data` struct it holds. A pointer to itself in the `data.animation` variable.
This line runs in every `Animation` constructor:

`data.animation = self;`

So, you can easily access the running `Animation` from within any trigger by using `data.animation` in your trigger. 

---

Next to read: [[Animation Functions (Class)]]
