# `raptor` objects for particles
When you define one or more layers for your particles in the _particle_layer_names_ variable of your _RoomController_ in a room, a `ParticleManager` instance is created for each layer named in the variable when the _RoomController_ gets created.
This manager offers all functions you need to control your particles at runtime.

## The `ParticleManager` class
This class always gets created through the RoomController, you don't have to create one by yourself.

To access a ParticleManager in a Room, you use the `PARTSYS` macro.
* If you have only one single layer defined for your particles, you can simply use `PARTSYS.<function>` to invoke the ParticleManager.
* If you have specified an array for your layers, you access the ParticleManager for a layer through `PARTSYS[i].<function>`, where `i` is the `PARTSYS Index` you specified in the _Particle Editor_ when exporting your code to `raptor`. See, how this all fits together? Good, then let's continue...

The ParticleManager offers many useful function to start, control, burst or stop your particle effects. To understand the terminology, first a bit of theory.

## What is a particle, what is an emitter?
When you write with a pen on a sheet of paper, the tip of your pen is the _emitter_ and the ink that makes the words visible is the _particles_.<br/>
In other words, an _emitter_ creates _particles_. While you will not get exclusive control over each single particle you create (normally you create hundreds of them and they have their rules set through the _Particle Editor_), you _do_ have control over the emitter.<br/>

An emitter can _stream_ or _burst_ particles.<br/>
A _stream_ is a constant... well... stream of particles coming out of the emitter. Where exactly they appear is defined by the _emitter range_. How many appear, is defined by the _particles_per_frame_ argument.<br/> 
_Bursting_ particles is more like a one-shot effect (an explosion for instance or the dust bursting on ground when something big lands or jumps). As a _burst_ is not a _stream_, there is no _particles_per_frame_ argument, instead you define the intensity of the burst with a _particle_count_ argument. That many particles get created instantly, follow their rules until they die.

---

Continue reading in [[Emitter Functions]].
