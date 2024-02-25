The `Game_Configuration` script contains the debug and log configuration macros with default values for a new project.

You may of course, modify these values depending on your needs and the current debug state of the project. When your `StateMachines` are set up and there are no open bugs targeting the states, it will help, to turn the logging of the `StateMachine` off to generate less output in the console, so you can find your currently most important values more easily.

## Project Configurations "Default" and "release"
`raptor` comes with an additional configuration set on project level: `release`.
This is a child of the `Default` configuration and in an empty `raptor` project, it holds only one single (but important) difference:

```JS
#macro DEBUG_MODE_ACTIVE		true
#macro release:DEBUG_MODE_ACTIVE	false
```

So, in the default configuration, raptor runs in debug-mode (more logging, the F12 key works for the debug overlay). 

⚠️ **Switch to the `release` configuration before you publish your game to itch.io or any AppStore!**

### Default settings
These are the flags initialized by `Game_Configuration` and their meanings:

|Macro|Default|Description|
|---|---|---|
|`DEBUG_SHOW_OBJECT_FRAMES`|`false`|If `true`, a green border will be drawn around every object instance when you press the `F12` key (see next macro).|
|`DEBUG_MODE_ACTIVE`|`true`|If `true`, pressing the `F12` key will show the `debug_overlay` of `GMS` and will invoke `draw_debug_info` every frame. It also enables the drawing of the object frames, if `DEBUG_SHOW_OBJECT_FRAMES` is `true`.|
|`DEBUG_MODE_WINDOW_WIDTH`<br/>`DEBUG_MODE_WINDOW_HEIGHT`|`1280`<br/>`720`|Overrule the window size of the game settings in debug mode with these flags.|
||||
|`DEBUG_LOG_LIST_POOLS`|`true`|All `ListPools` (`ANIMATIONS`, `STATEMACHINES`) will log every _add_ and _remove_ operation, so you can keep track of the timing, when elements are added or removed.|
|`DEBUG_LOG_STATEMACHINE`|`true`|The `StateMachine` logs every added and removed state, as well as all changes and transitions for each object.|
|`DEBUG_LOG_RACE`|`true`|`RACE` logs every query (start and result) and every dropped item.|

