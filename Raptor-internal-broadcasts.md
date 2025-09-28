`raptor` also uses the broadcasting system internally, all its messages are prefixed with `raptor_<message_name>` to avoid collisions with your own custom messages.

However, it might be handy to listen to some of the `raptor`-internal messages, as some of them can be of interest for your running game.<br/>

## RAPTOR_* Broadcasts
Here is a list of the internal messages sent by `raptor`.
|#macro|string|data|
|--|--|--|
|**Popup and MessageBox Broadcasts**|||
|`RAPTOR_BROADCAST_MSGBOX_OPENED`|`raptor_msgbox_opened`|-|
|`RAPTOR_BROADCAST_MSGBOX_CLOSED`|`raptor_msgbox_closed`|-|
|`RAPTOR_BROADCAST_POPUP_SHOWN`|`raptor_popup_shown`|name|
|`RAPTOR_BROADCAST_POPUP_HIDDEN`|`raptor_popup_hidden`|name|
|`RAPTOR_BROADCAST_POPUP_DESTROYED`|`raptor_popup_destroyed`|name|
|![image](https://github.com/coldrockgames/.github/blob/main/public_images/raptor-pro-tag.png?raw=true) **Game Loading Broadcasts**|||
|`RAPTOR_BROADCAST_DATA_GAME_LOADING`|`raptor_gamefile_datamode_loading`|filename|
|`RAPTOR_BROADCAST_DATA_GAME_LOADED`|`raptor_gamefile_datamode_loaded`|filename,<br/>data|
|`RAPTOR_BROADCAST_GAME_LOADING`|`raptor_gamefile_loading`|filename|
|`RAPTOR_BROADCAST_GAME_LOADED`|`raptor_gamefile_loaded`|filename|
|`RAPTOR_BROADCAST_GAME_LOADING_NEW_ROOM`<br/>⚠️ The green `room` variable holds the (new) current room|`raptor_gamefile_loading_new_room`|filename|
|`RAPTOR_BROADCAST_SAVEGAME_VERSION_CHECK`|`raptor_savegame_version_check`|filename,<br/>version|
|![image](https://github.com/coldrockgames/.github/blob/main/public_images/raptor-pro-tag.png?raw=true) **Game Saving Broadcasts**|||
|`RAPTOR_BROADCAST_DATA_GAME_SAVING`|`raptor_gamefile_datamode_saving`|filename|
|`RAPTOR_BROADCAST_DATA_GAME_SAVED`|`raptor_gamefile_datamode_saved`|filename,<br/>success|
|`RAPTOR_BROADCAST_GAME_SAVING`|`raptor_gamefile_saving`|filename|
|`RAPTOR_BROADCAST_GAME_SAVED`|`raptor_gamefile_saved`|filename,<br/>success|
|**Other Broadcasts**|||
|`RAPTOR_BROADCAST_WINDOW_SIZE_CHANGED`<br/>⚠️ Occurs only in HTML5 or when<br/>`WATCH_FOR_WINDOW_SIZE_CHANGE == true`|`raptor_window_size_changed`|-|
|`RAPTOR_BROADCAST_SCENE_LOCKED`<br/>⚠️ See [[Scene Locking]]|`raptor_scene_locked`||
|`RAPTOR_BROADCAST_SCENE_UNLOCKED`<br/>⚠️ See [[Scene Locking]]|`raptor_scene_unlocked`||
|`RAPTOR_BROADCAST_MOUSE_UI_ENTER`<br/>(Mouse entered any UI control, world scene will receive no events)|`raptor_mouse_ui_enter`||
|`RAPTOR_BROADCAST_MOUSE_UI_LEAVE`|`raptor_mouse_ui_leave`||

## RAPTOR Broadcast Filters
There are also macros defined that create a message filter for groups of raptor broadcasts:
|#macro|string|Covers|
|--|--|--|
|`RAPTOR_MESSAGEBOX_BROADCAST_FILTER`|`raptor_msgbox_*`|Catches open/close broadcasts for message boxes.|
|`RAPTOR_POPUP_BROADCAST_FILTER`|`raptor_popup_*`|Catches the show/hide/destroy broadcasts for popups.|
|`RAPTOR_SAVEGAME_BROADCAST_FILTER`|`raptor_gamefile_*`|Catches all loading and saving broadcasts from the savegame system (data files and full savegames)|
|`RAPTOR_SCENE_LOCK_FILTER`|`raptor_scene_*`|Catches the scene_locked/unlocked broadcasts.|
|`RAPTOR_MOUSE_UI_BROADCAST_FILTER`|`raptor_mouse_ui_*`|Catches the mouse-over-ui enter/leave broadcasts.|
