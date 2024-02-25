## What is an App Theme?
A set of colors with standard names that you can use throughout your game to have a consistent look and feel.

If you set up a theme for your game, you have those colors available through predefined named `macros` _and_ as `scribble colors` with the same name.

### Why should I use it?
Because this is the most easy way to ensure a consistent set of colors through your entire game, for all dialogs.

Instead of using RGB (or BGR) values in your scribble texts, just use named colors, so you can change a color in the entire game by simply adapting _one single rgb value in the theme_. I have seen so many developers struggle with text colors, where they had epic "search & replace" sessions in .json files, the source code, even in the serverside database of their game, just to get one single color exchanged.

Use themes, create a [SPOT](https://en.wikipedia.org/wiki/Single_source_of_truth) (Single Point of Truth), also called `SSOT` (Single Source of Truth) for your coloring!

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

### In Code
```
#macro APP_THEME_MAIN	
#macro APP_THEME_BRIGHT	
#macro APP_THEME_DARK	
#macro APP_THEME_SHADOW	
#macro APP_THEME_ACCENT	
#macro APP_THEME_WHITE	
#macro APP_THEME_BLACK	
```

### With Scribble
```
[ci_white]
[ci_black]
[ci_main]	
[ci_bright]
[ci_dark]	
[ci_shadow]
[ci_accent]
```

The prefix `ci_` has been chosen for three reasons: #1, it does not conflict with the commonly used `c_` for custom colors, and it is very similar to `_c` (#2), _and_ `ci` is the common used term for _Corporate Identity_, the identity of your software label or company.


## How do controls use the theme?
Thanks to GameMaker being very flexible at some points, we are allowed to use macro names in the _variable definitions_ of objects.<br/>
The controls make use of this feature, by simply setting their default color values to the macros shown above. Here's a screenshot demonstrating this:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/3be610c1-d519-4ff8-81f4-34d06287dce4)

Yes, this works fine! So, even in your derived controls, you can _name your colors_ in variable definitions!