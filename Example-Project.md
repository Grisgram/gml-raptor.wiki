> [!NOTE]
> Due to its content (raptor-pro source code) this demo repository is not publicly available at the moment!\
> We are working on an information source for you where to grab example code.\
> Still the information here might be useful and give you an idea, what is possible with raptor.\
> We're a small team, please be patient with us!

---

[The gml-raptor-demo repository](https://github.com/coldrockgames/gml-raptor-demo) contains an example project.<br/>
It contains a very small demo application showing a main menu (hover over the items to see tooltips!) and you can even start a small game, that... to be honest... doesn't make any sense as a game itself, but demonstrates the use of the [[StateMachine]] and [[Animation]] systems quite well.

Also included is a small demonstration of [[Race (The Random Content Engine)]] with a simple `RaceTable` and some settings where you can tweak chances and enable/disable items.

## Main Menu
<img width="640" height="375" alt="image" src="https://github.com/user-attachments/assets/06e45bb4-eeef-48f7-a6b8-5bbdd7cba11e" />

The main topics demonstrated in this project are:
* Using the [[UI Subsystem]] (Buttons, ImageButtons, InputBox, Label, Tooltip)
* Using the data from the [`version.json`](https://github.com/Grisgram/gml-raptor/wiki/Starting-for-the-first-time#the-versionjson-file) file
* [[LG Localization]]
* [[UI Themes]] and [[UI Skins]]
* Locale hotswapping in the running game (The flag buttons in the top right corner)
* Usage of the [[Savegame System]] to load/save your profile name as you enter it in the InputBox - plain text and encryption are shown

## The StateMachine Game
![image](https://user-images.githubusercontent.com/19487451/176940549-d1a16496-2d99-4bc5-954c-843b076cf619.png)

The game is a very simple thing that shows a spawner object in the middle of the screen and your character. You move with WASD keys. The spawner is an ever-rotating... thing... that spits out enemies now and then. They have a yellow scanner range showing their field of vision.

If you happen to get into their range, you die. To kill enemies, you need to touch them from the side or behind without entering their field of vision. Just try to survive as long as possible!

**Starting tip: DON'T MOVE!** Wait for the first three enemies to appear.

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

The `Race` demo is really simple - what you should do here is study the source code to see _how this is done_. You will be surprised how little code is necessary to create such a random board with `Race`. Don't forget, it's a weighted randomizer and you have full control with lots of flags for dropping items.<br/>
I encourage you, again, to read the `Race` documentation in the wiki. There are some great examples including a more complex `RaceTable` system with tables and sub-tables, references, and more that has been used in a game I made. `Race` can do _much much more_ than shown in this short example. This is just a starter for you.

The main topics in this demo are:
* Derived `raptor` controls (a simple Checkbox made from a button and a custom [[InputBox]]
* [[RACE (The Random Content Engine)]]

The game is a very simple thing that shows a spawner object in the middle of the screen and your character.

## UI System 3.0
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/ca0eb6dd-9dde-4cbf-90f4-b01d4c6fd988)

This is a quite complex demo of the new [[UI Subsystem]], that has been released with `version 3.0` of `raptor`.

The demo covers these topics of the UI system:
* Aligning, Docking, Anchoring, Positioning of Controls through the new [[ControlTree]]
* Showing full custom dialogs designed with the [[ControlTree]]
  * (This does also include a demonstration of read-back from entered data in a dialog)
* Showing simple [[MessageBoxes|MessageBox-Functions]]

The new UI system is an almost full rewrite of the UI capabilities of `raptor`. I strongly recommend, that you read the entire section of the [[UI Subsystem]] and especially the [[ControlTree]] documentation in the wiki!

### Study the source code!
Open the project, start it, and look at the source code. The most important parts of `raptor` are covered here in a few lines of code -- and this is exactly, what `raptor` is made for: Creating astounding results by combining objects that work well together quickly, easily, and with very little code!<br/>
Don't forget to look at the `Variable Definitions` of the objects in the `Room Editor`!<br/>
`raptor` uses many Variables which allows you to get half of the content done by simply setting some flags on the objects. This is especially true for the UI and the controls.

Enjoy - I hope, you like `raptor` as much as I do

Yours,
Mike

PS: Don't hesitate to ask questions or provide suggestions for `raptor`!<br/>
I'll happily discuss any ideas!