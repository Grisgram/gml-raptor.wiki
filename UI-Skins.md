## What is a UI-Skin?
A set of sprites that define the look of all UI Elements throughout your game. You define the buttons, checkboxes, radiobuttons, window frames, etc...


### Why should I use it?
Because this is the most easy way to create a flavored look for the elements of your game.

If you set up multiple skins for your game, you may switch between them at will. As an example, imagine your game plays partially in the "underworld" and on the "surface" of the world. While in the underworld, the UI could look darker, demonic, with fire elements and on the surface it could have a friendly, clean look. Just switch the skin when you switch between surface and underworld, and an effect like this is only an effort of a single line of code!

Use skins, create a [SPOT](https://en.wikipedia.org/wiki/Single_source_of_truth) (Single Point of Truth), also called `SSOT` (Single Source of Truth) for your UI appearance!

# The UiSkinManager
One instance of this class is created at game startup for you. You can reach it through the global `UI_SKINS` macro.<br/>
It is used to manage all known skins and offers methods to switch, add, remove or get a skin reference.

### UiSkinManager functions
```js
/// @function add_skin(_skin, _activate_now = false)
/// @description Add a skin to the manager. If a skin with the same name already exists,
///              it is overwritten.
```
```js
/// @function activate_skin(_skin_name)
/// @description Activate a registered skin. Does NOT requires room_restart, works instant!
```
```js
/// @function remove_skin(_skin_name)
/// @description Delete a registered skin from the manager.
```
```js
/// @function get_skin(_skin_name)
/// @description Access a registered skin through its name.
```

### Access the currently active skin
Similar to the `APP_THEME` macro, there is an `APP_SKIN` macro available, which points to the _instance_ of the active skin. 

## The UiSkin class
As you can see in the `DefaultTheme` you received with the project template in the `_gml_raptor_ui_/themes` folder, this is a simple, straightforward class, which just holds a ds_map, that assigns a sprite to each control type:
```js
function DefaultSkin() : UiSkin("default") constructor {

	control_skins[$ "CheckBox"]		= sprDefaultCheckbox;
	control_skins[$ "ImageButton"]		= sprDefaultButton;
	control_skins[$ "InputBox"]		= sprDefaultInputBox;
	control_skins[$ "Label"]		= sprDefaultLabel;
	control_skins[$ "MouseCursor"]		= sprDefaultMouseCursor;
	control_skins[$ "MouseCursor_Sizing"]	= sprDefaultMouseCursorSizing;
	control_skins[$ "MouseCursorCompanion"]	= spr1pxTrans;
	control_skins[$ "Panel"]		= spr1pxTrans;
	control_skins[$ "RadioButton"]		= sprDefaultRadioButton;
	control_skins[$ "Slider_Rail"]		= sprDefaultSliderRail;
	control_skins[$ "Slider_Knob"]		= sprDefaultSliderKnob;
	control_skins[$ "TextButton"]		= sprDefaultButton;
	control_skins[$ "Tooltip"]		= sprDefaultTooltip;
	control_skins[$ "Window"]		= sprDefaultWindow;
	control_skins[$ "WindowXButton"]	= sprDefaultXButton;
	control_skins[$ "MessageBoxWindow"]	= sprDefaultWindow;
	control_skins[$ "MessageBoxXButton"]	= sprDefaultXButton;
}
```


## The DefaultSkin
As mentioned above, one theme is delivered to you with the project template as the default skin of raptor.
> [!CAUTION]
> DO NOT DELETE THIS SKIN.<br/>
> It is set/added to the UiSkinManager in the raptor core when the game starts.
> You may adapt the sprite values in here at will, or simply derive your own skin and just use
> this file as a template. Whatever you do, just do not delete this one!

## Default Sprites
To make designing your own theme easier, you can either look up the predefined default sprites in raptor, or in the repository in the `_assets_/controls/flat_ui` folder.

They are there in `.png` and `.pdn` formats.
In case, you don't know, what `.pdn` files are, these are done with [paint.net](https://www.getpaint.net/), a great free graphics program.

As an overview, here are the sprites contained in the default skin:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/41dc81f4-c778-413e-b64e-5e9926b9d92c)


## Extending skins with new objects
It's as easy as adding the object's name as key and the sprite to use to the ds_map of the skin.<br/>
Just add it.<br/>
When you activate a skin, raptor loops through the keys and uses `object_set_sprite(...)` on each of them!

