In `raptor`, a "popup" means: 
* A dynamically created layer, optionally paired with an additional fx_layer, which provides its own `ui_root` control tree.
* You can use the public functions shown on this page to control those layer groups' visibility.
* While a popup is visible, the entire scene beneath it will not react to mouse inputs (You have to take care for yourself about keyboard input, though, except for the [[InputBox]] and the [[StateMachine]] events, they handle popups correctly).
* Popups can be stacked, multiple can be visible at the same time, but only the topmost will be interactive for the mouse.

## The PopupManager
This class will be returned to you, when you call the `popup_create` function. It offers methods to control the visibility of a popup.

> [!NOTE]
> This class is not meant to be instantiated by you directly. **Always use `popup_create` to obtain an instance!**

### PopupManager functions
|Function|Description|
|---|---|
|`show`|Shows the popup by setting the ui_layer and the fx_layer (if available) to `visible=true`.|
|`hide`|Hides the popup by setting the ui_layer and the fx_layer (if available) to `visible=false`.|
|`destroy`|Destroys the layer(s) and all instances assigned to them. `hide`s them first, if they are currently visible.|
|`get_ui_depth`|As popups are dynamically created, stacked layer groups, you can use this function to get the `depth` of the ui_layer of this popup. The fx_layer depth is always 1 higher. So, if your ui_depth is -21, the fx_depth = -20.|
|`is_shown`|Query, whether a popup is currently visible.|
