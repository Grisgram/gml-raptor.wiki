> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - ✔`ControlTree`

---

## ControlTree
This class has been added with `Release 3.0` and is the new recommended way to create your UI since then.

It will be created by [[Containers]] in the `variable definitions` and contains a hierarchical tree of components (controls), that are aligned, placed, docked or anchored within their _parent_ (the container). The strategy to build your UI is similar to other environments, you might already know, like _WinForms_, _WPF_, _MAUI_ or mobile apps, like the _Android xml-based ui-layouts_.

Before we go deeper in the details, let's take a look at a simple code sample, that is used to create the layout for the [[MessageBox Functions]] in `raptor` (I adapted the code a bit to fit better on the documentation page here).
```js
control_tree
.add_control(RaptorPanel, { startup_height: /*...some calculation */ })
	.set_margin(MESSAGEBOX_INNER_MARGIN, 0, MESSAGEBOX_INNER_MARGIN, MESSAGEBOX_INNER_MARGIN)
	.set_dock(dock.bottom)
	.add_control(RaptorPanel, { startup_height: ACTIVE_MESSAGE_BOX.__get_max_button_height() })
		.set_name("panButtons")
		.set_align(fa_middle, fa_center)
		.step_out()
	.step_out()
.add_control(RaptorPanel)
	.set_dock(dock.fill)
	.set_name("panContent")
	.set_padding_all(MESSAGEBOX_INNER_MARGIN)
	.add_control(MESSAGEBOX_TEXT_LABEL, { 
			text: ACTIVE_MESSAGE_BOX.text,
			font_to_use: MESSAGEBOX_FONT,
			scribble_text_align: "[fa_top][fa_center]"
		})
		.set_dock(dock.fill)
		.set_name("lblText")
		.step_out()
	.step_out()
;
```
Let us analyze, what you see here:
* All functions are chain-able,
  * So you simply build your UI as a series of `.add_control` calls,
  * And each of them is followed by a series of `.set_*` setter functions for the details of the control.
* You can also see, that _initializer structs_ (`{ startup_height: ... }`) are supported
* There are Panels added, and in the Panels there is a Label and other things, so this structure is _recursive_ and can be nested freely.
* To tell the control_tree, at which level something is added, you need also a `.step_out()` function. This works like closing brackets `}` in code, telling the tree, that the next command is one level outdent.
* A closer look at the first added panel lets you see, that there are no Buttons added at the moment, but the inner panel has a `name` ("panButtons")
  * You can refer at any time at runtime controls in the tree by getting them through their name.
  * For the MessageBox, the Buttons get added, when the `.show()` method is invoked, as this is the moment, where the MessageBox knows, that there won't be any more buttons added, so it can do its final calculations and add the buttons.
* The readability of the code you create for these trees, depends on your discipline in doing exact intendation. Without proper formatting I can imagine, that you might lose control, of what's going on. Keep that in mind. Safety first ;-)

## Margin and Padding
Those two properties always affect the `ControlTree` or a `Container`, never a `Control`.
|||
|---|---|
|
![image](https://github.com/Grisgram/gml-raptor/assets/19487451/96baa305-80d3-4784-bfda-aca8f97c205f)
|The `Margin` is the outer space, the distance between two controls in this container,<br/>and the `Padding` is the inner space, how much distance to the border of the container a control shall keep|

## The add_control function
This is the only function you will need (and the only one, that exists) to add controls to your UI layout.
```js
/// @function add_control(_objtype, _init_struct = undefined)
```
You simply tell the tree the object type and an optional initialization struct, and the control will be added.
> [!NOTE]
> This function also _immediately_ invokes `create_instance` and the object will exist from the moment, you call `add_control`!

After adding a control, you tell the tree, what it shall do with it, how it shall be placed in the client area of the container, by invoking the `set_*` functions.

## The set\_* functions


### UI_ROOT
There is also one "root" tree available in each room, created by the [[RoomController]]. You can access it through the `UI_ROOT` macro. It is recommended to setup your ingame-UI through this tree, for instance in the `Room Start` event of the [[RoomController]].

---

> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - ✔`ControlTree`
