
# Project Structure
When you create a new game from the template, it contains several folders and three rooms (one of them hidden in the `_GAME_SETUP_` section.
It looks like this:

![image](https://user-images.githubusercontent.com/19487451/174982136-ac52ec0c-a269-44f0-b7e0-e6c21d34e0e3.png)

Unfortunately, GameMaker does not save the colors of folders in the template file, so on your side those folders will very likely not be colored like that. I got used to these colors over time, but that's just a personal taste.

Lets go through the sections one-by-one, so you understand, how the template works.

## \_GAME_SETUP\_
This is the most important section and the one, where you will make most of your initialization changes.

![image](https://user-images.githubusercontent.com/19487451/174984424-0f766242-7a97-4510-a3e6-25fa017f30f9.png)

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



