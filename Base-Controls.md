> [!NOTE]
> You are here: ✔`Base Controls` - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

All controls share the same base set of `Variable Definitions`.<br/>
As you have seen in the image of the object hierarchy in [[UI Subsystem]], the control objects share many of their variable definitions, and each child is adding some variables to the common variables defined in the `_baseControl`.

## Variable definitions: _baseControl
This object is the _base of all controls_. All the variable definitions you see here, are available in _every raptor control_.

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/ddf06607-9404-41ea-90a3-8495bfc07f1f)

| | |
|---|---|
|`text`|The most important variable. It contains the text to be displayed on the control.<br/>You see the value `=text/not/set` as default entered here. This shall show you, how to enter text values.<br/><br/>You can enter any string directly like "Start Game" or "Exit Game", but if the value starts with an equals sign (`=`), it will be resolved through [[LG Localization]]. The path-string is the path in the LG file.<br/>Look at the [[Example Project]] to see how this works|
|`text_color`<br/>`text_color_mouse_over`<br/>`draw_color`<br/>`draw_color_mouse_over`|These are the color properties for how the control will draw itself.<br/>I consider them to be self-explanatory|
|`text_color_anim_frames`<br/>`draw_color_anim_frames`|Set this to any frame count to activate a smooth color transition/animation over a specified time, instead of simply switching between colors|
|`is_enabled`|A bool value which lets you disable a control, so it will not react on any event and in addition gets rendered through the [[GrayscaleShader]], so it looks like any disabled control you know from classic desktop development|
|`on_enabled_changed`|A callback that gets invoked, when the enabled state of the control changes through the `set_enabled` function.|
|`font_to_use`|You can use any font and also any _dynamically baked scribble font_ in this property. It is a `"string"`, not an asset or expression|
|`startup_width`<br/>`startup_height`|If you set those to something different, than `-1`, the control will be rendered with these dimensions, when created. Leave it at `-1`, to make use of `autosize` and/or the drawn dimensions in the _Room Editor_|
|`min_width`<br/>`min_height`|Minimum render dimensions|
|`scribble_text_align`|What you enter here will be prefixed to the `text` before it gets rendered. This can reduce the amount of formatting commands in your LG files greatly and makes it easier for translators to convert to other languages|
|`text_xoffset`<br/>`text_yoffset`|You can offset the text in addition to the nine-slicing of the underlying sprite|
|`text_angle`|Independent from the `image_angle` of the underlying sprite, you can set any angle for the text|
|`draw_on_gui`|This flag is very important if you use `Effect Layers` in your game. Eveything drawn in the `draw_gui` event is _not_ affected by these layers. However, if you want your controls being affected by these effects (like pixelated text), set this to `false`.|
|`autosize`|By default, every control will resize itself based on the (formatted) text dimensions of the underlying scribble text object, except it is part of a [[ControlTree]], then the layouting of the tree will take over to calculate correct render size|
|`adopt_object_properties`|This enum allows you _apply properties to the scribble text object_.<br/>Options available are:<br/>`none` - Nothing is applied (the default)<br/>`alpha` - The `image_alpha` and `image_blend` of the sprite will be applied to the scribble text<br/>`full` - In addition to alpha and blend, scribble receives _also_ `image_xscale/yscale` and the `image_angle` values|

## Container Controls
This is a new control type since `version 3.0` and is the base control for `Window` and `Panel`, where each of them has additional children, like `MessageBoxWindow` and the `UiRootPanel`.

They only add one additional variable definition to the _baseControl from above:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/9a4d61aa-c83b-47d4-9f95-698bb8b7fe22)

This expression defines the [[ControlTree]] for the new [[UI Subsystem]] from `release 3.0`.

## Controls With Tooltip
This is another major child object, directly derived from _baseControl, and all controls are also a child of this.
The `Label`, `TextButton`, `ImageButton` and the `InputBox` can show a tooltip when the mouse hovers over them.<br/>
They extend the variables by these entries:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/d178829f-09d2-4f91-bfa2-2bce969b10b1)

| | |
|---|---|
|`tooltip_text`|The text to display as tooltip.<br/>This value follows the same rules as the `text` property!<br/>If it starts with `=`, it will be resolved through [[LG Localization]]|
|`tooltip_object`|The object to use to display the tooltip. `Tooltip` is the default Tooltip object of `raptor` but you can derive your own tooltip (it _must_ be a child of `Tooltip`) to have more feature-rich tooltips displayed|

Here are some examples, what you can achieve with this:

| | |
|---|---|
|Default Tooltip|Taken from the [[Example Project]]<br/>![image](https://user-images.githubusercontent.com/19487451/175800720-1f0fd61c-2c0d-454a-9158-334fce85d02f.png)|
|Simple Icon Tooltip|Taken from a website I made<br/>![image](https://user-images.githubusercontent.com/19487451/175800760-b0aba833-5b8e-483c-abea-8484a417c8f5.png)|
|Multi-Color Stats Tooltip|Taken from one of my games currently in development<br/>![image](https://github.com/Grisgram/gml-raptor/assets/19487451/af658089-7a69-47d3-abd9-7da9125dc52e)|



## Clickable Controls
All controls that can be clicked (the `TextButton`, `ImageButton` and the `InputBox`) add three more variables to the pool:
![image](https://user-images.githubusercontent.com/19487451/175800442-85425ec0-d96c-41ab-9968-e43ec554ece7.png)

Enter the name of a function _without braces_ here (it's an expression!) to have the callback invoked in the respective click event.

|Right|Wrong|
|---|---|
|![image](https://user-images.githubusercontent.com/19487451/175800497-2582cf38-bfa7-4f45-a297-c42e19ff884b.png)|![image](https://user-images.githubusercontent.com/19487451/175800489-f5d95130-26bc-4b2b-bccf-0aeabf2252dc.png)|

---

Now take a look at how you can receive text input from your user and continue reading in [[InputBox]].
