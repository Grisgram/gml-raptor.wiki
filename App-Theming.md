## What is an App Theme?
A set of colors with standard names that you can use throughout your game to have a consistent look and feel.

If you set up a theme for your game, you have those colors available through predefined named `macros` _and_ as `scribble colors` with the same name.

### Why should I use it?
Because this is the most easy way to ensure a consistent set of colors through your entire game, for all dialogs.

Instead of using RGB (or BGR) values in your scribble texts, just use named colors, so you can change a color in the entire game by simply adapting _one single rgb value in the theme_. I have seen so many developers struggle with text colors, where they had epic "search & replace" sessions in .json files, the source code, even in the serverside database of their game, just to get one single color exchanged.

Use themes, create a [SPOT](https://en.wikipedia.org/wiki/Single_source_of_truth) (Single Point of Truth), also called `SSOT` (Single Source of Truth) for your coloring!

> [!TIP]
> At the bottom of this page you see an example of defining even additional colors for your theme.<br/>
> By creating such functions for your game, you can even **switch themes at runtime** without any extra effort!<br/>
> (Imagine a game, where you are in the underworld, or on the surface, or even in a heaven-like environment, your dialogs and coloring of the UI could easy adapt to the environment by simply activating different themes for each environment you are in!)

## Colors of a theme
These colors define your theme:

|Color name|Description|
|---|---|
|`APP_THEME_MAIN`  |The main color of your theme, the main CI (corporate identity) color|
|`APP_THEME_BRIGHT`|A brighter version of the `main` color|
|`APP_THEME_DARK`  |A darker version of the `main` color|
|`APP_THEME_SHADOW`|Shadow color|
|`APP_THEME_ACCENT`|An accent color (mostly a bit brighter than `main` if you want to highlight something in your text)|
|`APP_THEME_WHITE` |The color to use for white|
|`APP_THEME_BLACK` |The color to use for black|



## Predefined themes
If you do not set any theme, there's the `default` theme (or _global_ theme, if you prefer) always active in your game, but it doesn't do anything visible or interfere with your game, as long as you don't use these predefined colors.

The default theme has these values:

|Color name|RGB|Description|
|---|---|---|
|`APP_THEME_MAIN`  |#FAFAFA|An _almost-white_ bright color|
|`APP_THEME_BRIGHT`|#DEDEDE|A bright (light-gray) color|
|`APP_THEME_DARK`  |#303030|A dark (dark-gray) color|
|`APP_THEME_SHADOW`|#808080|Shadow color|
|`APP_THEME_ACCENT`|#FFD800|A yellow-ish accent color|
|`APP_THEME_WHITE` |#FAFAFA|The color to use for white|
|`APP_THEME_BLACK` |#070707|The color to use for black|

These colors are taken from design guidelines I have encountered in my professional developer life as a mobile developer, where you simply _shall not use_ pure black (#000000) or pure white (#FFFFFF) for text elements and background, as those hurt the eyes due to too high contrast. Same is true for _pure single channels_, so you shall not use pure red (#FF0000), green (#00FF00) or blue (#0000FF). For human eyes, they shall always be softened a bit.

## Define your own theme
This is as-easy-as-can-be, by invoking one single function, you define your color theme for all controls of the [[UI Subsystem]] and this also defines the colors with the same names for `scribble`.

```
set_app_theme_custom(_white, _black, _main, _bright, _dark, _shadow, _accent)
```

That's it. You can send any GameMaker color notation to this function, that you like, be it `make_color_rgb`, the RGB notation `#RRGGBB` or the BGR notation `$BBGGRR`.

## How do I use the theme colors?
There is a set of macros defined, which will resolve to the named color, you set in the theme.

|In Code|With Scribble|
|---|---|
|#macro `APP_THEME_MAIN`   |`[ci_main]`|
|#macro `APP_THEME_BRIGHT` |`[ci_bright]`|
|#macro `APP_THEME_DARK`   |`[ci_dark]`|
|#macro `APP_THEME_SHADOW` |`[ci_shadow]`|
|#macro `APP_THEME_ACCENT` |`[ci_accent]`|
|#macro `APP_THEME_WHITE`  |`[ci_white]`|
|#macro `APP_THEME_BLACK`  |`[ci_black]`|

The prefix `ci_` for scribble has been chosen for three reasons: #1, it does not conflict with the commonly used `c_` for custom colors, and it is very similar to `_c` (#2), _and_ `ci` is the common used term for _Corporate Identity_, the identity of your software label or company.


## How do controls use the theme?
Thanks to GameMaker being very flexible at some points, we are allowed to use macro names in the _variable definitions_ of objects.<br/>
The controls make use of this feature, by simply setting their default color values to the macros shown above. Here's a screenshot demonstrating this:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/c91b4c10-4ed2-4e20-8c42-7847932616a0)

Yes, this works fine! So, even in your derived controls, you can _name your colors_ in variable definitions!

## Your theme does not offer enough colors, how can I extend it?
You need more colors, more names?

No problem!<br/>
Well, kind of. Of course, `raptor` can not create _design time macros_ for you, you will have to declare new macros by yourself, but I will show you, how the naming scheme of raptor works and how you can create new scribble colors so your additional colors can be used seamlessly in the game.

### 1. Define a macro for a global variable
You should, but of course don't _have to_ follow the naming scheme, to minimize the risk of a naming collision.
```
// Raptor color
#macro APP_THEME_MAIN		global.__ci_theme_main
// Your color
#macro APP_THEME_BLOOD		global.__ci_theme_blood
```

### 2. Set your color
```
APP_THEME_BLOOD = #EE1111;
```

### 3. Define the scribble color
```
SCRIBBLE_COLORS.ci_blood = APP_THEME_BLOOD;
```

This is, how raptor does it. 

### SCRIBBLE_COLORS and SCRIBBLE_REFRESH
`SCRIBBLE_COLORS` is a macro defined by `raptor`, that points to scribble's color table, so you can add any named color through it, any time.
> [!NOTE]
> In Juju's documentation you will find, that `scribble_set_color(name, color)` is the recommended way to add a color to scribble.
> Looking into that function, you can see that it does the same as the macro, _but it also calls_ `scribble_refresh_everything()` to update all stored text elements with the new color values.<br/>
> When you add like 20 or more colors, this would mean, `scribble_refresh_everything()` runs 20 or more times.<br/>
> That's why I set my colors directly in the table, and at the end, I invoke `SCRIBBLE_REFRESH` (which is an alias for `scribble_refresh_everything()`) only once.

### Putting it all together
As an example, instead of doing all colors manually in your `onGameStart` callback, I recommend, that you cover your custom theming in a single method, best in its own small script file, so you have your coloring at one single point (`SPOT`, remember?).

```js
#macro APP_THEME_BLOOD    global.__ci_theme_blood
#macro APP_THEME_DAMAGE   global.__ci_theme_damage
#macro APP_THEME_HEALING  global.__ci_theme_healing

function setup_game_colors() {
    set_app_theme_custom( ... your theme colors here ...);

    APP_THEME_BLOOD    = #EE1111;
    APP_THEME_DAMAGE   = #123456;
    APP_THEME_HEALING  = #654321;

    SCRIBBLE_COLORS.ci_blood   = APP_THEME_BLOOD;
    SCRIBBLE_COLORS.ci_damage  = APP_THEME_DAMAGE;
    SCRIBBLE_COLORS.ci_healing = APP_THEME_HEALING;

    SCRIBBLE_REFRESH;
}
```