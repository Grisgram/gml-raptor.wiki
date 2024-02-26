> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - ✔`ControlTree`

---

## ControlTree
This class has been added with `Release 3.0` and is the new recommended way to create your UI since then.

It will be created by [[Containers]] in the `variable definitions` and contains a hierarchical tree of components (controls), that are aligned, placed, docked or anchored within their _parent_ (the container). The strategy to build your UI is similar to other environments, you might already know, like _WinForms_, _WPF_, _MAUI_ or mobile apps, like the _Android xml-based ui-layouts_.

-- _work in progress_ --

### UI_ROOT
There is also one "root" tree available in each room, created by the [[RoomController]]. You can access it through the `UI_ROOT` macro. It is recommended to setup your ingame-UI through this tree, for instance in the `Room Start` event of the [[RoomController]].

---

> [!NOTE]
> You are here: [[Base Controls]] - [[Containers]] - [[Tooltips]] - [[Clickables]] - [[Checkables]] - [[InputBox]] - [[Mouse Cursor]] - ✔`ControlTree`
