The repository contains a folder named `example_project`.<br/>
It contains a very small demo application showing a main menu (hover over the items to see tooltips!) and you can even start a small game, that... to be honest... doesn't make any sense as a game itself, but demonstrates the use of the [[StateMachine]] and [[Animation]] systems quite well.

Also included is a small demonstration of [[Race (The Random Content Engine)]] with a simple `RaceTable` and some settings where you can tweak chances and enable/disable items.

The main topics demonstrated in this project are:

## Main Menu
![image](https://user-images.githubusercontent.com/19487451/176939997-2774896d-ddfa-496c-bd1a-68da973ffa66.png)

* Using the [[UI Basic Controls]] (Buttons, ImageButtons, InputBox, Label, Tooltip)
* Using the data from the [`version.json`](https://github.com/Grisgram/gml-raptor/wiki/Starting-for-the-first-time#the-versionjson-file) file
* [[LG Localization]]
* Locale hotswapping in the running game (The flag buttons in the top right corner)
* Usage of the [[Savegame System]] to load/save your profile name as you enter it in the InputBox - plain text and encryption are shown
* [[MessageBox Functions]]

## The StateMachine Game
![image](https://user-images.githubusercontent.com/19487451/176940549-d1a16496-2d99-4bc5-954c-843b076cf619.png)

The game is a very simple thing that shows a spawner object in the middle of the screen and your character. You move with WASD keys. The spawner is an ever-rotating... thing... that spits out enemies now and then. They have a yellow scanner range shown, where they are looking for you.

If you happen to get into their range, you die. To kill enemies, you need to touch them from the side or behind, without entering their scanner range. Just try to survive as long as possible!

**Starting tipp: DON'T MOVE!** Wait for the first three enemies to appear.

* [[StateMachine]]
    * Definition of states (The `Spawner`, the `Enemy` and the `Player` object act purely based on [[StateMachine]] and [[Animation]]).
    * Receiving events in states
    * State transitions (One state leads to another)
* [[Animation]]
    * Spawning, Despawning
    * Rotation
    * Death

## The Race Demo
![image](https://user-images.githubusercontent.com/19487451/176940348-76f458fd-accb-4a9d-9704-948987e7044e.png)

The `Race` demo is really held simple - what you should do here is, study the source code to see, _how this is done_. You will be surprised, how little code is necessary to create such a random board with `Race`. Don't forget, it's a weighted randomizer and you have full control with lots of flags for dropping items.<br/>
I encourage you again, to read the `Race` documentation in the wiki, there are some great examples, including a more complex `RaceTable` system with tables and sub-tables, references and more, that has been used in a game I made. `Race` can do _much much more_ than shown in this short example. This is just a starter for you.

The main topics in this demo are:
* Derived `raptor` controls (a simple Checkbox made from a button and a custom [[InputBox]]
* [[RACE (The Random Content Engine)]]

The game is a very simple thing that shows a spawner object in the middle of the screen and your character.

### Study the source code!
Open the project, start it and look at the source code. The most important parts of `raptor` are covered here in a few lines of code -- and exactly this is, what `raptor` is made for: Create astounding results by combining objects that work well together at a great speed, high comfort and with very little code to write!<br/>
Don't forget to look at the `Variable Definitions` of the objects in the `Room Editor`!<br/>
`raptor` uses many Variables which allows you to get half of the content done by simply setting some flags on the objects. This is especially true for the UI party, the controls.

Enjoy - I hope, you like `raptor` as much as I do

Yours,
Mike

PS: Don't hesitate to open discussions with questions and suggestions for `raptor`!<br/>
I'll happily discuss any ideas!