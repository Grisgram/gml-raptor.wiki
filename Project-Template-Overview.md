
# Project Structure
When you create a new game from the template, it contains several folders and three rooms (one of them hidden in the `_GAME_SETUP_` section.
It looks like this:

![image](https://user-images.githubusercontent.com/19487451/174982136-ac52ec0c-a269-44f0-b7e0-e6c21d34e0e3.png)

Unfortunately, GameMaker does not save the colors of folders in the template file, so on your side those folders will very likely not be colored like that. I got used to these colors over time, but that's just a personal taste.

Lets go through the sections one-by-one, so you understand, how the template works.

## \_GAME_SETUP\_
This is the most important section and the one, where you will make most of your initialization changes.

![image](https://user-images.githubusercontent.com/19487451/174992610-b8e0853e-4457-4146-b0a1-39ad1692f48e.png)

### browser_extensions
This folder contains YAL's Browser Click extension. It should not be necessary to change anything in there, but you can play around with the colors of the loading bar in the `gmcallback_imgloadbar` script.

### startup
Here you find the first room of the game, `rmStartup`. It is set as first room in the game settings and will do nothing else than initialize the `GameStarter` object. This object calls initialization scripts (we'll cover those in a moment) and then trampoline forward to `rmMain`, which is the first room in the game, you can deal with.<br/>
You should not do changes in here,<br/>except for the room's size, if necessary. This is the only reason, why those two files are located in `_GAME_SETUP_`.

### Script files
The five scripts contained here initialize your game. Each of those files has a comprehensive file header, a comment block that explains, what is set in each of them.

### Browser_Click_Handler
Open Links in new tabs. Ignore (but don't delete!) if you are not doing a HTML5 game.

### Draw_Debug_Info
Contains a callback you can fill with code to print debug info on the screen.

### Game_Configuration
**The most important of all files!** You set up the theme, create scribble fonts, load initialization files,... Look inside!

### LG_Configuration
Configuration switches for the localization system.

### Race_Configuration
Configuration switches for the random content engine.


## \_gml_raptor\_ and \_gml_raptor_packages\_

![image](https://user-images.githubusercontent.com/19487451/174990249-a64986b6-85d4-482c-b686-0007166d2b98.png)

The `_gml_raptor_` folder contains all the platform classes. You should not make changes here, but if you do, keep in mind, that they get overwritten with every new release of the platform.

You see a `_platform_documentation_` folder in there: It contains (in plain text format) most of the information that can be found here in the wiki, but ready at hand directly in the IDE if you want to look up something. If you don't want that, delete the folder. It's ok.

In the `_gml_raptor_packages_` folder are my own libraries, that I included in the template.<br/>Both of them are available as stand-alone repositories at github too: [outline_shader_drawer](https://github.com/Grisgram/gml-outline-shader-drawer) and [animated-flag](https://github.com/Grisgram/gml-animated-flag).<br/>If you do not plan to use any of them, you can safely delete them, **but remove the animated flag object from `rmMain` before you do so!**
The default room contains one animated flag just to show, that everything is up and running.

## \_juju\_

![image](https://user-images.githubusercontent.com/19487451/174992858-c0a9b48d-3065-4081-9a99-4af11dbc2d6d.png)

Finally, this section contains the two required library from [@JujuAdams](https://github.com/JujuAdams): [Scribble](https://github.com/JujuAdams/scribble) and [SNAP](https://github.com/JujuAdams/SNAP).<br/>
The same rules apply here: Do not change them, unless you know what you're doing and keep in mind, that they might very well get overwritten with the next release of the platform!
