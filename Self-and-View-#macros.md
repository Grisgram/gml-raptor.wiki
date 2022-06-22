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

### SELF macros
These can be used inside objects (`self` must be an object instance)

| Macro Name | Description | Code |
|------------|-------------|------|
|SELF_WIDTH					||`sprite_width										 `|
|SELF_HEIGHT					||`sprite_height									 `|
|SELF_WIDTH_UNSCALED			||`sprite_get_width(sprite_index)					 `|
|SELF_HEIGHT_UNSCALED		||`	sprite_get_height(sprite_index)					 `|
|SELF_CENTER_X				||`(sprite_width / 2 - sprite_xoffset)				 `|
|SELF_CENTER_Y				||`(sprite_height / 2 - sprite_yoffset)				 `|
|SELF_CENTER					||`SELF_CENTER_X, SELF_CENTER_Y						 `|
|SELF_LEFT_EDGE				||`-sprite_xoffset									 `|
|SELF_TOP_EDGE				||`-sprite_yoffset									 `|
|SELF_RIGHT_EDGE				||`(sprite_width - 1 - sprite_xoffset)				 `|
|SELF_BOTTOM_EDGE			||`	(sprite_height - 1 - sprite_yoffset)			 `|
|SELF_ASPECT_RATIO			||`(SELF_WIDTH / SELF_HEIGHT)						 `|
|							||`													 `|
|SELF_MOVE_DELTA_X			||`(x - xprevious)									 `|
|SELF_MOVE_DELTA_Y			||`(y - yprevious)									 `|
|SELF_HAVE_MOVED				||`(SELF_MOVE_DELTA_X != 0 || SELF_MOVE_DELTA_Y != 0)`|
|							||`													 `|
|e include the absolute posit||`ion (x/y of the object)							 `|
|SELF_VIEW_CENTER_X			||`(x + SELF_CENTER_X)								 `|
|SELF_VIEW_CENTER_Y			||`(y + SELF_CENTER_Y)								 `|
|SELF_VIEW_CENTER			||`	SELF_VIEW_CENTER_X, SELF_VIEW_CENTER_Y			 `|
|SELF_VIEW_LEFT_EDGE			||`(x + SELF_LEFT_EDGE)								 `|
|SELF_VIEW_TOP_EDGE			||`(y + SELF_TOP_EDGE)								 `|
|SELF_VIEW_RIGHT_EDGE		||`	(x + SELF_RIGHT_EDGE)							 `|
|SELF_VIEW_BOTTOM_EDGE		||`(y + SELF_BOTTOM_EDGE)							 `|