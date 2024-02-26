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
|![image](https://github.com/Grisgram/gml-raptor/assets/19487451/96baa305-80d3-4784-bfda-aca8f97c205f)|The white rectangle represents the `Container`.<br/>The `Margin` is the outer space, the distance to neighbor controls this container shall keep,<br/>and the `Padding` is the inner space, how much distance to the border of the container a control shall keep|

### set_margin and set_margin_all
Set the margin for each side, or all at once with the `_all` function.
```js
/// @function set_margin(_margin_left, _margin_top, _margin_right, _margin_bottom)
/// @function set_margin_all(_margin)
```

### set_padding and set_padding_all
Set the padding for each side, or all at once with the `_all` function.
```js
/// @function set_padding(_padding_left, _padding_top, _padding_right, _padding_bottom)
/// @function set_padding_all(_padding)
```

## The add_control function
This is the only function you will need (and the only one, that exists) to add controls to your UI layout.
```js
/// @function add_control(_objtype, _init_struct = undefined)
```
You simply tell the tree the object type and an optional initialization struct, and the control will be added.
> [!NOTE]
> This function also _immediately_ invokes `create_instance` and the object will exist from the moment, you call `add_control`!

After adding a control, you tell the tree, what it shall do with it, how it shall be placed in the client area of the container, by invoking the `set_*` functions.

## The remove_control function
Sometimes you will need to remove controls from the tree, if the layout shall change dynamically.
```js
/// @function remove_control(_control)
```
You will need to supply the _object instance_ to this function to remove it. So make sure, all dynamic controls, that are subject to be removed, have a `name` set, so you can access them later on.

## The set\_* functions
These functions apply to the `Controls` and will define, where on the layout it will appear. Your options are _docking, aligning, anchoring, placing or spreading_ (and almost any combination of them).

### Alignment
```js
/// @function set_align(_valign = fa_top, _halign = fa_left, _xoffset = 0, _yoffset = 0)
/// @function remove_align()
```
You align a control vertically and horizontally, by using the constants, GameMaker offers:
* fa_top, fa_middle, fa_bottom for vertical alignment and
* fa_left, fa_center, fa_right for horizontal alignment
They work the same as the `halign/valign` functions you know from GameMaker.<br/>
In addition, you may apply an offset in both dimensions, if the control shall not be _exact_ at the aligned position, but a little off. This can make sense for instance, if you want to negotiate a padding set on the container, when this one control shall be touching the border, shall be a bit outside. There are several scenarios imaginable, where this makes sense.

### Anchoring
```js
/// @function set_anchor(_anchor)

/// The _anchor is an enum:
enum anchor {
	none		= 0,
	right		= 1,
	top		= 2,
	left		= 4,
	bottom		= 8,
	all_sides	= 15
}
```
As you can see, the `anchor` enum is a bit-field, so you can combine multiple anchors to a control.<br/>
As an example, if you want to anchor a control to the left and to the right, you would use a logical `or` (`|`) operator:
```js
.set_anchor(anchor.left | anchor.right);
```

### UI_ROOT
There is also one "root" tree available in each room, created by the [[RoomController]]. You can access it through the `UI_ROOT` macro. It is recommended to setup your ingame-UI through this tree, for instance in the `Room Start` event of the [[RoomController]].

---

> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - ✔`ControlTree`
