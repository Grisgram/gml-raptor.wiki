### You are here:
[[Base Controls]] - ✔`Containers` - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[ListBox]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## Container Controls
This is a new control type since `version 3.0` and is the base control for `Window` and `Panel`, where each of them has additional children, like `MessageBoxWindow` and the `UiRootPanel`.

They only add two additional variable definitions to the [[Base Controls]]:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/6a3c49e9-f783-4aa1-9a3e-3cd7fc3e0cc0)

|Variable|Description|
|---|---|
|`control_tree`|This expression defines the [[ControlTree]] for the new [[UI Subsystem]] from `release 3.0`.|
|`maximize_on_create`|Set this to true to have the control align itself to the maximum size,<br/>either of the gui size (if `draw_on_gui` is true), or the view size|

## The Panel Object
This is a lightweight invisible object, that acts "just as a container". It does nothing by itself, except that it provides its own [[ControlTree]], so you can add controls to it.

## The Window Object
This control allows you to create your game's UI windows, be it the _Settings_, _Statistics_ or any other kind of detail window in a strategy game, whatever you can imagine. Create your layout by adding controls to the [[ControlTree]] of the window.

To configure the look & feel of the window, it offers these variable definitions:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/5e8a5501-9592-4f5a-b4e4-a1b86808d020)

|||
|---|---|
|`center_on_open`|If `true`, the window will center itself, depending on the value of `draw_on_gui`,<br/>either in the center of the UI layer (draw_on_gui = true),<br/>or in the center of the room (draw_on_gui = false)|
|`title`|The title text. Supports [[LG Localization]] like all other caption properties|
|`title_color`|Render color of the title text|
|`title_color_mouse_over`|Render color of the title text when the mouse hovers over the title bar of the window|
|`title_xoffset`<br/>`title_yoffset`|Depending on your window sprite, it may be necessary to offset the text a bit, because the nine-slice will most likely affect only the client area of the window, but not the title bar|
|`titlebar_height`|The height of the titlebar-part of your window-sprite|
|`scribble_title_align`|The same alignment settings like in a `text` align property|
|`focus_border_color`|You may specify a different blend color for the window frame when it has focus|
|`window_x_button_visible`|If `true`, a button of type `window_x_button_object` will be shown in the top right corner of the window|
|`window_x_button_object`|The object type to use as x-button|
|`on_opening`<br/>`on_closing`|callbacks to be invoked when the window opens/closes|
|`window_is_movable`<br/>`window_is_sizable`|Allow the window to be moved and/or resized|
|`window_resize_border_width`|The width of the border (from the sprite's edges) on all four sides that shall be interpreted as the "sizing border". When the mouse is in the sizing area, the [[Mouse Cursor]] will change to a sizing symbol based on the corner or side that is touched by the mouse|

---

### You are here:
[[Base Controls]] - ✔`Containers` - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[ListBox]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
