> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - ✔`InputBox` - [[Mouse Cursor]]

---

## InputBox
This is a text box control allowing the user to input data.<br/>
It extends the `Clickable Controls` by these additional `Variable Definitions`:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/77233e64-27f3-4c9d-95d6-080f117f6161)


| | |
|---|---|
|`select_all_on_focus`|If true, all text will be selected, when the InputBox receives focus|
|`on_text_changed`|Callback to invoke, when the text changes|
|`on_got_focus`|Callback to invoke, when it receives focus|
|`on_lost_focus`|Callback to invoke, when it loses focus|
|`max_length`|Maximum number characters that can be entered|
|`text_color_focus`|Text color to use while this `InputBox` has the focus|
|`tab_index`|The `InputBox` reacts to the `Tab` key to jump forward to the _next_ control and also on `Shift-Tab` to jump backwards to the _previous_ control. The `tab_index` defines the order for these jumps.|
|`password_char`|A character to replace entered characters for password input|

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
|`Tab`<br/>`Shift+Tab`|Jump to the next/previous control|

If text is pasted to the `InputBox`, it checks the length and cuts the text if it contains more character than allowed according to `max_length`.

---

Read next about Windows and MessageBoxes in [[MessageBox Functions]].
