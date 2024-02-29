Starting a new game is as simple as creating a new project from the template, _but_:

* If you plan a desktop or console game (everything, except `HTML5` and `itch.io`), you're ready to go

* If you plan a `HTML5` game, read the chapter about HTML a bit down this page closely

* If you plan to release it on `itch.io`, after reading the HTML chapter, make sure, you also read the itch.io chapter, as this site has an additional challenger for us developers in stock

---

# The version.json file
`raptor` tries to read a file named `version.json` at startup from the included files root folder.<br/>
This file has a very simple structure, and a default version of it is included in the project template.
In this file, you provide the game version as a whole string and each part (major/minor/build) as integer values.

In the game, you have these macros available to access the values stored in the file:

| Macro                 | Data type |
|-----------------------|-----------|
|`GAME_VERSION_STRING`|string|
|`GAME_VERSION_MAJOR`|int|
|`GAME_VERSION_MINOR`|int|
|`GAME_VERSION_BUILD`|int|


The file looks like this:
```json
{
	"version": "0.1.0",
	"major": 0,
	"minor": 1,
	"build": 0,
}
```


# Will this be a HTML game?
This is the first question you have to ask yourself. If the answer is 'Yes', and if this will (also) support the HTML5 runtime, then there are a few steps you have to do *only once* per project. You need to get the correct javascript file name of your game.<br/>
Don't worry, this is not complicated. Here is a step-by-step guide for how to get your project ready for the HTML5 runtime.

The information shown here can also be found directly in the IDE in the `!_NEW_GAME_README_!` file<br/>which is in the root folder, visible at the bottom of your `Asset Browser`.

---

> [!IMPORTANT]
> **You have to do this only once in a project and only if you do HTML!**

---

## If you're making a HTML game:

Do these steps before you do ANYTHING ELSE

- Delete the `raptorTemplateRoom` folder, instead import the `raptor-Html-Template-Room` package

- Set `rmMain` and `rmStartup` (in the \_GAME_SETUP\_ folder) to `1920x940` resolution (room, camera, viewport)!<br/>

- Set `Game Options → HTML → General → index.html` back to DEFAULT!<br/>

- Set the build target (at the top right corner of GameMaker) to `HTML5` and start the game<br/>

- In the Browser press `Shift-Ctrl-I` (inspect) and look at the Source of `index.html`
		
- In line ~82/83 you find something like that:<br/>
`  <script type="text/javascript" src="game/gml-raptor.js?CMQAC=2015636066"></script>`
		  
- This `src` part contains the name of your game project and the correct javascript filename<br/>
`  src="game/gml-raptor.js?CMQAC=2015636066"`
		  
- Copy this part at the corresponding position in `index.html` in the included files

- Then you can set back to "index.html" in the game options
		
- TEST NOW!!
		
- If you see the flag in the browser, all is good. Go ahead, start developing!