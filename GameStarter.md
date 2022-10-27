Two of the most important moments in a game are the "start" and the "end" of the game.

While the former creates your globals and prepares everything your game needs, the latter is responsible for cleaning up and maybe disconnecting from any external resources or servers.

This is, what the `GameStarter` is designed for.<br/>
It generalizes the moments of the game start by abstracting the initialization of the first room (`rmStartup`), loading your settings and invokes two callbacks: `onGameStart` and `onGameEnd`.

These functions are defined in the `Game_Configuration` script of the `_GAME_SETUP_` folder of the project, thus taking away the need of fiddling code into any events of objects and instead provide a clean function where you can do your initialization tasks.

But the `GameStarter` does much more for your game. Let's start with some variables.

## Variable Definitions of the GameStarter
![image](https://user-images.githubusercontent.com/19487451/198209287-3b323b4d-4f19-41f6-9937-e6211c8942f8.png)

|Variable|Description|
|---|---|
|`goto_room_after_init`|This is the room that will be entered after the `onGameStart` callback (and any async operations, more on that below) are finished|
|`fade_in_frames_first_room`|The `GameStarter` uses the [[Room Transitions]] of the [[RoomController]] to allow a soft fade-in of the first user-visible room in the game. The default value `0` disables fading and just shows the room|

Edit the settings of the `GameStarter` in `rmStartup`.