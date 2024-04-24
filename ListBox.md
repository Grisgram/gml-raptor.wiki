### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - ✔`ListBox` - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## ListBox
This is a dropdown list, that lets the user select one item. It is fully [[LG|LG Localization]] compatible and takes care of the text length. If the text does not fit into the ListBox, it adds ellipsis (...) characters and a tooltip, which shows the full text.

The _ListBox_ adds these Variable Definitions:\
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/25d50dde-7500-4158-9d65-5cd4e00a6365)

|||
|---|---|
|`down_arrow_sprite`|You may change the sprite used to display the down-arrow.<br/>Look at the default sprite to know, how to design it and take care of the _origin_ of the sprite!|
|`on_list_openeing`<br/>`on_list_opened`<br/>`on_list_closed`|Callbacks for the events, when the user interacts with the ListBox.<br/>**NOTE:** You may fill the `items` array in the `on_list_opening` callback too. You don't have to prefill it at design time.|
|`on_item_selected`|The most important callback.<br/>Gets invoked, when the User selected an item from the list.<br/>The callback receives _two arguments_:<br/>The `valuemember` and the `displaymember` of the item|
|`list_item_object`|The object type to use to display a list item|
|`sorting`|Sort the items _ascending_ or _descending_ based on their text or do not sort them at all|
|`wheel_scroll_lines`|The number of items the list shall scroll when the user uses the mouse wheel|
|`max_items_shown`|Defines the maximum height of the dropdown.<br/>If more items are added, a scrollbar gets displayed|
|`items`|An array of items. They must follow this pattern: `value:text`<br/>Example: `["en:English", "de:German"]`<br/>The part before the ":" colon will be the _valuemember_, and the second part will be the _displaymember_.<br/>This can be a LG string, like: `"de:=settings/languages/german"`<br/>Here is a small example, how a language-select box could look like when you use scribble texts with icons:<br/>![image](https://github.com/Grisgram/gml-raptor/assets/19487451/a92b4be2-c618-480a-8a02-9f7b35f51ac7)<br/>This list has been created with this _items_ array:<br/>`["de:[ci_white][sprLG_de][/] Deutsch","en:[ci_white][sprLG_en][/] English"]`|
|`selected_index`|The currently selected index in the list. Settings this at design time lets you pre-select a specific item|

---

### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - ✔`ListBox` - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
