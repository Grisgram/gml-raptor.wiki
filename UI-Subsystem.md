With `Release 3.0` of raptor, a complete rewrite of the UI took place.
All controls, windows and MessageBoxes have been rewritten and now offer functionality that you know from Windows Development (if you ever did that...)

## Control layers
First thing to know is, that there are _two layers of controls_ available in raptor.<br/>
There are the _base controls_, which reside in `UI\controls` folder of raptor and are all prefixed with "Raptor" in their name (like `RaptorLabel`, `RaptorTextButton`,...).<br/>**You should _not modify these controls_!**<br/>
The second layer, are "your" controls, which are located in the `_gml_raptor_ui_` folder in the root of your project.<br/>**These controls are here, to be adapted to your own needs.**<br/>They are all "empty" child object of the `Raptor*` internal controls. 
Change variables, sprites, behavior, add code, do whatever you need to do with these controls.

Why are there two layers?<br/>
With 3.0, raptor was split into several smaller packages. The `raptor core` contains everything raptor, as it always has been. _In addition to that_, there are now some smaller packages available, that are safe from being changed through a raptor update. So far, when you tinkered with the internal controls of raptor, you were always at risk, when updating, that I might have changed something in the controls and maybe your work gets overwritten.<br/>With the new system, you are safe. You can update raptor any time, but your controls will not be affected.

## Ways to create your UI
With that being said, let's take a look at what is contained in the `raptor UI subsystem`:
* All controls are implemented to auto-resolve strings through the [[LG Localization]] subsystem and format text through [Scribble](https://github.com/JujuAdams/Scribble)
* All controls can be `docked`, `aligned`, `anchored` or `positioned freely` in their _container_
* Available containers are `the desktop/game ui layer`, the `Window` control or the invisible `Panel` control
* You add controls in one of these ways:
  * Create your hierarchy/layout through the [[ControlTree]] in code (this is the _new recommended way since 3.0_)
  * Add them to the "desktop" of your game by adding controls to the `UI_ROOT` panel, which is available globally in every room (Each room has its own `UI_ROOT`), declared in the [[RoomController]]
  * Place them freely in the _Room Editor_, as you always did
  * _Future Feature:_ Use the UI Designer tool (working on it, not yet released)

## Available controls
The controls are built object-oriented (as far as GML allows this) and follow this hierarchy:
![raptor-objects-ui](https://github.com/Grisgram/gml-raptor/assets/19487451/99aacdc1-23f7-4a15-9da8-88fd91b2601f)

|Control|Description|
|---|---|
|[[TextButton]]|A standard button, containing a scribble-string as caption|

Available base objects (that work without inheriting from them, but normally you want to derive from them and adapt to the needs of your game) are:
* A `TextButton` 
* An `ImageButton`
* A `Label`
* An `InputBox` that supports text selection (with mouse and keyboard) and copy & paste
* A `CheckBox`
* A `RadioButton` which can be assigned to a `RadioGroup` to allow multiple Radio-Groups in one Layout
* A highly configurable `Tooltip` object
* A `Window` object with title bar and render area that supports dragging
* A `MessageBox` implementation, including a helper class to create one-liner _Ok, OkCancel, YesNo_ questions.

When you start the [[Example Project]] Demo, you see these objects in action.

You can create your UI directly in the room editor and set properties in the `Variable definitions` of your UI objects directly there. It works a bit like good old _Windows Forms_ development we did in C# 10 years ago.

I found it very useful in the past to have that visual room editor available when placing my buttons and labels, and to be honest, besides the main menu and a settings dialogue, most games are not _that UI heavy_. Together with the _PopupManager_, which you can find in the [[Tools, other Objects and Helpers]] section you have the most common needed functionality at hand, that is:
* Overlays, like a `Pause` screen
* MessageBoxes for Error Messages or quick Yes/No questions to the user
* The ability to enter a User/Profile name
* Tooltips where you need them

---

With that said, lets take a closer look. Read on in [[Configuring Controls]].