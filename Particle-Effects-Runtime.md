# `raptor` objects for particles
When you define one or more layers for your particles in the _particle_layer_names_ variable of your _RoomController_ in a room, a `ParticleManager` instance is created for each layer named in the variable when the _RoomController_ gets created.
This manager offers all functions you need to control your particles at runtime (see chapter below).

## The `ParticleManager` class
This class always gets created through the RoomController, you don't have to create one by yourself.

To access a ParticleManager in a Room, you use the `PARTSYS` macro.
* If you have only one single layer defined for your particles, you can simply use `PARTSYS.<function>` to invoke the ParticleManager.
* If you have specified an array for your layers, you access the ParticleManager for a layer through `PARTSYS[i].<function>`, where `i` is the `PARTSYS Index` you specified in the _Particle Editor_ when exporting your code to `raptor`. See, how this all fits together? Good, then let's continue...

The ParticleManager offers many useful function to start, control, burst or stop your particle effects. To understand the terminology, first a bit of theory.

## What is a particle, what is an emitter?
When you write with a pen on a sheet of paper, the tip of your pen is the _emitter_ and the ink that makes the words visible is the _particles_.<br/>
In other words, an _emitter_ creates _particles_. While you will not get exclusive control over each single particle you create (normally you create hundreds of them and they have their rules set through the Particle Editor), you _do_ have control over the emitter.<br/>

An emitter can _stream_ or _burst_ particles.<br/>
A _stream_ is a constant... well... stream of particles coming out of the emitter. Where exactly they appear is defined by the _emitter range_. How many appear, is defined by the _particles_per_frame_ argument.<br/> 
_Bursting_ particles is more like a one-shot effect (an explosion for instance or the dust bursting on ground when something big lands or jumps). As a _burst_ is not a _stream_, there is no _particles_per_frame_ argument, instead you define the intensity of the burst with a _particle_count_ argument. That many particles get created instantly, follow their rules until they die.

## Emitter functions in the ParticleManager
When you have your ParticleManager obtained through `PARTSYS` or `PARTSYS[i]`, you control your particles with:

### stream
```js
/// @function		stream(name_or_emitter, particles_per_frame = 1, particle_name = undefined)
/// @description	start streaming particles at a specified rate
/// @param {string} name_or_emitter	The emitter name you set in the Particle Editor
/// @param {int}    particles_per_frame The number of particles to emit each frame
/// @param {string} particle_name	In the Particle Editor you set a default particle type for an emitter,
///					however, you MAY override this here by specifying a different particle type.
///					Normally you will leave this argument at its default.
static stream = function(name_or_emitter, particles_per_frame = 1, particle_name = undefined) {
```

### stream_at
```js
/// @function		stream_at(xpos, ypos, name_or_emitter, particles_per_frame = 1, particle_name = undefined)
/// @description	start streaming particles at a specified rate and at a specified coordinate
///			ATTENTION! This method will move the emitter range to the specified coordinates!
/// @param {real}   xpos		The new x-position of the emitter range
/// @param {real}   ypos		The new y-position of the emitter range
/// @param {string} name_or_emitter	The emitter name you set in the Particle Editor
/// @param {int}    particles_per_frame The number of particles to emit each frame
/// @param {string} particle_name	In the Particle Editor you set a default particle type for your emitter,
///					however, you MAY override this here by specifying a different particle type.
///					Normally you will leave this argument at its default.
static stream_at = function(xpos, ypos, name_or_emitter, particles_per_frame = 1, particle_name = undefined) {
```

### stream_stop
```js
/// @function		stream_stop(name_or_emitter)
/// @description	stop streaming particles.
/// @param {string} name_or_emitter	The emitter name you set in the Particle Editor
static stream_stop = function(name_or_emitter) {
```

### burst
```js
/// @function		burst(name_or_emitter, particle_count = 32, particle_name = undefined)
/// @description	One time particle explosion burst
/// @param {string} name_or_emitter	The emitter name you set in the Particle Editor
/// @param {int}    particle_count	The number of particles to emit at once
/// @param {string} particle_name	In the Particle Editor you set a default particle type for your emitter,
///					however, you MAY override this here by specifying a different particle type.
///					Normally you will leave this argument at its default.
static burst = function(name_or_emitter, particle_count = 32, particle_name = undefined) {
```

### burst_at
```js
/// @function		burst_at(xpos, ypos, name_or_emitter, particle_count, particle_name)
/// @description	one time particle explosion burst at a specified coordinate
///			ATTENTION! This method will move the emitter range to the specified coordinates!
/// @param {real}   xpos		The new x-position of the emitter range
/// @param {real}   ypos		The new y-position of the emitter range
/// @param {string} name_or_emitter	The emitter name you set in the Particle Editor
/// @param {int}    particle_count	The number of particles to emit at once
/// @param {string} particle_name	In the Particle Editor you set a default particle type for your emitter,
///					however, you MAY override this here by specifying a different particle type.
///					Normally you will leave this argument at its default.
static burst_at = function(xpos, ypos, name_or_emitter, particle_count = 32, particle_name = undefined) {
```

### spawn_particles
This function utilizes a special feature from GameMaker. It offers a way to create some particles at a specific location without an emitter. As you normally always have an Emitter at hand, if you created your particles through the Particle Editor, this function is rarely used. 
You do not need an emitter to use it, but keep in mind, that the "virtual emitter range" for the particles spawned by this function has a range of zero. The will appear _exactly_ at the specified x/y coordinates, without any range or random distribution.
```js
/// @function		spawn_particles(xpos, ypos, particle_count, particle_name)
/// @description	spawn particles at a specified position without an emitter
/// @param {real}   xpos		The x-position to spawn particles at
/// @param {real}   ypos		The y-position to spawn particles at
/// @param {int}    particle_count	The number of particles to emit
/// @param {string} particle_name	The name of the particle type to spawn
static spawn_particles = function(xpos, ypos, particle_count, particle_name) {
```

## Emitter ranges
Each emitter has a _range_. This is a geometric shape (a rectlange, a diamond, an ellipse or a line) with a specific width and height. When you stream or burst particles, the emitter distributes them randomly, based on an algorithm, inside its _range_. You define the shape, dimension and algorithm used for a range in the `Particle Editor`.<br/>
However, at runtime there will be the need to set the range at specific coordinates (imagine a flame-effect for a torch, where you emit fire particles to make the flame come to life,... you will want to move the range near the center of the torch, where the flame starts).

You control the range of an emitter with these functions:






## The `ParticleEmitter` object