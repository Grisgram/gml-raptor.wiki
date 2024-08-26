### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[ListBox]] - ✔`InputBox` - [[Mouse Cursor]] - [[ControlTree]]

---

## InputBox
This is a text box control allowing the user to input data.<br/>
It extends the `Clickable Controls` by these additional `Variable Definitions`:

![image](https://github.com/user-attachments/assets/9f4cf578-afaf-42be-9698-67cb7014552b)

| | |
|---|---|
|`text_color_focus`|Text color to use while this `InputBox` has the focus, defaulted through [[UI Themes]]|
|`border_color_focus`|Border color (surrounding the InputBox) to use while this `InputBox` has the focus, defaulted through [[UI Themes]]|
|`select_all_on_focus`|If true, all text will be selected, when the InputBox receives focus|
|`on_text_changed`|Callback to invoke, when the text changes|
|`on_got_focus`|Callback to invoke, when it receives focus|
|`on_lost_focus`|Callback to invoke, when it loses focus|
|`max_length`|Maximum number characters that can be entered|
|`tab_index`|The `InputBox` reacts to the `Tab` key to jump forward to the _next_ control and also on `Shift-Tab` to jump backwards to the _previous_ control. The `tab_index` defines the order for these jumps.<br/>If you leave the value at `-1`, a tab index is chosen automatically based on the number of InputBoxes in the room, so they will tab through in the order they are created. Set any value of zero or greater to force a specific tab index|
|`password_char`|A character to replace entered characters for password input|
|`input_filter`|Three possible values:<br/>`none`: unrestricted,<br/>`allowed`: only characters in `filtered_characters` will be accepted. This way, you can easily create numeric-only InputBoxes<br/>`forbidden`: The characters in `filtered_characters` will be ignored. Good for entering names or things, that might result in a filename, to disallow backslash, colon and other critical characters|
|`filtered_characters`|A string containing all the allowed/forbidden characters. This setting is ignored, if `input_filter` is set to `none`|

## Supported keys and shortcuts
The UX of the `InputBox` is quite comfortable and comes with these features:

| Action | Description |
|---|---|
|`Home`, `End`|Jump to the start / end of the string |
|`Backspace`, `Delete`|Work as you know them from Windows|
|`Cursor keys`|Move the cursor.<br/>`Ctrl+Cursor Keys` jumps word-wise<br/>`Shift+Cursor Keys` Selects Text<br/>`Ctrl+Shift+Cursor Keys` Selects Text word-wise|
|`Mouse Click`|Position the Cursor|
|`Click & Drag`|Select text with mouse|
|`Ctrl-A`|Select all|
|`Ctrl-X`<br/>`Ctrl-C`<br/>`Ctrl-V`|Standard cut/copy/paste functionality|
|`Shift+Delete` (Cut)<br/>`Ctrl+Insert` (Copy)<br/>`Shift+Insert` (Paste)|Even the extended cut/copy/paste operations are supported|
|`Tab`<br/>`Shift+Tab`|Jump to the next/previous `InputBox`|

> [!IMPORTANT]
> If text is pasted to the `InputBox` with `Ctrl-V` or `Shift-Insert`, it checks the length and cuts the text if it contains more characters than allowed according to `max_length`.

---

### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[ListBox]] - ✔`InputBox` - [[Mouse Cursor]] - [[ControlTree]]
