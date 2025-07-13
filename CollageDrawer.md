Similar to the [[CanvasDrawer]], this object draws surfaces, but it does it in a smart way.

## What is a Collage?
The base for this object is the [Collage Library](https://github.com/tabularelf/Collage) by [tabularElf](https://github.com/tabularelf).\
He created a library with a great idea: Build entire texture pages at runtime. It is a good concept, and while we had to change lots of code in the library and fix many bugs, the core idea and the GPU- and render-mechanics of the library are great. At the time of writing this, we used a code base with version number 0.5, more or less a prototype, but it was all that was available, so we adapted it and integrated it into raptor.

In GameMaker, using `sprite_add` always creates a new texture page for the sprite. So, in a dynamic game, where you maybe load hundred sprites or more, you will have a hundred texture swaps per frame. This is going to kill your performance sooner or later and Collage targets exactly this problem: Put all those together on _one_ texture page, thus removing dozens of texture swaps.

You create a compilation, a series of images, sprites, files, file strips, surfaces, even whole sprite-sheets with several rows and columns and multiple sprites on one sheet and images from the internet and the library will pack them together onto one single texture page (to be more exact: to as many texture pages as you tell it to).

## What is the CollageDrawer?
This is the game object that brings your collages to life. It renders any sprite contained in any collage with only three variable definitions:

<img width="554" height="79" alt="image" src="https://github.com/user-attachments/assets/ac99d2b6-e552-45c6-a477-bb4c079b99ed" />

|Variable|Description|
|---|---|
|`draw_on_gui`|This variable should be well known to you from many other raptor objects. Of course, this objects lets you also select, whether it shall draw on the GUI event or in the world space|
|`collage_name`|The name of the collage to use|
|`sprite_name`|The name of the sprite in the named collage to render|

It's as easy as that!

In contrast to the original source code of collage, we removed many double definitions in the library. You work normally with the "green" variables, like image_speed, image_index, fps, image_angle and all those. Also the scaling is simply taken from the green variables, so you can place your drawer either directly in the room and apply the settings or you create it in code, or you just _skin_ it. Yes! As the drawer is a raptor object, it is fully skinnable, respects themes and can even be initialized through the [[Raptor RichJson Format]] in a data file.
This means, it can be hot-patched through a download from your game server without any restrictions and assumptions (like squared sprites in a file strip).

## Raptor's Collage Interface
We removed the public interface from collage and created a builder pattern syntax to interact with the library. This gives you a consistent way to create the content and completely removes the need to care about async events in HTML mode or image downloads from your server. It is all handled internally by raptor, even the async callbacks. You just don't need to care.

You start interacting with collage through the `COLLAGE` macro, which resolves to a (singleton) `CollageManager` instance. This is the interface class we created to interact with the library.

It offers these methods:

## Collage Management Methods
### for_collage
Set the "focus" of the CollageManager to the name of the collage you specify with this function. This _does not create the collage for you_, as creating requires more information. See the `create` method below.

You don't need to care about batching anymore. The `CollageManager` keeps track of all batches and finishes or creates batches for you. 

The collage, you activate with this function is now referred to as the _selected collage_ for the following function definitions.
```js
/// @func	for_collage(_name)
/// @desc 	Begin a chain for the collage identified by _name
static for_collage = function(_name) {
```

### create
Creates a new collage instance. This method is "safe" to call. If the selected collage already exists, this function does not destroy or overwrite it, it just returns in this case. So you may run through your builder tree multiple times without creating zombie instances.
```js
/// @func	create(_width = 4096, _height = 4096, _crop = __COLLAGE_DEFAULT_CROP, _margin = 0, _optimize = __COLLAGE_DEFAULT_OPTIMIZE)
/// @desc	Create a new collage with the specified data,
///		ONLY IF IT DOES NOT ALREADY EXIST!
///		To recreate a collage, use .destroy().create()
///		NOTE: This function also starts batching mode.
static create = function(
	_width = 4096, _height = 4096, 
	_crop = __COLLAGE_DEFAULT_CROP, 
	_margin = 0, 
	_optimize = __COLLAGE_DEFAULT_OPTIMIZE) {
```

### destroy<br/>clear
```js
/// @func	destroy()
/// @desc	Destroys the currently selected collage
static destroy = function() {
```
```js
/// @func	clear()
/// @desc	Remove all images and reset the selected collage
static clear = function() {
```

### get
```js
/// @func	get(_collage_name)
/// @desc	Retrieve the collage instance stored as _collage_name
///		NOTE: This retrieves the collage instance from the original library
static get = function(_collage_name) {
```

### exists
```js
/// @func	exists(_collage_name)
/// @desc	Checks whether a collage with the specified name exists
static exists = function(_collage_name) {
```

### sprite_exists<br/>sprite_sheet_exists
```js
/// @func	sprite_exists(_name)
/// @desc	Check whether a sprite with the given name exists in the collage
static sprite_exists = function(_name) {
```
```js
/// @func	sprite_sheet_exists(_name) 
/// @desc	Check whether a sprite sheet with the given name exists in the collage
static sprite_sheet_exists = function(_name) {
```

### push_to_vram<br/>remove_from_vram
Pushes or removes a collage from graphics card's memory.
```js
/// @func	push_to_vram()
/// @desc	Preload all texture pages of the current collage into graphics card memory
static push_to_vram = function() {
```
```js
/// @func	remove_from_vram()
/// @desc	Free memory on the graphics card by unloading all pages of this collage
static remove_from_vram = function() {
```

### is_waiting_for_async_images
```js
/// @func	is_waiting_for_async_images()
/// @desc	Returns whether any async manager still waiting for images to be loaded
static is_waiting_for_async_images = function() {
```

## Batch Methods
While we expose access to collage's batch methods, we recommend, that you let the CollageManager do the hard work and manage batching for you. The raptor version of the library is designed to provide you a transparent way to "just add your images to the collage" without having to think too deep about the details. Batch mode is activated and deactivated for you, but you are allowed to override the behavior if needed.

### start_batch<br/>clear_batch<br/>finish_batch
```js
/// @func	start_batch()
/// @desc	Begin a batch on the selected collage
static start_batch = function() {
```
```js
/// @func	clear_batch()
/// @desc	Clear the current batch on the selected collage
static clear_batch = function() {
```
```js
/// @func	finish_batch(_crop = true)
/// @desc	Finish the current batch for the selected collage,
///		optionally crop any unused space around the textures (default: true)
static finish_batch = function(_crop = true) {
```
### is_in_batch_mode
```js
/// @func	is_in_batch_mode() 
static is_in_batch_mode = function() {
```

## Content Management Methods

```js
```

```js
```

```js
```

```js
```

```js
```

```js
```

```js
```

```js
```

```js
```

```js
```

```js
```



