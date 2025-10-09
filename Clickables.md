### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - ✔`Clickables` - [[Checkables]] - [[ListBox]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## Clickable Controls
All controls that can be clicked (the Buttons, the [[InputBox]] and all [[Checkables]]) add some more variables to the pool:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/f74f17c6-1a5f-498e-8c76-f4ab5969c211)

| | |
|---|---|
|`on_left_click`<br/>`on_middle_click`<br/>`on_right_click`<br/>`on_double_click`|A callback to be invoked when the event occurs.<br/>**NOTE:** You must enter the function name _without braces_!<br/>See example at the bottom of this page<br/>The callback receives 1 argument: The `sender` (= the clicked control)|
|`on_enter_sound`<br/>`on_leave_sound`<br/>`on_click_sound`|Pick or enter the name of a sound asset here to have it played when the event occurs|
|`hotkey_left_click`<br/>`hotkey_middle_click`<br/>`hotkey_right_click`|Enter the string representation of a hotkey here, that shall trigger the event.<br/>Examples: `vk_enter`, `vk_escape`, `A`, `F5`. See [GameMaker Keyboard Input](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Game_Input/Keyboard_Input/Keyboard_Input.htm)|
|`hotkey_only_when_topmost`|If true, the hotkey only works, if this control is not hidden in any way. See `GUI_EVENTs` at [[Utility and Helper #macros]]|

> [!TIP]
> In some cases you might want to have a control react to multiple keys, like `Enter or Space` or `W or Up-Arrow`.\
> You may pipe multiple keys in the hotkey-properties, like `vk_space|vk_enter`. The hotkey will be triggered if _any_ of the mentioned keys is pressed.

## TextButton and ImageButton
The two button controls add these variable definitions:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/bf9c2551-a878-4a34-a837-14af2216a5d0)

Plus, the `ImageButton` adds one more:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/6045d7c5-48b1-40ec-bffd-f36bcd4a7e41)

| | |
|---|---|
|`image_index_default`<br/>`image_index_mouse_over`<br/>`image_index_mouse_down`|The first image is the neutral image, the second is a bit brighter, when the mouse is over and the third one is a bit smaller, so it looks as if it were pressed down.<br/>See here the default button sprite with 3 frames:<br/>![sprDefaultButton_strip3](https://github.com/Grisgram/gml-raptor/assets/19487451/2ce97f82-7aa5-480f-b82a-c72f29b94c27)|
|`sprite_to_use`| This is the sprite that will be rendered at the button's surface |

## The Slider Control
This control offers a user-friendly way to enter a value by dragging a _knob_ along a _rail_ to change a value between a set _min_ and _max_ value.<br/>
<p align="center"><img src="https://github.com/Grisgram/gml-raptor/assets/19487451/ba453031-a065-4069-855a-36a01af52418" style="display:block; margin:auto;"></p>

It brings quite a lot new variable definitions on board:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/2ebf5bf2-fc90-4232-9a2e-2ec85334b9ed)

| | |
|---|---|
|`value`<br/>`min_value`<br/>`max_value`|The actual value, and the min-max range of values (both including)|
|`on_value_changed`<br/>`on_mouse_enter_knob`<br/>`on_mouse_leave_knob`|Callbacks, when the value changes or the mouse touches the knob|
|`rail_sprite`<br/>`knob_sprite`|Sprites to use for the graphical elements of the `Slider`|
|`knob_xscale`<br/>`knob_yscale`|`image_scale` of the knob sprite in x and y|
|`auto_text`|What text shall be auto-generated on the Slider. Values are `text_is_value`, `text_is_percent` or `none`|
|`auto_text_position`|Depending on `orientation_horizontal`, you choose whether the text shall be rendered _above_ or _below_ (horizontal) or to the _left_ or _right_ (vertical) of the slider rail|
|`orientation_horizontal`|Choose, whether you want a horizontal or vertical slider orientation.<br/>`Horizontal` means, value goes up from left-to-right and<br/>`Vertical` means, value goes up from bottom-to-top|

## How to enter a callback function correct
Enter the name of a function _without braces_ here (it's an expression!) to have the callback invoked in the respective click event.

|Right|Wrong|
|---|---|
|![image](https://user-images.githubusercontent.com/19487451/175800497-2582cf38-bfa7-4f45-a297-c42e19ff884b.png)|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/845926f5-d95b-4060-bbc4-b51931528ebc)|

---

### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - ✔`Clickables` - [[Checkables]] - [[ListBox]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
