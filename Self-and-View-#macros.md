There is big list of macros defined in `raptor` that shall help when it comes to positioning, especially with camera movements, active viewports and different sprite offsets, scales, etc.

They are grouped in three major sections: **VIEW** macros, **SELF** macros and **CAM** macros (for the camera).

Ok, lets go ahead and take a closer look at each of those groups.

### CAMERA macros
| Macro Name | Description | Code |
|------------|-------------|------|
|CAM|The active camera|`view_camera[CAM_INDEX]`|
|CAM_WIDTH|The active camera's view width|`camera_get_view_width(CAM)`|
|CAM_HEIGHT|The active camera's view height|`camera_get_view_height(CAM)`|
|CAM_CENTER_X|Horizontal Camera center|`(CAM_LEFT_EDGE + CAM_WIDTH  / 2)`|
|CAM_CENTER_Y|Vertical Camera center|`(CAM_TOP_EDGE  + CAM_HEIGHT / 2)`|
|CAM_LEFT_EDGE|Left edge of camera's view|`camera_get_view_x(CAM)`|
|CAM_TOP_EDGE|Top edge of camera's view|`camera_get_view_y(CAM)`|
|CAM_RIGHT_EDGE|Right edge of camera's view|`(CAM_LEFT_EDGE + CAM_WIDTH - 1)`|
|CAM_BOTTOM_EDGE|Bottom edge of camera's view|`(CAM_TOP_EDGE  + CAM_HEIGHT - 1)`|
|CAM_ASPECT_RATIO|Camera view dimension ratio|`(CAM_WIDTH / CAM_HEIGHT)`|

### VIEW macros
Those look at the scene from the active `Viewport`'s point of view.

| Macro Name | Description | Code |
|------------|-------------|------|
|UI_VIEW_WIDTH|The width (in pixels) of the UI layer|`display_get_gui_width()`|
|UI_VIEW_HEIGHT|The height (in pixels) of the UI layer|`display_get_gui_height()`|
|UI_VIEW_CENTER_X|Horizontal center point of the UI|`(UI_VIEW_WIDTH / 2)`|
|UI_VIEW_CENTER_Y|Vertital center point of the UI|`(UI_VIEW_HEIGHT / 2)`|
|UI_VIEW_ASPECT_RATIO|The view dimension ratio|`(UI_VIEW_WIDTH  / UI_VIEW_HEIGHT)`|
||||
||The macros here deliver world coordinates||
|VIEW_WIDTH	|The width of the active viewport|`view_wport[VIEWPORT_INDEX]`|
|VIEW_HEIGHT	|The height of the active viewport|`view_hport[VIEWPORT_INDEX]`|
|VIEW_TOP_EDGE	|The upper edge of the actove viewport|`CAM_TOP_EDGE`|
|VIEW_LEFT_EDGE	|The left edge of the active viewport|`CAM_LEFT_EDGE`|
|VIEW_RIGHT_EDGE|The right edge of the active viewport|`(VIEW_LEFT_EDGE + UI_VIEW_WIDTH)`|
|VIEW_BOTTOM_EDGE|The bottom edge of the active viewport|`(VIEW_TOP_EDGE  + UI_VIEW_HEIGHT)`|
|VIEW_CENTER_X	|The horizontal center of the active viewport|`(VIEW_LEFT_EDGE + VIEW_WIDTH / 2)`|
|VIEW_CENTER_Y	|The vertical center of the active viewport|`(VIEW_TOP_EDGE  + VIEW_HEIGHT / 2)`|
|VIEW_ASPECT_RATIO|The viewports' dimension ratio|`(VIEW_WIDTH / VIEW_HEIGHT)`|

