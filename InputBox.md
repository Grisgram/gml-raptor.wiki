This is a text box control allowing the user to input data.<br/>
It extends the `Clickable Controls` by these additional `Variable Definitions`:

![image](https://user-images.githubusercontent.com/19487451/176224843-d4cc24fe-d9b4-4bff-a2e9-863adebe11d2.png)

| | |
|---|---|
|`max_string_length_characters`|Maximum number characters that can be entered|
|`text_color_focus`|Text color to use while this `InputBox` has the focus|
|`tab_index`|The `InputBox` react on the `Tab` key to jump forward to the _next_ control and also on `Shift-Tab` to jump backwards to the _previous_ control. The `tab_index` defines the order for these jumps.|

The UX of the `InputBox` is quite comfortable and comes with these features:

| Action | Description |
|---|---|
|`Home`, `End`|Jump to the start / end of the string |
|`Backspace`, `Delete`|Work as you know it from windows|
|`Cursor keys`|Move the cursor.<br/>`Ctrl+Cursor Keys` jumps word-wise<br/>`Shift+Cursor Keys` Selects Text<br/>`Ctrl+Shift+Cursor Keys` Selects Text word-wise|
|`Mouse Click`|Position the Cursor|
|`Click & Drag`|Select text with mouse|
|`Ctrl-A`|Select all|
|`Ctrl-X`<br/>`Ctrl-C`<br/>`Ctrl-V`|Standard cut/copy/paste functionality|
|`Shift+Delete` (Cut)<br/>`Ctrl+Insert` (Copy)<br/>`Shift+Insert` (Paste)|Even the extended cut/copy/paste operations are supported|
|`Tab`<br/>`Shift+Tab`|Jump to the next/previous control|

If text is pasted to the `InputBox`, it takes care about the length and cuts the text, if it contains more character as allowed according to `max_string_length_characters`.

---

Read next about Windows and MessageBoxes in [[MessageBox Functions]].
