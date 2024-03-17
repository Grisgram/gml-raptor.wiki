The `Eye` can help you with many camera actions in your game, including [parallax scrolling](https://en.wikipedia.org/wiki/Parallax_scrolling) and following ("looking at") a specific object in the game all the time.

Let's start with the variable definitions:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/4ea22d6d-9c20-4ef6-96f6-508fb0f06fbb)

As you can see in the picture above, the `Eye` is also a [[Saveable|The Saveable Object]] object, so your runtime values will be part of the save game.

New variables:
|Variable|Description|
|---|---|
|`camera_index`|The camera to use|
|`stop_at_room_borders`|If `true` (the default), the `Eye` will automatically stop moving an axis that reaches the room borders|
|`parallax_enabled`|Enable this, if you have multiple layers that shall scroll at different speeds when the camera moves|
|`parallax_layers`|A string array containing the layer names that shall scroll|
|`parallax_factors`|A `real` number array that holds the speed multipliers for movement of each of the scrolling layers.<br/>The values will be matched by their index with the _parallax_layers_. This means, the first value is the multiplier of the first layer in the _parallax_layers_ array, the second one is for the second layer and so forth|

> [!IMPORTANT]
> The `Eye` can only act in a room, where Viewports & Cameras are activated!

## A real example
Let's look at this with a real example from a demonstration game:<br/>
![parallax-scrolling](https://github.com/Grisgram/gml-raptor/assets/19487451/70cc0847-9db9-4393-8f4d-af9be660516d)

Look closely at the background of the scene. Can you see, that the clouds and the trees are moving in a different speed than the world in the foreground? That's parallax scrolling!<br/>
It adds an illusion-of-depth to your scene and can spice up almost any moving world.

This demonstration has been created with an `Eye`, that had these settings:
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/152ca3d8-effe-49dd-beb7-ee43815c3078)

The room had four background layers ("bg0"..."bg3"), those were entered in the `parallax_layers` array.<br/>
The multipliers for those layers were `0.2`, `0.4`, `0.6` and `0.8`. You can read them as percentage ranging from 0..1, where 1.0 means 100%.<br/>
So, the backmost layer, the clouds, moved with 20% of the scroll speed and the trees with 40%, 60% and 80%.

