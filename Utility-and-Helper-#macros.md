`raptor` declares some macros that I considered useful (or I just got used to them, whatever ;-))

At the end of this page you can view the definition of all the macros, but let me spend a view word on each beforehand:

### EXIT_GAME
GameMaker developers know, that now every platform supports a clean exit of the game, especially consoles (and iOS, why ever) react a bit sniffy if you call the `game_end()` function of GameMaker.<br/>
So, instead of calling `game_end();`, just write `EXIT_GAME;` when you want to quit. The macro does nothing, if running on a platform that does not support `game_end`, otherwise, it calls it and ends the game.

### IS_HTML
Convenience replacement of the always-reappearing `(os_browser != browser_not_a_browser)`

### IS_SCRIBBLE_LOADED
It may be, that you need to know whether scribble is loaded (well, you _should_ know it in your own games...). However, `raptor` needs to detect whether you have removed scribble or not, so this macro is mostly used internally, but if you do generic stuff, it might become handy for you too.

### SCRIBBLE_COLORS
Just another convenience thing, I do not like to talk to globals directly, even more so when their name starts with two underscores, which normally represents a *"don't touch me, I am internal"* variable scope.<br/>
So, to avoid that, I declared `SCRIBBLE_COLORS` which is just a text replacement for `global.__scribble_colours`.

### MY_NAME
This macro is very handy when writing logs to the console from an object. It resolves to `object_get_name(object_index) + "(" + string(id) + ")"`, which produces a human readable name of the object including the instance id in the log.<br/>
_Example:_ `log(MY_NAME + " created.");`<br/>
would produce a line like `PlayerObject(100036) created.`<br/>
Printing out the instance id can help you find cruel bugs, when something doesn't react as expected. You can always see, which instance is active.<br/>
**NOTE:** Only works when object-scoped! In script scopes, no `object_index` exists.

### log
Just a plain simple replacement for `show_debug_message`.<br/>
Shorter to write and appears in red in the source code view, so can be distinguished better from normal function calls (`show_debug_message` is shown in the same orange color as any other call, so logs can't be found so easily).

### logd
A local function dump macro ("logd" means "logdump") which accepts any number of parameters (up to 16) and dumps them out.<br/>
*Example:* `logd(x,y,direction,speed);` would produce a line like<br/>
`***VALUE DUMP***|342|144|0|90`<br/>
This is a very convenient way, to dump out some variables quickly if you want to see whats going on.


```JS
/// this macro ends the game if the platform supports it
#macro EXIT_GAME	if (os_type == os_windows || os_type == os_android || os_type == os_macosx || os_type == os_linux) game_end();

// detect if running the html5 target
#macro IS_HTML		(os_browser != browser_not_a_browser)

// detect if the scribble library is loaded
#macro IS_SCRIBBLE_LOADED	script_exists(asset_get_index("scribble"))
#macro SCRIBBLE_COLORS		global.__scribble_colours

/// better human readable version of this instance's name (for logging mostly)
#macro MY_NAME object_get_name(object_index) + "(" + string(id) + ")"

/// shorter to write debug output
#macro log	show_debug_message
#macro logd var __log__d_=function(){var line="***VALUE DUMP***";for(var i=0;i<argument_count;i++)line+="|"+string(argument[i]);show_debug_message(line);}__log__d_

```