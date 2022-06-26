All controls share the same base set of `Variable Definitions` and extend is to their needs.

## Common Variable definitions
![image](https://user-images.githubusercontent.com/19487451/175800009-b0922945-92be-4e50-9d54-5b8ad70ca990.png)

| | |
|---|---|
|`text`|The most important variable. It contains the text to be displayed on the control.<br/>You see the value `=text/not/set` as default entered here. This shall show you, how to enter text values.<br/><br/>You can enter any string directly like `Start Game` or `Exit Game`, but if the value start with an equals sign (`=`), it will be resolved through [[LG Localization]]. The path-string is the path in the LG file, which string to resolve.<br/>Look at the [[Example Project]] to see how this works|
|`text_color`<br/>`text_color_mouse_over`<br/>`draw_color`<br/>draw_color_mouse_over`|These are the color properties how the control shall draw itself.<br/>I consider them to be self-explanatory|
|`font_to_use`|You can use any font and also any _dynamically baked scribble font_ in this property. It is a string, not an asset or expression|
|`min_widht`<br/>`min_height`|Minimum render dimensions|
|`scribble_text_align`|What you enter here will be prefixed to the `text` before it gets rendered. This can reduce the amount of formatting commands in your LG files greatly and makes it easier for translators to convert to other languages|
|`text_xoffset`<br/>`text_yoffset`|You can offset the text in addition to the nine-slicing of the underlying sprite|
|`draw_on_gui`|The HTML5 runtime of GameMaker has many bugs, one of them is in the DrawGUI coordinate calculation. If you find your game is a victim of that bug, you can still consider drawing your controls outside of the UI layer by turning this off|
|`autosize`|By default, every control will resize itself based on the (formatted) text dimensions of the underlying scribble text object|
|`adopt_object_properties`|This enum allows you _apply properties to the scribble text object_.<br/>Options available are:<br/>`none` - Nothing is applied (the default)<br/>`alpha` - The `image_alpha` of the sprite will be applied to the scribble text<br/>`full` - In addition to `image_alpha`, scribble receives _also_ `image_xscale/yscale` and the `image_angle` values|

