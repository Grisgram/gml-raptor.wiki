## What is a UI-Theme?
A set of colors with standard names that you can use throughout your game to have a consistent look and feel.

If you set up a theme for your game, you have those colors available through predefined named `macros` _and_ as `scribble colors` with the same name.

### Why Should I Use It?
Because this is the most easy way to ensure a consistent set of colors through your entire game, for all dialogs.

Instead of using RGB (or BGR) values in your scribble texts, just use named colors, so you can change a color in the entire game by simply adapting _one single rgb value in the theme_. I have seen so many developers struggle with text colors, where they had epic "search & replace" sessions in .json files, the source code, even in the serverside database of their game, just to get one single color exchanged.

Use themes, create a [SPOT](https://en.wikipedia.org/wiki/Single_source_of_truth) (Single Point of Truth), also called `SSOT` (Single Source of Truth) for your coloring!

This also includes inheritance on all levels. To change the look of all Buttons in your game, simply set a skin for the `TextButton` object, and every child of it will also inherit the skin. It works like CSS, just better. 

> [!NOTE]
> For `raptor-pro` users:\
> You may also create your themes as json files, as they are fully compatible to raptor's [[RichJson|https://github.com/coldrockgames/doc-rich-json/wiki]] format. They can be loaded through `UI_THEMES.load_theme_async(...)`

## Colors of a Theme
You can access each color of the active theme through global `#macros` (the very left column in the table below). Due to the fact, that behind these macros, global variables are defined, you can even use these names in the `variable definitions` of your objects (in fact, all the raptor UI controls do exactly that to align with the current theme).

If you do not set any theme, there's always the `default` theme (or _global_ theme, if you prefer) active in your game. In the [[Example Project]], theming is demonstrated. You can switch there between several themes in the demo.

These colors define your theme, the default RGB values shown are raptor's default theme colors:

|Color name|Default RGB|Description|
|---|---|---|
|**Your CI colors**|||
|`THEME_MAIN`  | ![image](https://github.com/Grisgram/gml-raptor/assets/19487451/179abf66-d6b2-4768-a337-8f972d468448) `#6969E5`|The main color of your theme, the main CI (corporate identity) color|
|`THEME_BRIGHT`| ![image](https://github.com/Grisgram/gml-raptor/assets/19487451/1e2e5ffd-23e7-440f-bbe5-cc5ebc8427bd) `#8787FF`|A brighter version of the `main` color|
|`THEME_DARK`  | ![image](https://github.com/Grisgram/gml-raptor/assets/19487451/7a58e3dc-89b7-4037-9d96-634337ec7b7d) `#4B4BA5`|A darker version of the `main` color|
|`THEME_ACCENT`| ![image](https://github.com/Grisgram/gml-raptor/assets/19487451/8d7e3795-a1e5-4bd3-be51-215da508befc) `#AA11FF`|An accent color (mostly a bit brighter than `main`,<br/>if you want to highlight something in your text)|
|**Greyscales**|||
|`THEME_WHITE` |![image](https://github.com/Grisgram/gml-raptor/assets/19487451/9c034c66-2512-4945-a121-f448b6451d52) `#FAFAFA`|The color to use for white|
|`THEME_BLACK` |![image](https://github.com/Grisgram/gml-raptor/assets/19487451/61eb19d1-9e74-43bb-bd92-1a06b03e770e) `#070707`|The color to use for black|
|`THEME_SHADOW`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/a8685302-5aa9-4396-8bb9-63de88383ba9) `#808080`|Shadow color|
|**UI controls**|||
|`THEME_CONTROL_DARK`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/af558cc3-84e4-46e1-a5e9-f1f2e00a8168) `#A0A0A0`|Dark control color|
|`THEME_CONTROL_BACK`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/ba196561-403f-43d2-bbd7-066f6018bf9b) `#C0C0C0`|Control background color|
|`THEME_CONTROL_BRIGHT`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/b04dd939-db47-49ea-80e8-8f6ddcd103ce) `#E0E0E0`|Light control color|
|`THEME_CONTROL_TEXT`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/61eb19d1-9e74-43bb-bd92-1a06b03e770e) `#070707`|Text color|
|`THEME_WINDOW_BACK`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/9c034c66-2512-4945-a121-f448b6451d52) `#FAFAFA`|Window background color|
|`THEME_WINDOW_FOCUS`|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/c6041d5b-f67a-4d61-9169-7399075a95a3) `#4080FF`|Window focus border|

# The UiThemeManager
One instance of this class is created at game startup for you. You can reach it through the global `UI_THEMES` macro.<br/>
It is used to manage all known themes and offers methods to switch, add, remove or get a theme reference.

### UiThemeManager Functions
```js
/// @function add_theme(_theme, _activate_now = false)
/// @description Add a theme to the manager. If a theme with the same name already exists,
///              it is overwritten.
static add_theme = function(_theme, _activate_now = false) {
```
```js
/// @function activate_theme(_theme_name)
/// @description Activate a registered theme. Requires room_restart.
static activate_theme = function(_theme_name) {
```
```js
/// @function remove_theme(_theme_name)
/// @description Delete a registered theme.
static remove_theme = function(_theme_name) {
```
```js
/// @function get_theme(_theme_name)
/// @description Access a registered theme through its name.
static get_theme = function(_theme_name) {
```

### Access The Currently Active Theme
You have seen the `THEME_*` macros above, which let you access the predefined colors directly.<br/>
In addition to them, there is also an `THEME` macro available, which points to the _instance_ of the active theme. So you can access any custom added colors of the active theme through `THEME.your_color`. This also _works in variable definitions_ of your objects (see the last chapter at the bottom of this page).


## The UiTheme Class
As you can see in the `DefaultTheme` you received with the project template in the `_gml_raptor_ui_/themes` folder, this is a simple, straightforward class, which just holds some color values:
```js
function DefaultTheme(_name = "default") : UiTheme(_name) constructor {

	// "Your" colors
	main		= CI_GLOBAL_MAIN;
	bright		= CI_GLOBAL_BRIGHT;
	dark		= CI_GLOBAL_DARK;
	accent		= CI_GLOBAL_ACCENT;

	// Greyscales
	white		= CI_GLOBAL_WHITE;
	black		= CI_GLOBAL_BLACK;
	shadow		= CI_GLOBAL_SHADOW;

	// UI controls
	control_back	= CI_GLOBAL_CONTROL_BACK;
	control_dark	= CI_GLOBAL_CONTROL_DARK;
	control_bright	= CI_GLOBAL_CONTROL_BRIGHT;
	control_text	= CI_GLOBAL_CONTROL_TEXT;
	window_back	= CI_GLOBAL_WINDOW_BACK;
	window_focus	= CI_GLOBAL_WINDOW_FOCUS;
}
```

However, if you prefer to set your colors through method calls instead of assigning variables, it also offers methods for each theme region:
```js
/// @function set_colors(_main, _bright, _dark, _accent)
/// @description Set the four "colorful" values of a theme in one go.
static set_colors = function(_main, _bright, _dark, _accent) {
```
```js
/// @function set_grayscales(_white, _black, _shadow)
/// @description Set the three "greyscale" values of a theme in one go.
static set_grayscales = function(_white, _black, _shadow) {
```
```js
/// @function set_control_colors(_control_back, _dark, _bright, _text, _window_back, _window_focus)
/// @description Set the "ui controls" values of a theme in one go.
static set_control_colors = function(_control_back, _dark, _bright, _text, _window_back, _window_focus) {
```

## UiTheme Class Reserved Words
The `UiTheme` class holds two reserved words, which you may not use for _color names_:
|Reserved|Used for|
|---|---|
|`name`|This variable holds the name of the theme and must contain a string, not a color|
|`scribble_colors`|This variable may be assigned by you as a `struct`, containing all colors of this theme, that shall be available in _scribble_ to colorize your text|

### scribble_colors Example
```js
function YourTheme(_name = "yourname") : UiTheme(_name) constructor {
	// "Your" colors
	// ... your colors ...

	// The colors in the "scribble_colors" struct will be added to
	// the scribble libraries' known colors when this theme gets
	// activated
	// In scribble this can be used as "This text is [positive]a positive one[/]"
	scribble_colors = {
		positive = c_green,
		negative = c_red
	}
}
```

### The DefaultTheme
As mentioned above, one theme is delivered to you with the project template as the default theme of raptor.
> [!CAUTION]
> DO NOT DELETE THIS THEME.<br/>
> It used by raptor core on game start to initialize the first theme, as there must always be an active theme in the game!<br/>
> You may adapt all the values, or create your own theme, but do not delete the default theme!

# Extending themes with new colors
As the `UiTheme` class is a simple code class, you are free to create any additional color values in a theme.<br/>
However, keep in mind, that for each color, there's also a global variable defined (the `THEME_*` colors mentioned at the top of this page), so to fully integrate additional colors, you should _also_ defined those variables for your new colors, to have them integrated seamlessly into your game's code.

## Using extended colors for object variable definitions
When you look at the default values of the variable definitions of a control, you can see, that the `THEME_*` macros are used a lot here to settle default colors on controls.

Here is a small example:<br/>
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/ff154550-ea0a-42e2-b008-c6fa5294a17d)

This means, GameMaker is capable of interpreting at least macro definitions in variables of type "Colour". This means, we can use our extended colors in these variable definitions, too.

Even without defining a new global variable for it, because the `UiThemeManager` also offers this global macro for us: `THEME`, which is a reference to the _theme instance_, that is currently active!<br/>
So, even if we don't want to create a global macro + variable for each extended color, it is still usable here!

This image is taken from a game of mine:
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/c07283fd-de64-4e68-bc92-48efe36f193a)

The theme (at least a part of it, to keep the text smaller here), looks like this:
```js
function DigiTheme() : DefaultTheme() constructor {

	btn_dark = #CCCCCC; // button, when no mouse is over (for color anim)
	
	accent = #FFD800;

}
```

I simply derived from the `DefaultTheme()` (which keeps the name "default" and overwrites the raptor-default, which is ok in this game, as it uses only one single UiTheme), and there I just add a new color, `btn_dark` and I also overwrite the `accent` color of the default theme with some yellow-ish value.

And this `btn_dark` can be used now to change variable definitions!

I hope, this little trick helped you even more to see, how powerful, but still on the _SPOT_, themes are!
