The repository contains a folder named `example_project`.<br/>
It contains a very small demo application showing a main menu (hover over the items to see tooltips!) and you can even start a small game, that... to be honest... doesn't make any sense as a game itself, but demonstrates the use of the [[StateMachine]] and [[Animation]] systems quite well.

The main topics demonstrated in this project are:

## Main Menu
* Using the [[UI Basic Controls]] (Buttons, ImageButtons, InputBox, Label, Tooltip)
* Using the data from the [`version.json`](https://github.com/Grisgram/gml-raptor/wiki/Starting-for-the-first-time#the-versionjson-file) file
* [[LG Localization]]
* Locale hotswapping in the running game (The flag buttons in the top right corner)
* Usage of the [[Savegame System]] to load/save your profile name as you enter it in the InputBox.
* [[The MsgBox Functions]]

## The Game
* [[StateMachine]]
* [[Animation]]
* [[RACE (The Random Content Engine)]]

The game is a very simple thing that shows a spawner object in the middle of the screen and your character.

You move with WASD keys and when you go closer to the spawner, a random monster (shown as super-dangerous red, green or blue dots! ;-)) will appear and walk around. Getting closer to the monster will make it hunt you. When it touches you, it explodes and vanishes.<br/>
That's all what the game does, but it demonstrates the `Race` concept by spawning random monsters from a loot table, utilizes the [[StateMachine]] to react on the hero's position and even the hero's movement uses the [[StateMachine]]s' callback functions for events!

You don't have to declare a single keypress event to make the hero move! StateMachine covers even interactive inputs!

The monsters are designed to move faster than you, so they will always catch you. It's there to demonstrate the [[Animation]] system when used together with a [[StateMachine]] for spawning and despawning objects.

Open the project, start it and look at the source code! The most important parts of `raptor` are covered here in a few lines of code -- and exactly this is, what `raptor` is made for: Create astounding results by combining objects that work well together at a great speed, high comfort and with very little code to write!

Enjoy - I hope, you like `raptor` as much as I do

Yours,
Mike

PS: Don't hesitate to open discussions with questions and suggestions for `raptor`!<br/>
I'll happily discuss any ideas!