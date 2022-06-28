The `Animation` class is a powerful tool that will "feel like a sequence" when you use it, but it is not. It's more than that (and less, at the same time). What I tried to achieve with `Animations` is to have a quick way of modifying one or more properties (built-ins, like `x`, `y`, `speed`, `angle`, `alpha`,... etc) over time without having to create a sequence asset for each of those _and without doing by-frame calculations in the step event of each object_.<br/>
This would only lead to messy code, that is not reusable and almost impossible to maintain within a reasonable timeframe.

## Animation vs. Sequence
While sequences are ok as an idea in GameMaker, not great, but ok, they still struggle with lots of bugs that made them almost unusable for me and so I turned away from them beside of making static _cutscenes_ or simple _UI animations_ like sliding buttons and things like that. They are ok for that, but, in my oppinion they are the wrong tool for any kind of dynamic movement that shall interact with the current scene in any way.

The biggest flaws in sequences:
* They create their own instances when started and we have to use `sequence_instance_override_object` to replace the object from the sequence with one in the scene. With _one_. What if a sequence shall move a pair or a group of objects? Will it replace _one of them at random_? The first one? The last one? This is not reliable or in any form maintainable. It's a mixture of designer-work and coding in no particular scheme. So... do static cutscenes, but that's it.
* Sequences are independent from the scene. But at the same time so static when it comes to move distance or any dynamic changing values. More or less you are forced to create multiple sequences for the same thing just because they shall move a bit further or faster or rotate a bit more or less. It's conceptual, an architectural problem, sequences have. Again, for static cutscenes ok, but the usability almost ends there.

What sequences do, is, more or less, interpolating `AnimCurves` on objects over time. And when we look closer at the `AnimCurve` feature of GameMaker, we quickly find out, that they are a super powerful tool to interpolate (_animate..._) any value over time.<br/>
And the best thing on `AnimCurves` is, that they can contain _multiple curves in a single AnimCurve asset_.

And this is, what the `Animation` class uses in a super-easy and intuitive way that requires no further coding. You _may_ add code to `Animations`, you can register callbacks (they are called `Triggers` in the `Animation`), but you don't have to. But if you do, your code is at the same place, which makes any `Animation` easy to maintain.

## Animation and AnimCurves
When starting/creating an `Animation`, you must supply 
* The _object_ to animate (who gets animated)
* A _delay_ (when shall it start from now)
* A _frame count_ (how long shall it last)
* And finally an _AnimCurve_ (_what_ in the object is animated)

And this final point makes the power of the `Animation` class.<br/>
As I mentioned above, one single `AnimCurve` asset can have multiple curves in it. And each curve has a `name`. So I thought, _"What if the NAME of the curve represents the property to animate?"_. And this was the solution to make this powerful class real.

By setting the `name` of a curve, you define, which property to animate! Name it `x` and you  animate the x-position, name it `image_alpha` and you fade-in/-out the sprite,... etc. And if you create a `x`, `y` and `image_alpha` curve in the same asset, you  animate all three properties at the same time!

### Supported built-in variables
If you name a curve like shown in the table below, the `Animation` will interpolate for this property of the object.
| Built-in variable | Description |
|---|---|
|`x`		|Horizontal position|
|`y`		|Vertical position|
|`hspeed`	|Horizontal speed|
|`vspeed`	|Vertical speed|
|`speed`	|Speed (together with `Direction`)|
|`directon`	|Moving direction|
|`image_alpha`	|Transparency|
|`image_blend`	|Image coloring|
|`image_xscale`	|Horizontal scale|
|`image_yscale`	|Vertical scale|
|`image_scale`	|Special combined value: modifies image_xscale and image_yscale together|
|`image_angle`	|Rotation of the sprite|
|`image_index`	|Subimage of the sprite|
|`image_speed`	|Animation speed|
