# `raptor` objects for particles
When you define one or more layers for your particles in the `particle_layer_names` variable of your `RoomController` in a room, a `ParticleManager` instance is created for each layer named in the variable when the RoomController gets created.
This manager offers all functions you need to control your particles at runtime (see chapter below).

## The `ParticleManager` class
This class always gets created through the RoomController, you don't have to create one by yourself.

To access a ParticleManager in a Room, you use the `PARTSYS` macro.
* If you have only one single layer defined for your particles, you can simply use `PARTSYS.<function>` to invoke the ParticleManager.
* If you have specified an array for your layers, you access the ParticleManager for a layer through `PARTSYS[i].<function>`, where `i` is the `PARTSYS Index` you specified in the `Particle Editor` when exporting your code to `raptor`. See, how this all fits together? Good, then let's continue...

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
/// @param {string} particle_name	In the Particle Editor you have set a default particle type for an emitter,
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
/// @param {string} particle_name	In the Particle Editor you have set a default particle type for your emitter,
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
/// @param {string} particle_name	In the Particle Editor you have set a default particle type for your emitter,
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
/// @param {string} particle_name	In the Particle Editor you have set a default particle type for your emitter,
///					however, you MAY override this here by specifying a different particle type.
///					Normally you will leave this argument at its default.
static burst_at = function(xpos, ypos, name_or_emitter, particle_count = 32, particle_name = undefined) {
```

```js

```





## The `ParticleEmitter` object