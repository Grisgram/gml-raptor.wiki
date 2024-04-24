### You are here:
[[Base Controls]] - [[Containers]] - ✔`Tooltips` - [[Clickables]] - [[Checkables]] - [[ListBox]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]

---

## Controls With Tooltip
This is another major child object, directly derived from _baseControl, and all controls are also a child of this.
The `Label`, `TextButton`, `ImageButton` and the `InputBox` can show a tooltip when the mouse hovers over them.<br/>
They extend the variables by these entries:

![image](https://github.com/Grisgram/gml-raptor/assets/19487451/d178829f-09d2-4f91-bfa2-2bce969b10b1)

| | |
|---|---|
|`tooltip_text`|The text to display as tooltip.<br/>This value follows the same rules as the `text` property!<br/>If it starts with `=`, it will be resolved through [[LG Localization]]|
|`tooltip_object`|The object to use to display the tooltip. `Tooltip` is the default Tooltip object of `raptor` but you can derive your own tooltip (it _must_ be a child of `Tooltip`) to have more feature-rich tooltips displayed|

Here are some examples, what you can achieve with this:

| | |
|---|---|
|Default Tooltip|Taken from the [[Example Project]]<br/>![image](https://user-images.githubusercontent.com/19487451/175800720-1f0fd61c-2c0d-454a-9158-334fce85d02f.png)|
|Simple Icon Tooltip|Taken from a website I made<br/>![image](https://user-images.githubusercontent.com/19487451/175800760-b0aba833-5b8e-483c-abea-8484a417c8f5.png)|
|Multi-Color Stats Tooltip|Taken from one of my games currently in development<br/>![image](https://github.com/Grisgram/gml-raptor/assets/19487451/af658089-7a69-47d3-abd9-7da9125dc52e)|

---

### You are here:
[[Base Controls]] - [[Containers]] - ✔`Tooltips` - [[Clickables]] - [[Checkables]] - [[ListBox]] - [[InputBox]] - [[Mouse Cursor]] - [[ControlTree]]
