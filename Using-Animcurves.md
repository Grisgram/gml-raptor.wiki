By setting the `name` of a channel in an `AnimCurve`, you define, which property to animate. Name it `x` and you  animate the x-position, name it `image_alpha` and you fade-in/-out the sprite,... etc. And if you create a `x`, `y` and `image_alpha` channel in the same asset, you  animate all three properties at the same time!

### Supported built-in variables
If you name a channel like shown in the table below, the `Animation` will interpolate for this property of the object.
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

### Your own custom channel animations
`Animation` can be extended very simple through the `set_function(channel, function)` method, which allows you to create a function for any custom channel name you want to use.

Example: Say, you want to combine the scaling of some damage-shield sprite that is overlayed to your player sprite and want to do this in a single `Animation` with a single `AnimCurve`. When the player receives a level-up it shall scale up for a short time and return back to scale 1.0 (a simple bumping effect). To have two or more sprites animated, you would normally need two `Animations`, but you can combine that with a custom function.

Your `AnimCurve` could look like this: