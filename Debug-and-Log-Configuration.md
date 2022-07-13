The `Game_Configuration` script contains the debug and log configuration macros with default values for a new project.

You may of course, modify these values depending on your needs and the current debug state of the project. When your `StateMachines` are set up and there are no open bugs targeting the states, it will help, to turn the logging of the `StateMachine` off to generate less output in the console, so you can find your currently most important values more easily.

These are the flags initialized by `Game_Configuration` and their meanings:

|Macro|Default|Description|
|---|---|---|
|`DEBUG_SHOW_OBJECT_FRAMES`|`false`|If `true`, a green border will be drawn around every object instance when you press the `F12` key (see next macro).|
|`DEBUG_MODE_ACTIVE`|`true`|If `true`, pressing the `F12` key will show the `debug_overlay` of `GMS` and will invoke `draw_debug_info` every frame. It also enabled the drawing of the object frames, if `DEBUG_SHOW_OBJECT_FRAMES` is `true`.|
|`DEBUG_MODE_WINDOW_WIDTH`|`1280`|Overrule the window size of the game settings in debug mode with this flag.|
|`DEBUG_MODE_WINDOW_HEIGHT`|`720`|Overrule the window size of the game settings in debug mode with this flag.|
||||
|`DEBUG_LOG_LIST_POOLS`|`true`|All `ListPools` (`ANIMATIONS`, `STATEMACHINES`) will log every _add_ and _remove_ operation, so you can keep track of the timing, when elements are added or removed.|
|`DEBUG_LOG_STATEMACHINE`|`true`|The `StateMachine` logs every added and removed state, as well as all changes and transitions for each object.|
|`DEBUG_LOG_RACE`|`true`|`RACE` logs every query (start and result) and every dropped item.|

