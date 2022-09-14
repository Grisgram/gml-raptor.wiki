The UI system of `raptor` is not targeted to be a full-fledged UI library. Instead it provides some basic objects to cover some standard tasks. The main benefit of the objects provided here is that they are all implemented to auto-resolve strings through the [[LG Localization]] subsystem and format text through [Scribble](https://github.com/JujuAdams/Scribble).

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