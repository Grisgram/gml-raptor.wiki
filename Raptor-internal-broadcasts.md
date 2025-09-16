`raptor` also uses the broadcasting system internally, all its messages are prefixed with `raptor_<message_name>` to avoid collisions with your own custom messages.

However, it might be handy to listen to some of the `raptor`-internal messages, as some of them can be of interest for your running game.<br/>

## RAPTOR_* Broadcasts
Here is a list of the internal messages sent by `raptor`.
|Name (#macro)|Sent when|Data|
|--|--|--|
|**Popup and MessageBox Broadcasts**|||
|`RAPTOR_BROADCAST_MSGBOX_OPENED`|When a MessageBox instance gets shown in the screen (Whenever any of the `msg_show_*` functions is called or a `MessageBox` instance is created and the `show` function is called)|- no data attached -|
|`RAPTOR_BROADCAST_MSGBOX_CLOSED`|When a MessageBox instance is closed|- no data attached -|
|`RAPTOR_BROADCAST_POPUP_SHOWN`|When the `show_popup` function of `raptor` gets called|Holds the name of the popup that has been made visible<br/>`{ name: "name" }`|
|`RAPTOR_BROADCAST_POPUP_HIDDEN`|When the `show_popup` function of `raptor` gets called|Holds the name of the popup that has been made invisible<br/>`{ name: "name" }`|
|`RAPTOR_BROADCAST_POPUP_DESTROYED`|When the `popup_destroy` function gets called|Holds the name of the popup that has been destroyed<br/>`{ name: "name" }`|
|**Game Loading Broadcasts** ![image](https://github.com/coldrockgames/.github/blob/main/public_images/raptor-pro-tag.png?raw=true)|||
|`RAPTOR_BROADCAST_GAME_LOADING`|When the `savegame_load_game` function started loading a savegame|- none -|
|`RAPTOR_BROADCAST_GAME_LOADING_NEW_ROOM`|When the savegame system has switched to the target room|- none -|
|`RAPTOR_BROADCAST_GAME_LOADED`|When the `savegame_load_game` function finished loading a savegame|- none -|
|`RAPTOR_BROADCAST_DATA_GAME_LOADED`|When the `savegame_load_struct_async` function finished loading a data-only savegame file|- none -|
|**Game Saving Broadcasts**|||
|`RAPTOR_BROADCAST_GAME_SAVING`|When the `savegame_save_game` function started saving a savegame|- none -|
|`RAPTOR_BROADCAST_GAME_SAVED`|When the `savegame_save_game` function finished saving a savegame|- none -|
|`RAPTOR_BROADCAST_DATA_GAME_SAVED`|When the `savegame_save_struct_async` function finished saving a data-only savegame file|- none -|
|**Other Broadcasts**|||
|`RAPTOR_BROADCAST_WINDOW_SIZE_CHANGED`|When the application window size has changed.<br/>`NOTE:` This broadcast only occurs, when you have set `WATCH_FOR_WINDOW_SIZE_CHANGE` to `true` in the `Game_Configuration` script, or when running HTML5.|- none -|
|`RAPTOR_BROADCAST_SCENE_LOCKED`|Sent by the `set_scene_locked` function<br/>(See [[Scene Locking]]).|- none -|
|`RAPTOR_BROADCAST_SCENE_UNLOCKED`|Sent by the `set_scene_unlocked` function<br/>(See [[Scene Locking]]).|- none -|

## RAPTOR Broadcast Filters
There are also macros defined that create a message filter for groups of raptor broadcasts:
|Name (#macro)|Covers|
|--|--|
|`RAPTOR_MESSAGEBOX_BROADCAST_FILTER`|Catches open/close broadcasts for message boxes.|
|`RAPTOR_POPUP_BROADCAST_FILTER`|Catches the show/hide/destroy broadcasts for popups.|
|`RAPTOR_SAVEGAME_BROADCAST_FILTER`|Catches all loading and saving broadcasts from the savegame system (data files and full savegames)|
|`RAPTOR_MOUSE_UI_BROADCAST_FILTER`|Catches the mouse-over-ui enter/leave broadcasts.|
