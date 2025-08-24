## Most important objects
In the diagram below you see some objects with a thick yellow border.<br/>
These are the most important objects when working with `raptor`, and you should consider making one of them the parent to each of the GameObjects you create.

### \_raptorBase
The base of all objects is the `_raptorBase`. 
It is _strongly recommended_, that you make as many objects as possible in your game a child of this class (even inject it as base to objects from other libraries, if they have "none" set as parent and are part of your active game scenes!<br/>
The reason for this is, that this object covers one of the most powerful features of `raptor`: _click-through_!<br/>
> [!IMPORTANT]
> Make sure, you read the features of this base object in [[_raptorBase]].

### \_raptorTooltipBase
Enhances the `_raptorBase` with tooltip functionality. Two new variable definitions are added:
* `tooltip_text`: A [[LG Localization]]-compatible string to be displayed as tooltip when the mouse hovers over
* `tooltip_object`: The asset/game object to use to display the tooltip. The default is `Tooltip`, which comes with raptor.

### Saveable
All `Saveable` objects will automatically be part of the savegame. This (or one of its children) is by far the most important object to derive from. See the documentation of the [[Savegame System]] on how to work with objects of that type.

### LGTextObject
Is also `Saveable`, but it additionally offers an instance variable `text` that will automatically resolve to a localized string from the [[LG Localization]] subsystem.

### StatefulObject
This will very likely be the base object for all your living and interactive objects in the game whether they're switches, doors, monsters or even the player object itself. Use the power of the [[StateMachine]]. It works in perfect harmony with raptor's [[Animation]] subsystem.

### UI Controls
In the project template, you find a folder `_gml_raptor_ui_`, which contains a full set of _skin- and theme-able controls_.

Together with the new [[ControlTree]] in `raptor3`, they form a powerful base for all UI-related tasks in your game! See [[UI Subsystem]], especially [[UI Skins]] and [[UI Themes]] to learn more!

In addition, [[RACE (The Random Content Engine)]] will spice your game up with an easy-to-use way to randomize the content in your game.

## Object Hierarchy
<img width="854" height="937" alt="raptor-objects drawio" src="https://github.com/user-attachments/assets/40e20655-8808-489e-af02-42963efb8ecf" />
