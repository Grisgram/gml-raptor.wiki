Beside all the subsystems and objects in `raptor`, as in any other platform, there are also some functions, scripts, and other helpers that can make your life easier.

I want to encourage you to take a look into the `Tools` folder of the project template inside the `_gml_raptor_` folder.
Almost all of the utils have a quite comprehensive File Comment Header at the top explaining what the class is used for.

To name the most useful contents of the `Tools` folder, here is an almost-complete list:

*This page will be updated after the initial release of `raptor`, but for now the list of classes here is too long to delay the release only for documentation*

| | |
|---|---|
|[[ObjectPool]]|Push/Pull instances instead of creating and destroying them|
|`LinqArray`|If you know C#, then you know Linq. This is an array implementation that lets you work with methods like `.Where(..).Skip(2).Select(...)` as you know it from the .net world|
|`RingBuffer`|A standard [RingBuffer](https://en.wikipedia.org/wiki/Circular_buffer) (wikipedia link) implementation, that keeps _the last n entries_ of anything. Easy to use, very performant|
|[[ListPool]]|A simple list extension with a `process_all` method. It's the base for the [[StateMachine]] and [[Animation]] pools of `raptor`|
|`Files`|A group of _very handy_ helpers to load/save files with high performance due to buffer usage. This is one of the most important bases for the [[Savegame system]].|
|`Strings`|String helper functions, like `sprintf`, `starts_with`, `ends_with`, `skip_start`, `skip_end` and many more|
|`Structs`|Some struct enhancements for nested structs, like `set_by_path`, `get_by_path`, `integrate`, `join`...|
|`Sequences`|Sequence helpers that allow exchanging instances, storing data in sequences at runtime and much more|
|`PopupManager`|A basic helper system for overlays and popups|
|`Buffers`|Buffer management, encrypting, hex-dumps for debugging and more|
|`ParticleManager`|Helps in organizing particle systems, types and emitters|
|`override`|A helper function that lets you override object methods by keeping a reference to the original as `base`|
|[[CanvasDrawer]]|A wrapper object for the _Canvas_ library by @tabularelf which draws a Canvas as if it were a sprite|
|[[Little Helpers]]|A group of functions that did not fit anywhere else, like `is_any_of(..)`, `is_between(..)` and similar micro functions|
|`SpriteDim`|`var dims = new SpriteDim(sprite_index);`<br/>A small utility class, that reads the dimensions and nine-slice information from a sprite index. You often need the "unscaled" original values of a sprite or its nine-slice information. With this class, all information is at hand without having to invoke `sprite_get_this` and `sprite_get_that` and `if (sprite_this_or_that != -1)` all the time. Look into the class, its small and handy|
|`UnitTest`|A complete unit testing suite for your data classes. Look into the `_unit_tests_` folder to see how you can test your code!|
