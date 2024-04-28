### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - ✔`ListBox` - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## ListBox
This is a dropdown list, that lets the user select one item. It is fully [[LG|LG Localization]] compatible and takes care of the text length. If the text does not fit into the ListBox, it adds ellipsis (...) characters and a tooltip, which shows the full text.

The _ListBox_ adds these Variable Definitions:\
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/62b71cd9-99fa-46ce-8581-c14a2d7a62de)

|||
|---|---|
|`list_style`|You may choose between `listbox_style.dropdown` and `listbox_style_listview`.<br/>The latter does not offer a box with an arrow, it displays only the panel of the list:<br/>|
|`down_arrow_sprite`|You may change the sprite used to display the down-arrow.<br/>Look at the default sprite to know, how to design it and take care of the _origin_ of the sprite!|
|`on_list_openeing`<br/>`on_list_opened`<br/>`on_list_closed`|Callbacks for the events, when the user interacts with the ListBox.<br/>**NOTE:** You may fill the `items` array in the `on_list_opening` callback too. You don't have to prefill it at design time.|
|`on_item_selected`|The most important callback.<br/>Gets invoked, when the User selected an item from the list.<br/>The callback receives _two arguments_:<br/>The `valuemember` and the `displaymember` of the item|
|`list_item_object`|The object type to use to display a list item|
|`sorting`|Sort the items _ascending_ or _descending_ based on their text or do not sort them at all|
|`wheel_scroll_lines`|The number of items the list shall scroll when the user uses the mouse wheel|
|`max_items_shown`|Defines the maximum height of the dropdown.<br/>If more items are added, a scrollbar gets displayed|
|`items`|An array of items. They must follow this pattern: `value:text`<br/>Example: `["en:English", "de:German"]`<br/>The part before the ":" colon will be the _valuemember_, and the second part will be the _displaymember_.<br/>This can be a LG string, like: `"de:=settings/languages/german"`<br/>Here is a small example, how a language-select box could look like when you use scribble texts with icons:<br/>![image](https://github.com/Grisgram/gml-raptor/assets/19487451/a92b4be2-c618-480a-8a02-9f7b35f51ac7)<br/>This list has been created with this _items_ array:<br/>`["de:[ci_white][sprLG_de][/] Deutsch","en:[ci_white][sprLG_en][/] English"]`|
|`selected_index`|The currently selected index in the list. Settings this at design time lets you pre-select a specific item|

## ListBox Functions
To manage the contents of your ListBox, you have several choices, like:
* Add the _items_ at design time directly in the _Variable Definitions_ (quite uncomfortable)
* Fill the list with data in your _Create_ event of your UI object
* Use the `on_list_opening` callback of the ListBox to fill it just before the contents get shown

No matter, which way you choose in your game, these are the functions, that allow you to modify the list contents:

### add_item
The most comfortable way to add something to the list, because you may cleanly supply a displaymember and a valuemember, without any "value:string" tricks.
```js
/// @function add_item(_displaymember, _valuemember)
/// @description Adds a new item to the list
add_item = function(_displaymember, _valuemember) {
```

### clear_items
```js
/// @function clear_items()
/// @description Clear all items from the listbox and set selected_index to -1.
///		 NOTE: This will NEVER trigger the on_item_selected callback!
clear_items = function() {
```

### remove_item_by_value
```js
/// @function remove_item_by_value(_valuemember)
/// @description Removes an item by its value from the list
remove_item_by_value = function(_valuemember) {
```

### remove_item_by_name

> [!IMPORTANT]
> The string match used in this function will resolve for the _translated_ string of LG, _not_ for the "=some/path/to/lg" syntax!\
> In most cases, you will prefer to remove items by their value (see the function above), because the value should never depend on a locale.

```js
/// @function remove_item_by_name(_displaymember)
/// @description Removes an item by its name from the list
remove_item_by_name = function(_displaymember) {
```

### get_selected_value
```js
/// @function get_selected_value()
/// @description Gets the valuemember of the selected item or undefined, if nothing is selected
get_selected_value = function() {
```

---

### You are here:
[[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - ✔`ListBox` - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
