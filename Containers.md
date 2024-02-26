> [!NOTE]
> You are here: [[Base Controls]] - ✔`Containers` - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## Container Controls
This is a new control type since `version 3.0` and is the base control for `Window` and `Panel`, where each of them has additional children, like `MessageBoxWindow` and the `UiRootPanel`.

They only add one additional variable definition to the [[Base Controls]]:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/9a4d61aa-c83b-47d4-9f95-698bb8b7fe22)

This expression defines the [[ControlTree]] for the new [[UI Subsystem]] from `release 3.0`.

## The Panel Object
This is a lightweight invisible object, that acts "just as a container". It does nothing by itself, except that it provides its own [[ControlTree]], so you can add controls to it.

## The Window Object
This control allows you to create your game's UI windows, be it the _Settings_, _Statistics_ or any other kind of detail window in a strategy game, whatever you can imagine. Create your layout by adding controls to the [[ControlTree]] of the window.

To configure the look & feel of the window, it offers these variable definitions:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/5e8a5501-9592-4f5a-b4e4-a1b86808d020)

|||
|---|---|
|`center_on_open`||
|`title`||
|`title_color`||
|`title_color_mouse_over`||
|`title_xoffset`<br/>`title_yoffset`||
|`titlebar_height`||
|`scribble_title_align`||
|`focus_border_color`||
|`window_x_button_visible`||
|`window_x_button_object`||
|`on_opening`<br/>`on_closing`||
|`window_is_movable`<br/>`window_is_sizable`||
|`window_resize_border_width`||

---

> [!NOTE]
> You are here: [[Base Controls]] - ✔`Containers` - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
