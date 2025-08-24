Particles are a great way to bring your scene to life. Be it small dust clouds on the floor, or snow/rain effects, that make your environment more immersive, or power-up enemy deaths, ship explosions and any other fast paced effects in your scene.

GameMaker offers `ParticleSystems` for this, and you can create `ParticleTypes`, that follow specific rules defined by a `ParticleEmitter`.
However, the particle system is quite complex because it offers an immense amount of options.

While latest GameMaker versions even offer a particle editor in the IDE, and a new asset type has been created for them, I still miss a comfortable way to _attach_ such effects to sprites, specific frames or even make an emitter follow an object.
While some of these features are possible with _Sequences_ and other IDE/runtime features, I am personally more on the coding-side, and not so much on the click-in-a-designer-side.

Therefore, `raptor` offers its own management of particles, a comfortable particle editor, an export interface for those particles, and the `raptor` engine has full integrated runtime support for those particles you define in the editor.

# Tool chain

## 1. Particle Editor
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/a7d29a9c-a34e-42e1-bcf2-2420151f7572)
![particle_anim](https://github.com/Grisgram/gml-raptor/assets/19487451/d10cc907-3a0b-46dd-a386-e7203e28a36b)

First of all, I would like to introduce you to the [Particle Editor](https://gamemakercasts.itch.io/particle-editor) by _Mickey from [GameMaker Casts](https://gamemakercasts.itch.io/)_, a fellow community member at the [GameMaker Kitchen discord](https://discord.gg/8krYCqr). He created an explicit `GML Raptor` export interface in his editor for me, to create GML source code, that you can copy directly to your game project.

When using the `raptor` particle engine, I strongly recommend, that you use this Particle Editor, as the export interface really saves you a ton of time.<br/>
Experiment with the tool, get used to it, and when you have your particle set up, choose "Export" in the editor.

## 2. Import to `raptor`
I will not do a complete documentation of the editor here, but I will write a short guide, on how to export to `raptor`.

<img width="395" height="369" alt="image" src="https://github.com/user-attachments/assets/a364a9fd-3828-4458-afd1-344d64302de1" />

On the `Information` tab, choose `GML Raptor` from the "Particle Type" dropdown box, and you will see these options:
|Option|Type|Description|
|--|--|--|
|`Particle`|string|The name of the particle type in your GML code.<br/>I normally name them equal to their emitter, but prefixed with `pt`. So, for the `emExplosion_Big`, I'd name the particles `ptExplosion_Big`|
|`Emitter`|string|The name of the emitter in your GML code.<br/>I normally prefix them with `em`, something like `emExplosion_Big`|
|`PARTSYS_Index`|int|This very important value needs a bit more explanation, read on below<br/>in the _RoomController Setup_|

## 3. Setup in the `RoomController`
The `RoomController` offers an instance variable that you should set in the room, where you want to use the particles: `particle_layer_names`.

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/d8e47ae3-fb05-4f7c-92c4-7ba0201ace87)

* If you do not have any particles in your room, leave the value as `undefined`.
* If you need only one layer to render your particles, just set it to a string value which holds the name of the layer, like `"Particles_Layer"`.
* If you have several layers of particles (like background and foreground particles), you may also set the variable to a string array, like<br/> `["Particles_Back", "Particles_Fore"]`

And this second, special case, when you have more than one layer for particles, is the moment, where the `PARTSYS Index` of the Particle Editor comes into play. To have the particles rendered through the first emitter of your array, set the index to 0, to render it through the second emitter, set it to 1. This value is the _array index_ of the `particle_layer_names`, where you want this effect to become visible.

---

> [!NOTE] 
> The _layer type_ of all layers that shall render particles must be `Instance Layer`!
> If you do not want to render your particles on static layers, the render mode `emitter_render.local` might be, what you are looking for. Read more about this in [[The ParticleEmitter Object]].

---

## 4a. Load the json Files directly
Since the _Particle Editor 2.0_ has been released, raptor contains a loading system which will load the particles automatically for the current room from the _Included Files_ of your project. All you have to do is to place the particle files there.

The `Particle_Configuration` script in the `_GAME_SETUP_` folder of the project contains the configuration constants about the paths, where to put the files.

Here is a short example:
```
datafiles/
    particles/
        global/
            darksmoke.particle
        rmMain/
            menu_sparks.particle
            sand_storm.particle
        rmSettings/
            checkbox_anim.particle
...and so on...
```

* You create a root folder in the datafiles that will hold all your games' particles
* In this folder, create a folder `global` and put all particle files in there, that shall be available _in every room of the game_.
* For every other room, simply create a folder with the room name and raptor will load and initialize all particles in there when you enter the room with that name

## 4b. The `setup_particle_types` Function
Another way (the _old way_, prior to Particle Editor 2.0) is to use the generated particles is through the script named `Particle_Configuration`. It is located in the `_GAME_SETUP_` section of the project template. It contains only one single function:
```js
function setup_particle_types() {
	
}
```

When you hit the `Export` Button in the `Particle Editor`, it copies a lot of GML code to the clipboard. Just open this script and paste the code generated into this function.

That's it! Now you can use your designed particles with `raptor`!

Now, with the particle types and emitters set up in your room, it's time to look at their usage in the _Room Designer_, in GameMaker and in code during runtime of your game.
Read on at [[Particle Effects Runtime]].