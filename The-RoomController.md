In the project template, you can see, that there is one specific `RoomController` prepared for each room of the game. I _strongly recommend_, to keep that strategy through your game!

The reason is, that the `RoomController` has a lot of features and methods that work on the _current room's settings_, like _Camera_, _Viewport(s)_ and the room size. It's not a good idea to create one persistent `RoomController` object for your entire game.

It defines lots of macros and offers some very helpful methods to control the camera, like _zooming_ and _shaking_ and _moving_.

# Tracking of Window Size Changes
The `RoomController` detects, if the size of the game window has changed. _This includes the HTML5 target, where changes of the browser window are also detected_.

|Macro|Description|
|---|---|
|`WINDOW_SIZE_X`|Current size of the GameWindow|
|`WINDOW_SIZE_Y`|Current size of the GameWindow|
|`WINDOW_SIZE_X_PREVIOUS`|Size of the GameWindow in the last frame|
|`WINDOW_SIZE_Y_PREVIOUS`|Size of the GameWindow in the last frame|
|`WINDOW_SIZE_DELTA_X`|Difference between the above values|
|`WINDOW_SIZE_DELTA_Y`|Difference between the above values|
|`WINDOW_SIZE_HAS_CHANGED`|`true`, if anything has changed, otherwise `false`|

# Mouse Coordinate translation to GUI Layer
These macros hold translated values from the world coordinates to the UI coordinates. The top left edge is always `0,0`, no matter where your `Camera` is currently looking at.

|Macro|Description|
|---|---|
|`GUI_MOUSE_X`|Current size of the GameWindow|
|`GUI_MOUSE_Y`|Current size of the GameWindow|
|`GUI_MOUSE_X_PREVIOUS`|Size of the GameWindow in the last frame|
|`GUI_MOUSE_Y_PREVIOUS`|Size of the GameWindow in the last frame|
|`GUI_MOUSE_DELTA_X`|Difference between the above values|
|`GUI_MOUSE_DELTA_Y`|Difference between the above values|
|`GUI_MOUSE_HAS_MOVED`<br/>`MOUSE_HAS_MOVED`|`true`, if anything has changed, otherwise `false`.<br/>Both macros hold the same value, they point to the same variable, there's nothing calculated twice.<br/>The second macro only exists for better readable code (it may look strange if you query a `GUI` mouse movement in a code part that has nothing to do with the `GUI`)
|

