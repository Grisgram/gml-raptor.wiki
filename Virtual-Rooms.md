# Virtual Room Management System
This system provides functions for creating, managing, and navigating "virtual rooms" within a larger physical room. These virtual rooms act as distinct, moveable areas, allowing for dynamic room organization and camera control. It offers precise control over the camera's viewport, allowing developers to seamlessly transition between these virtual rooms and the game's primary "physical room".

# Virtual Room #macros

|Macro|Description|
|---|---|
|`VIRTUAL_ROOM`| Stores the selected virtual room. (The global variable is undefined if no room is currently selected.)|
|`VIRTUAL_ROOM_WIDTH`<br/>`VIRTUAL_ROOM_HEIGHT`|Width and height of the selected virtual room.|
|`VIRTUAL_ROOM_TOP_EDGE`<br/>`VIRTUAL_ROOM_BOTTOM_EDGE`|Top and bottom edge of the selected virtual room.|
|`VIRTUAL_ROOM_LEFT_EDGE`<br/>`VIRTUAL_ROOM_RIGHT_EDGE`|Left and right edge of the selected virtual room.|
|`VIRTUAL_ROOM_CENTER_X`<br/>`VIRTUAL_ROOM_CENTER_Y`|Center of the selected virtual room.|
|`VIRTUAL_ROOM_ASPECT_RATIO`|Aspect ratio of the selected virtual room. <br/> (VIRTUAL_ROOM_WIDTH / VIRTUAL_ROOM_HEIGHT)|

# Virtual Room functions

## get_virtual_room
```JS
/// @function		get_virtual_room(_name)
/// @description	Returns a virtual room with the given name.
///                     (You may want to modify your virtual room at runtime.)
/// @param {string} _name               The name of the given virtual room.
/// @returns {struct} virtual_room      The runtime struct for the virtual room.
get_virtual_room = function(_name) {
```

## virtual_room_exists
```JS
/// @function		virtual_room_exists(_name)
/// @description	Checks if a virtual room with the given name exists.
/// @param {string} _name               The name of the virtual room.
/// @returns {bool} exists              Indicates if the virtual room exists.
virtual_room_exists = function(_name) {
```

## is_virtual_room_selected
```JS
/// @function		is_virtual_room_selected(_name)
/// @description	Checks if a virtual room is currently selected.
/// @param {string} _name               The name of the given virtual room.
/// @returns {bool} is_selected         Indicates if the given virtual room is selected.
is_virtual_room_selected = function(_name) {
```

## create_virtual_room
```JS
/// @function		create_virtual_room(_x, _y, _width, _height, _name)
/// @description	Creates and returns the new virtual room.
/// @param {real} _x                    The left edge of the virtual room.
/// @param {real} _y                    The top edge of the virtual room.
/// @param {real} _width                The width of the virtual room.
/// @param {real} _height               The height of the virtual room.
/// @param {string} _name               The identifier of the virtual room.
/// @returns {struct} virtual_room      The runtime struct for the virtual room.
create_virtual_room = function(_x, _y, _width, _height, _name) {
```

## delete_virtual_room
```JS
/// @function		delete_virtual_room(_name)
/// @description	Delets the given room if it is not currently selected.
/// @param {string} _name               The name of the given virtual room.
/// @returns {bool} is_deleted          Indicates if the given virtual room was deleted.
delete_virtual_room = function(_name) {
```

## set_camera_to_virtual_room
```JS
/// @function		set_camera_to_virtual_room(_name)
/// @description	Sets the camera min/max coordinates according to the given virtual room.
///                     (The given virtual room is now selected.)
/// @param {string} _name               The name of the given virtual room.
/// @returns {bool} is_selected         Indicates if the given virtual room is now selected.
set_camera_to_virtual_room = function(_name) {
```

## set_camera_to_physical_room
```JS
/// @function		set_camera_to_physical_room()
/// @description	Sets the camera min/max coordinates according to the physical room.
///                     (No virtual room is now selected.)
/// @returns N/A
set_camera_to_physical_room = function() {
```
