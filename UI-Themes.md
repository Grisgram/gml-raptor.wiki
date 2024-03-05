## What is a UI-Theme?
A set of colors with standard names that you can use throughout your game to have a consistent look and feel.

If you set up a theme for your game, you have those colors available through predefined named `macros` _and_ as `scribble colors` with the same name.

## What is a UI-Skin?
A set of sprites that define the look of all UI Elements throughout your game. You define the buttons, checkboxes, radiobuttons, window frames, etc...

If you set up multiple skins for your game, you switch between them at will. As an example, imagine your game plays partially in the "underworld" and on the "surface" of the world. While in the underworld, the UI could look darker, demonic, with fire elements and on the surface it could have a friendly, clean look. Just switch the skin when you switch room between surface and underworld, and an effect like this is only an effort of a single line of code!

### Why should I use it?
Because this is the most easy way to ensure a consistent set of colors through your entire game, for all dialogs.

Instead of using RGB (or BGR) values in your scribble texts, just use named colors, so you can change a color in the entire game by simply adapting _one single rgb value in the theme_. I have seen so many developers struggle with text colors, where they had epic "search & replace" sessions in .json files, the source code, even in the serverside database of their game, just to get one single color exchanged.

Use themes, create a [SPOT](https://en.wikipedia.org/wiki/Single_source_of_truth) (Single Point of Truth), also called `SSOT` (Single Source of Truth) for your coloring!

## Colors of a theme
You can access each color of the active theme through global `#macros` (the very left column in the table below). Due to the fact, that behind these macros, global variables are defined, you can even use these names in the `variable definitions` of your objects (in fact, all the raptor UI controls do exactly that to align with the current theme).

These colors define your theme:

|Color name|Description|
|---|---|
|"Colors" of the theme||
|`APP_THEME_MAIN`  |The main color of your theme, the main CI (corporate identity) color|
|`APP_THEME_BRIGHT`|A brighter version of the `main` color|
|`APP_THEME_DARK`  |A darker version of the `main` color|
|`APP_THEME_ACCENT`|An accent color (mostly a bit brighter than `main` if you want to highlight something in your text)|
|"Grayscales" of the theme||
|`APP_THEME_WHITE` |The color to use for white|
|`APP_THEME_BLACK` |The color to use for black|
|`APP_THEME_SHADOW`|Shadow color|

## Predefined themes
If you do not set any theme, there's always the `default` theme (or _global_ theme, if you prefer) active in your game. In the [[Example Project]], theming is demonstrated. You can switch there between two themes in the demo.

The default theme has these values:

|Color name|RGB|Description|
|---|---|---|
|`APP_THEME_MAIN`  |#4080FF|A blue color tone|
|`APP_THEME_BRIGHT`|#60AAFF|A bright (light-blue) color|
|`APP_THEME_DARK`  |#3060DD|A dark (dark-blue) color|
|`APP_THEME_ACCENT`|#8080FF|An accent color with a light purple tone|
|||
|`APP_THEME_WHITE` |#FAFAFA|The color to use for white|
|`APP_THEME_BLACK` |#070707|The color to use for black|
|`APP_THEME_SHADOW`|#808080|Shadow color|

These colors are taken from design guidelines I have encountered in my professional developer life as a mobile developer, where you simply _shall not use_ pure black (#000000) or pure white (#FFFFFF) for text elements and background, as those hurt the eyes due to too high contrast. Same is true for _pure single channels_, so you shall not use pure red (#FF0000), green (#00FF00) or blue (#0000FF). For human eyes, they shall always be softened a bit.

# The UiThemeManager
One instance of this class is created at game startup for you. You can reach it through the global `UI_THEMES` macro.<br/>
It is used to manage all known themes and offers methods to switch, add, remove or get a theme.

### UiThemeManager functions
```js
/// @function add_theme(_theme, _activate_now = false)
/// @description Add a theme to the manager. If a theme with the same name already exists,
///              it is overwritten.
```
```js
/// @function activate_theme(_theme_name)
/// @description Activate a registered theme. Requires room_restart.
```
```js
/// @function remove_theme(_theme_name)
/// @description Delete a registered theme.
```
```js
/// @function get_theme(_theme_name)
/// @description Access a registered theme through its name.
```

### Access the currently active theme
You have seen the `APP_THEME_*` macros above, which let you access the predefined colors directly.<br/>
In addition to them, there is also an `APP_THEME` macro available, which points to the _instance_ of the active theme. So you can access any custom added colors of the active theme through `APP_THEME.your_color`. This also _works in variable definitions_ of your objects (see the last chapter at the bottom of this page).


## The UiTheme class
As you can see in the `UiDefaultTheme` you received with the project template in the `_gml_raptor_ui_/themes` folder, this is a simple, straightforward class, which just holds some color values:
```js
function UiDefaultTheme() : UiTheme("default") constructor {

	main	= CI_GLOBAL_MAIN;
	bright	= CI_GLOBAL_BRIGHT;
	dark	= CI_GLOBAL_DARK;
	accent	= CI_GLOBAL_ACCENT;

	white	= CI_GLOBAL_WHITE;
	black	= CI_GLOBAL_BLACK;
	shadow	= CI_GLOBAL_SHADOW;

}
```

However, if you prefer to set your colors through method calls instead of assigning variables, it also offers two methods:
```js
/// @function set_colors(_main, _bright, _dark, _accent)
/// @description Set the four "colorful" values of a theme in one go.
```
```js
/// @function set_grayscales(_white, _black, _shadow)
/// @description Set the three "grayscale" values of a theme in one go.
```

### The UiDefaultTheme
As mentioned above, one theme is delivered to you with the project template as the default theme of raptor.
> [!CAUTION]
> DO NOT DELETE THIS THEME.<br/>
> It used by raptor core on game start to initialize the first theme, as there must always be an active theme in the game!<br/>
> You may adapt all the values, or create your own theme, but do not delete the default theme!

# Extending themes with new colors
As the `UiTheme` class is a simple code class, you are free to create any additional color values in a theme.<br/>
However, keep in mind, that for each color, there's also a global variable defined (the `APP_THEME_*` colors mentioned at the top of this page), so to fully integrate additional colors, you should _also_ defined those variables for your new colors, to have them integrated seamlessly into your game's code.

## Using extended colors for object variable definitions
When you look at the default values of the variable definitions of a control, you can see, that the `APP_THEME_*` macros are used a lot here to settle default colors on controls.

Here is a small example:<br/>
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/24ced421-8649-46c1-b317-557aa8c55811)

This means, GameMaker is capable of interpreting at least macro definitions in variables of type "Colour". This means, we can use our extended colors in these variable definitions, too.

Even without defining a new global variable for it, because the `UiThemeManager` also offers this global macro for us: `APP_THEME`, which is a reference to the _theme instance_, that is currently active!<br/>
So, even if we don't want to create a global macro + variable for each extended color, it is still usable here!

This image is taken from a control I used in a training game for assessment centers, a logic game, where candidates need to solve some riddles:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/15c00c06-5ef6-400c-9a44-149498e7a2a0)

The theme (at least a part of it, to keep the text smaller here), looks like this:
```js
function DigiTheme() : UiDefaultTheme() constructor {

	btn_dark = #CCCCCC; // button, when no mouse is over (for color anim)
	
	accent = #FFD800;

}
```

I simply derived from the `UiDefaultTheme()` (which keeps the name "default" and overwrites the raptor-default, which is ok in this game, as it uses only one single UiTheme), and there I just add a new color, `btn_dark` and I also overwrite the `accent` color of the default theme with some yellow-ish value.

And this `btn_dark` can be used now to change variable definitions!

I hope, this little trick helped you even more to see, how powerful, but still on the _SPOT_, themes are!
