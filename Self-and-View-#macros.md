There is big list of macros defined in `raptor` that shall help when it comes to positioning, especially with camera movements, active viewports and different sprite offsets, scales, etc.

They are grouped in three major sections: **VIEW** macros, **SELF** macros and **CAM** macros (for the camera).

Ok, lets go ahead and take a closer look at each of those groups.

### VIEW macros
Those look at the scene from the active `Viewport`'s point of view.

| Macro Name | Description | Code |
|------------|-------------|------|
|UI_VIEW_WIDTH|The width (in pixels) of the UI layer|`display_get_gui_width()`|
|UI_VIEW_HEIGHT|The height (in pixels) of the UI layer|`display_get_gui_height()`|
|UI_VIEW_CENTER_X|Horizontal center point of the UI|`(UI_VIEW_WIDTH / 2)`|
|UI_VIEW_CENTER_Y|Vertital center point of the UI|`(UI_VIEW_HEIGHT / 2)`|
|UI_VIEW_ASPECT_RATIO|The view dimension ratio|`(UI_VIEW_WIDTH  / UI_VIEW_HEIGHT)`|
|||
|VIEW_WIDTH	|The width of the active viewport|`view_wport[VIEWPORT_INDEX]`|
|VIEW_HEIGHT	|The height of the active viewport|`view_hport[VIEWPORT_INDEX]`|
|VIEW_TOP_EDGE	|The upper edge of the actove viewport (world coordinates)|`CAM_TOP_EDGE`|
|VIEW_LEFT_EDGE	|The left edge of the active viewport (world coordinates)|`CAM_LEFT_EDGE`|
|VIEW_RIGHT_EDGE|The right edge of the active viewport (world coordinates)|`(VIEW_LEFT_EDGE + UI_VIEW_WIDTH)`|
|VIEW_BOTTOM_EDGE|The bottom edge of the active viewport (world coordinates)|`(VIEW_TOP_EDGE  + UI_VIEW_HEIGHT)`|
|VIEW_CENTER_X	|The horizontal center of the active viewport (world coordinates)|`(VIEW_LEFT_EDGE + VIEW_WIDTH / 2)`|
|VIEW_CENTER_Y	|The vertical center of the active viewport (world coordinates)|`(VIEW_TOP_EDGE  + VIEW_HEIGHT / 2)`|
|VIEW_ASPECT_RATIO|The viewports' dimension ratio|`(VIEW_WIDTH / VIEW_HEIGHT)`|

