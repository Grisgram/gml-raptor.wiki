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

