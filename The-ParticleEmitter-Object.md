There is also an object available in `raptor`, which you can put directly on a layer in your room, the `ParticleEmitter`. <br/>
It can be found in the `_gml_raptor_/_generic_objects_` folder of the project templates.

This object is also used by the `ParticleManager` when you _create_ or _clone_ additional emitters in your scene. Read more about this in [[Multiple Emitters]].

# Variables of the ParticleEmitter
The object offers a range of variables to set at design time in the room editor or at runtime.<br/>
When you _create_ or _clone_ an emitter, the methods of the `ParticleManager` take care about the details here.

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/3f586990-28fa-45a8-8fb0-36366a48052e)

|Variable|Type|Description|
|---|---|---|
|`partsys_index`|integer|If you read the documentation to this point, you very likely already know, that this is either `undefined` if you have only one layer to render particles, or that this is the index for the `PARTSYS` macro and the index you set in the _Particle Editor_ when you created your particle effect|
|`follow_instance`|object instance|Set this pointer to any instance in your room, to make the emitter follow that instance|
|`scale_with_instance`|bool|More often than not your instances might change their size/scaling during their lifetime. Set this to true to have the emitter also scale with the instance in the scene|
|`emitter_name`|string|The unique name of the emitter|
|`stream_on_create`|bool|True, if this emitter shall start streaming particles immediately when created. Default = false|
|`stream_start_delay`|real|The number of frames to wait, before actually streaming|
|`stream_particle_name`|string|In the _Particle Editor_ you set a default particle for an emitter, however, when you add an emitter manually to the scene, the emitter doesn't know about that default, so you have to set the name of the particle type to spread here|
|`stream_particle_count`|integer|The _particles per frame_ to emit in streaming mode|
|`burst_particle_name`|string|Same as with _stream_particle_name_, the manually added object has no information about the default particle name|
|`burst_particle_count`|integer|The number of particles to burst in one go|

# Follow offset
When you try to attach your emitter to an instance for the very first time, you will recognize, that the emitter is placed exactly at the `x/y` coordinates of its parent (the instance it follows).<br/>
Even if this is a natural default, in most cases, you will not want the emitter to spread exactly at this coordinates. You will want an _offset_ to the parent. Imagine the thrust beam of a space ship. If the ship is flying to the right, you will likely want the beam to appear in the middle of the ship (vertically) and on its left edge (behind the ship, horizontally).<br/>A toch flame will likely not spread in the top left corner of the torch, but more in the center of the object.

These offsets are very specific, spezialized for each single object.

_Follow instance_ works as a delta mechanism, means, that, if the parent moved 5 pixels to left, the emitter will also move 5 pixels to the left.<br/>
Knowing this, makes defining the offset very easy:

After attaching an emitter to an instance, just set the emitter position!<br/>
Here's an example (The example uses the `raptor` macros for edges of instances, so you also see a good usage scenario for them here):

---
**NOTE:** This example shows the very basic "all-manually" way of attaching an emitter. There are _much better ways_ to do this as you will see in the examples below this one!<br/>
Also, this example does not use object pools. To be honest, this example shows kind of a way "how to **not** do it". Keep that in mind, as negative examples also help you understanding, how to do it right.
---

```js
var ship = instance_create(VIEW_CENTER_X, VIEW_CENTER_Y, "ShipLayer", SpaceShip);
var ship_left, ship_middle;
with(ship) {
    ship_left = SELF_VIEW_LEFT_EDGE;
    ship_middle = SELF_VIEW_CENTER_Y;
}
var emitter = instance_create(VIEW_CENTER_X, VIEW_CENTER_Y, "BeamLayer", ParticleEmitter);
with(emitter) {
    follow_instance = ship;
    x = ship_left;
    y = ship_middle;
    scale_with_instance = true;
}
```