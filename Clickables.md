> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - ✔`Clickables` - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## Clickable Controls
All controls that can be clicked (the Buttons, the [[InputBox]] and all [[Checkables]]) add some more variables to the pool:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/f74f17c6-1a5f-498e-8c76-f4ab5969c211)

| | |
|---|---|
|`on_left_click`<br/>`on_middle_click`<br/>`on_right_click`<br/>`on_double_click`|A callback to be invoked when the event occurs.<br/>**NOTE:** You must enter the function name _without braces_! See example at the bottom of this page|
|`on_enter_sound`<br/>`on_leave_sound`<br/>`on_click_sound`|Pick or enter the name of a sound asset here to have it played when the event occurs|
|`hotkey_left_click`<br/>`hotkey_middle_click`<br/>`hotkey_right_click`|Enter the string representation of a hotkey here, that shall trigger the event.<br/>Examples: `vk_enter`, `vk_escape`, `A`, `F5`. See [GameMaker Keyboard Input](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/Keyboard_Input.htm)|
|`hotkey_only_when_topmost`|If true, the hotkey only works, if this control is not hidden in any way. See `GUI_EVENTs` at [[Utility and Helper #macros]]|

## TextButton and ImageButton
The two button controls add these variable definitions:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/b93f0787-bf9a-4b08-a34f-379e66649427)



### How to enter a callback function correct
Enter the name of a function _without braces_ here (it's an expression!) to have the callback invoked in the respective click event.

|Right|Wrong|
|---|---|
|![image](https://user-images.githubusercontent.com/19487451/175800497-2582cf38-bfa7-4f45-a297-c42e19ff884b.png)|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/845926f5-d95b-4060-bbc4-b51931528ebc)|

---

> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - ✔`Clickables` - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
