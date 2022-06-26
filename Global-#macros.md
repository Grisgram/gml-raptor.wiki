`raptor` defines some controller objects, like the `GameController` and the `RoomController` objects.
All those declare macros that are named identical to their object name, but upper case and always point to the active instance of the object.

### GAMECONTROLLER
You can access this from anywhere in your game. It holds the active `GameController` object, that has been persistently created in `rmStartup`.

### ROOMCONTROLLER
The `RoomController` object is not persistent and **it must not be persistent!**
With this macro you can always access the controller of the currently active room.

_"Why may a RoomController not be persistent?"_

Because of the processing queues from the `Animation` and `StateMachine` subsystems. They need to be cleaned up explicitly when a room ends. This is the reason, why the project template declares its own controller object in each room. They all are children of `RoomController`.

### STATEMACHINES
A globally managed [[ListPool]] that controls all running [[StateMachine]] instances. It is declared in the `RoomController` object.

### ANIMATIONS
A globally managed [[ListPool]] that controls all running [[Animation]] instances. It is declared in the `RoomController` object.

### SAVEGAME_SAVE_IN_PROGRESS
This holds a boolean that returns true, while the [[Savegame System]] is serializing your object data to the savegame file.<br/>
See the documentation of the [[Savegame System]] for more details, how and when you might want to use this.

### SAVEGAME_LOAD_IN_PROGRESS
This holds a boolean that returns true, while the [[Savegame System]] is serializing your object data from the savegame file and is actively creating your game objects.<br/>
See the documentation of the [[Savegame System]] for more details, how and when you might want to use this.
