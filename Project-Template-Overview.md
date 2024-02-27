
# Project Structure
When you create a new game from the template, it contains several folders and three rooms:
* The `rmStartup` (hidden in the `_GAME_SETUP_` section in the picture below)
* The `_raptorTemplateRoom` (more on that later)
* The `rmMain`, which is the room, you will see when you hit `F5`

It looks like this:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/4258cfa9-fa90-420f-95db-3a1e77d70a26)

Unfortunately, GameMaker does not save the colors of folders in the template file, so on your side those folders will very likely not be colored like that. I got used to these colors over time, but that's just a personal taste.

Let's go through the sections one-by-one so you understand how the template works.

## \_GAME_SETUP\_
This is the most important section and the one where you will make most of your initialization changes.

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/cfbc9ae7-de2c-45da-b5bf-d5431021e2c3)

### browser_extensions
This folder contains YAL's Browser Click extension, which I have adapted a bit to fit into the startup cycle of `raptor`. It should not be necessary to change anything in there, but you can play around with the colors of the loading bar in the `gmcallback_imgloadbar` script.

### startup
Here you find the first room of the game, `rmStartup`. It is set as first room in the game settings and will do nothing, except initializing the `PersistentGameController` and `GameStarter` objects. The GameStarter invokes the initialization scripts (we'll cover those in a moment) and then jumps forward to `rmMain` which is the first room in the game you can work with.<br/>
You should not make changes in here<br/>except for the _room's size_, if necessary. This is the only reason why those two files are located in `_GAME_SETUP_`.

### Script files
The scripts contained here initialize your game. Each of these files has a comprehensive file header and a comment block that explains what is set in each of them.

|File|Description|
|---|---|
|Browser_Click_Handler|Open Links in new tabs. Ignore (but don't delete!) if you are not doing a `HTML5` game|
|Draw_Debug_Info|Contains a callback you can fill with code to print debug info on the screen.<br/>A detailled documentation can be found at the [[DEBUG_MODE\|Configurations-(Default,-release,-beta)#debug_mode]] page|
|Game_Configuration|**The most important of all files!**<br/>You set up the [[App Theme\|App-Theming]], create scribble fonts, load initialization files, etc. Look inside!|
|Game_Exception_Handler|Creates encrypted [[Crash logs]] on disk, which you can pick up later|
|Game_Particle_Types|Holds the generated code of the _Particle Editor_ for the [[Particle Effects]] module|
|Game_Settings|Save your settings (sounds, volume, all other settings from the running game) through this script to have an automated save/load process of your settings on game start and game end. Look inside!|
|LG_Configuration|Configuration switches for the localization system|
|Logger_Configuration|The settings for the [[Logger]] module|
|MessageBox_Configuration|Configuration switches for the [[MessageBox Functions]]|
|Race_Configuration|The settings for [[RACE (The Random Content Engine)]]|
|Savegame_Configuration|The settings for the [[Savegame System]]|

## \_gml_raptor\_ and \_gml_raptor_packages\_

![image](https://user-images.githubusercontent.com/19487451/174990249-a64986b6-85d4-482c-b686-0007166d2b98.png)

The `_gml_raptor_` folder contains all the platform classes. You should not make changes here, but if you do, keep in mind that they get overwritten with every new release of the platform.

You see a `_platform_documentation_` folder in there: It contains (in plain text format) most of the information that can be found here in the wiki but accessible directly in the IDE if you want to look something up. If you don't want that, delete the folder. It's ok.

In the `_gml_raptor_packages_` folder are my own libraries that I included in the template.<br/>Both of them are available as stand-alone repositories at github too: [outline_shader_drawer](https://github.com/Grisgram/gml-outline-shader-drawer) and [animated-flag](https://github.com/Grisgram/gml-animated-flag).<br/>If you do not plan to use any of them, you can safely delete them, **but remove the animated flag object from `rmMain` before you do so!**
The default room contains one animated flag just to show, that everything is up and running.

## \_third_party_packages\_

**NOTE:** Pre 2.0 of `raptor`, this folder was named "juju" because raptor only contained his libraries at that time. In the meantime, as raptor grew, there are other packages included as well.

![image](https://user-images.githubusercontent.com/19487451/174992858-c0a9b48d-3065-4081-9a99-4af11dbc2d6d.png)

Finally, this section contains the two required libraries from [@JujuAdams](https://github.com/JujuAdams): [Scribble](https://github.com/JujuAdams/scribble) and [SNAP](https://github.com/JujuAdams/SNAP).<br/>
The same rules apply here: Do not change them, unless you know what you're doing and keep in mind, that they might very well get overwritten with the next release of the platform!

## The Rooms

By default, I have set up three rooms, `raptorTemplateRoom`, `rmMain` (meant to be the main menu, the _landing page_, if you want) and `rmPlay` meant to be the action room, where the game happens.

### raptorTemplateRoom
This is an empty room, containing the default layers used by `raptor`, a `Controllers` layer which holds a `TemplateRoomController` object derived from `RoomController` and a default `MouseCursor` instance.<br/>
See this room as a template to copy new rooms for your game. Inheriting rooms still is extremely buggy in GameMaker, so I did not create a generic room to inherit. Instead I always copy a new room from an empty template by selecting the room _and_ the room controller from the template and `Ctrl-D`uplicate them.

### rmMain
This room is the first visible room of the game. It contains a single animated flag to have something show up when the game starts. 
Of course, you are not required to have this as the starting room, but `rmMain` is a quite common and generic name, so even if you just want to use it for your intro, it should be ok.

### rmPlay
`rmPlay` is meant to be the "action room" where the game happens.
This room is empty, but also contains the default layers I use for my games. You can delete it without any consequences if you don't want it.

### How to get rid of rmMain
In case, you really can't accept `rmMain` as the room's name, you must change one setting in the `rmStartup` room within the green `_GAME_SETUP_` section.
Open the room editor for `rmStartup` and find the `GameStarter` object. 

![image](https://user-images.githubusercontent.com/19487451/174997182-cdc73ef6-eb5c-4033-ac42-73bf14bf5bc0.png)

Double-click it and open the `Variables` window.
You should see a variable there that points to `rmMain`. This is the target that the GameStarter will move to after initialization.
Set this to the room that you would like to launch after init.

That's it for the project structure! Head on now to [[Starting for the first time]].