This is the "mother of all objects" in the `raptor` platform.

As mentioned in [[raptor's object model]], it covers a very powerful feature, I call _click-through_, and it also is the base for [[UI Skins]] as those are applied on this mother-of-all raptor-objects.

Let's find out, what this means.\
`_raptorBase` delivers only a handful of variable definitions:

<img width="640" height="172" alt="image" src="https://github.com/user-attachments/assets/3853ae83-723e-45df-a8ff-8b268d9b11ab" />

## `is_touchable` and `is_enabled` (click-through)
You may be familiar with the concept of _enabled/disabled controls_ from web- or desktop-development. Those controls are normally greyed out, when disabled, and don't react on clicks.

These two variables are similar. 
* `is_enabled` is the "master switch". If you turn this off, the object will not receive any mouse events or clicks. In case you own the raptor-pro edition and you disable a control object, like a Button, it will be rendered through a gray scale shader as soon as it is disabled.
* `is_touchable` has no impact on the rendering of an object. As long as it `is_enabled`, it will still receive mouse events (enter/leave/click/etc..) but _it can never be the topmost item in the scene_. `is_touchable` influences what raptor considers the "top item" (the one closest to the viewer) at any specific coordinate. This is useful for instance in any drag&drop scenario, where such an item can not be the target of a drop, like a Healthbar, the Mouse Cursor or any invisible control you might have on screen. Raptor will just never return "true" on the question "is this the topmost item at position x/y" if it is not _touchable_.

There is a group of `#macros` available in raptor, which let you react on this (and many other) flags, to decide, whether a mouse-event or any other event shall be processed or not.

Read more about those macros in [[Utility-and-Helper-#macros]].

The [[UI Subsystem]] builds upon this feature and enriches it with a [[GrayScaleShader]] for disabled controls.

## on_enabled_changed
Set this to any function to receive a callback, when the `is_enabled` state of an object changes.
> [!NOTE]
> To ensure, the callback is launched, when you change the `is_enabled` value, **do NOT simply change the bool value in code**, instead invoke the method `set_enabled(...)` on the object!
> This function checks, whether the state has changed, and if it has, it invokes the callback, if one is set.

## skin_flavor
The [[UI Subsystem]] and the [[Skin|UI Skins]]/[[Theme|UI Themes]] system of raptor pro allow you styling of _all objects_ in raptor. UI, Bullets, Heroes, everything can be skinned and together with the [[RichJson|Raptor RichJson Format]] system, this is one of the most powerful abilities in this framework,

## The `is_topmost(...)` Function in _raptorBase
This function in `_raptorBase` is another good reason, to use it as base for your objects.

By invoking `is_topmost(x,y)`, you can check any position, whether the object is _closest to the user_ (has the smallest `depth`), but it does not simply use any of the `*_meeting` functions alone, it _also checks the `is_enabled` and `is_touchable` state_ of all objects at that position and it checks, whether there's a popup open, the layer is visible at all and other things.

> [!TIP]
> Long story short: This function checks, whether the object is the _**topmost clickable, reachable, visible and enabled object**_ at this position!
> And, as if that would not be enough, this check is performed in the room _and_ the UI layer!
> So, if you get a `true` return value from this function, you can be sure, it is visible for the user and ready for interaction (from an event point-of-view)

---

I hope, I could give you good reasons, to use this object as the base object for your game.

Now either head back to [[raptor's object model]], if you didn't finish it yet, or read on in the section about [[Macros]].
