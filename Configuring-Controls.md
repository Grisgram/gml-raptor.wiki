All controls share the same base set of `Variable Definitions`.

## Common Variable definitions
![image](https://user-images.githubusercontent.com/19487451/175800009-b0922945-92be-4e50-9d54-5b8ad70ca990.png)

| | |
|---|---|
|`text`|The most important variable. It contains the text to be displayed on the control.<br/>You see the value `=text/not/set` as default entered here. This shall show you, how to enter text values.<br/><br/>You can enter any string directly like "Start Game" or "Exit Game", but if the value start with an equals sign (`=`), it will be resolved through [[LG Localization]]. The path-string is the path in the LG file, which string to resolve.<br/>Look at the [[Example Project]] to see how this works|
|`text_color`<br/>`text_color_mouse_over`<br/>`draw_color`<br/>`draw_color_mouse_over`|These are the color properties how the control shall draw itself.<br/>I consider them to be self-explanatory|
|`font_to_use`|You can use any font and also any _dynamically baked scribble font_ in this property. It is a string, not an asset or expression|
|`min_widht`<br/>`min_height`|Minimum render dimensions|
|`scribble_text_align`|What you enter here will be prefixed to the `text` before it gets rendered. This can reduce the amount of formatting commands in your LG files greatly and makes it easier for translators to convert to other languages|
|`text_xoffset`<br/>`text_yoffset`|You can offset the text in addition to the nine-slicing of the underlying sprite|
|`draw_on_gui`|The HTML5 runtime of GameMaker has many bugs, one of them is in the DrawGUI coordinate calculation. If you find your game is a victim of that bug, you can still consider drawing your controls outside of the UI layer by turning this off|
|`autosize`|By default, every control will resize itself based on the (formatted) text dimensions of the underlying scribble text object|
|`adopt_object_properties`|This enum allows you _apply properties to the scribble text object_.<br/>Options available are:<br/>`none` - Nothing is applied (the default)<br/>`alpha` - The `image_alpha` of the sprite will be applied to the scribble text<br/>`full` - In addition to `image_alpha`, scribble receives _also_ `image_xscale/yscale` and the `image_angle` values|

**All controls** share this basic set of variables. `Tooltip`, `Window` and `MessageBox` use exactly this set without any further additions.

## Controls With Tooltip
The `Label`, `TextButton`, `ImageButton` and the `InputBox` can show a tooltip when the mouse hovers over them.<br/>
They extend the variables by these entries:

![image](https://user-images.githubusercontent.com/19487451/175800566-dce35fdf-5b64-480b-a649-2f7e2b3b4bd1.png)

| | |
|---|---|
|`tooltip_text`|The text to display as tooltip.<br/>This value follows the same rules as the `text` property!<br/>If it starts with `=`, it will be resolved through [[LG Localization]]|
|`tooltip_object`|The object to use to display the tooltip. `Tooltip` is the default Tooltip object of `raptor` but you can derive your own tooltip (it _must_ be a child of `Tooltip`) to have more feature-rich tooltips displayed|

Here are some examples, what you can achieve with this:

| | |
|---|---|
|Default Tooltip|Taken from the [[Example Project]]<br/>![image](https://user-images.githubusercontent.com/19487451/175800720-1f0fd61c-2c0d-454a-9158-334fce85d02f.png)|
|Simple Icon Tooltip|Taken from my [Website](https://www.risingdemons.com)<br/>![image](https://user-images.githubusercontent.com/19487451/175800760-b0aba833-5b8e-483c-abea-8484a417c8f5.png)|
|Multi-Color Stats Tooltip|Taken from one of my games currently in development<br/>![image](https://user-images.githubusercontent.com/19487451/175800805-4f7d3365-c9be-4ec4-9f3c-5377ff1d47c4.png)|

## Clickable Controls
All controls that can be clicked (the `TextButton`, `ImageButton` and the `InputBox`) add three more variables to the pool:
![image](https://user-images.githubusercontent.com/19487451/175800442-85425ec0-d96c-41ab-9968-e43ec554ece7.png)

Enter the name of a function _without braces_ here (it's an expression!) to have the callback invoked in the respective click event.

|Right|Wrong|
|---|---|
|![image](https://user-images.githubusercontent.com/19487451/175800497-2582cf38-bfa7-4f45-a297-c42e19ff884b.png)|![image](https://user-images.githubusercontent.com/19487451/175800489-f5d95130-26bc-4b2b-bccf-0aeabf2252dc.png)|

## The InputBox
This is a text box allowing the user to input data. It extends the `Clickable Controls` by these additional `Variable Definitions`:<br/>
![image](https://user-images.githubusercontent.com/19487451/176224843-d4cc24fe-d9b4-4bff-a2e9-863adebe11d2.png)

| | |
|---|---|
|`max_string_length_characters`|Maximum number characters that can be entered|
|`text_color_focus`|Text color to use while this `InputBox` has the focus|
|`tab_index`|The `InputBox` react on the `Tab` key to jump forward to the _next_ control and also on `Shift-Tab` to jump backwards to the _previous_ control. The `tab_index` defines the order for these jumps.|

The UX of the `InputBox` is quite comfortable and comes with these features:

| Action | Description |
|---|---|
|`Home`, `End`|Jump to the start / end of the string |
|`Cursor keys`|Move the cursor.<br/>`Ctrl+Cursor Keys` jumps word-wise<br/>`Shift+Cursor Keys` Selects Text<br/>`Ctrl+Shift+Cursor Keys` Selects Text word-wise|
|`Mouse Click`|Position the Cursor|
|`Click & Drag`|Select text with mouse|
|`Ctrl-A`|Select all|
|`Ctrl-X`<br/>`Ctrl-C`<br/>`Ctrl-V`|Standard cut/copy/paste functionality|

If text is pasted to the `InputBox`, it takes care about the length and cuts the text, if it contains more character as allowed according to `max_string_length_characters`.

## Windows & Messageboxes
The `Window` object (and its child, the `MessageBoxWindow`) add a group of variables to the mix that allow definition of the windows' behavior:

![image](https://user-images.githubusercontent.com/19487451/175802939-cb8c1750-d839-43a2-a2ae-c7df7bfa86cf.png)

| | |
|---|---|
|`title`|The text in the title bar of the window. The same [[LG Localization]] options apply as for `text` and `tooltip_text`|
|`title_color`|Text color of the title|
|`scribble_title_align`|Same as `scribble_text_align`, but for the title text|
|`window_is_movable`|Allow window dragging yes/no|
|`title_xoffset`<br/>`title_yoffset`|Same as the `text_offsets`, but for the title text|

You should see the `Window` object as a generic Object that will draw a window frame and react on mouse events for dragging, but if you use a `Window` just with the `text` and `title` properties set, it's more or less just a MessageBox. Instead you should create a child of the `Window` object and draw the UI of your window in the `Draw` or `DrawGUI` events. At least, that's the thought behind the `Window` object.

For MessageBoxes, there is a helper class available that allows quick creation of messages to the user.

---

See the [[Example Project]]'s source code to see how this is done and read the documentation at [[The MsgBox Functions]].
