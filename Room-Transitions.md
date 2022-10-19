From `raptor` **Version 2.0** on, there is a `RoomTransition` subsystem included. It allows you to animate the change from one room to another.

Included are standard fade-in/-out effects, a blend effect, sliding (in all directions, based on _Animation Curves_) and pixelation. The subsystem is designed to be extended, you can add your own transition effects easily with a few lines of code.

## How to use room transitions
Quite easy. Instead of doing a `room_goto(newRoom)` call, you do a `ROOMCONTROLLER.transit(transition)` call. It's really just one line of code.

See this example for a better understanding:
```js
ROOMCONTROLLER.transit(new FadeTransition(rmMain, 30, 30));
```
Where the three parameters are: The room to go to, the frames (duration) of the fade-out and the frames for the fade-in of the new room. That's it!

## Transitions contained in raptor
Out of the box, there are some transitions packaged with `raptor`.<br/>
Watch this video - here you can see all transitions in action.

![transitions](https://user-images.githubusercontent.com/19487451/196501107-d60bc541-b049-4778-a061-bea61d125659.gif)


### FadeTransition
```js
new FadeTransition(rmMain, 30, 30)
```
**Parameters:**
- new room
- fade-out frames (duration)
- fade-in frames (duration)


### PixelateTransition
```js
new PixelateTransition(rmMain, 45, 45, 32)
```
**Parameters:**
- new room
- fade-out frames (duration)
- fade-in frames (duration)
- max. pixelation (cell size - 32 is a good value)


### BlendTransition

---

⚠️ Due to an upstream bug in the current html5-runtime (2022.9 Version) this transition does not work in the HTML5 target!

---

```js
new BlendTransition(rmMain, 60)
```
**Parameters:**
- new room
- blend frames (duration)

### SlideTransition

---

⚠️ Due to an upstream bug in the current html5-runtime (2022.9 Version) this transition does not work in the HTML5 target!

---

```js
new SlideTransition(rmMain, 60, acBounceX)
```
**Parameters:**
- new room
- slide frames (duration)
- anim curve for animation

A few words to the `AnimCurve` in the `SlideTransition`:
You create an AnimCurve asset that has _either_ a cuve named `x` _or_ a curve named `y`. This defined the direction of the slide.

Set up your curve like this:

**Linear slide from left to right**

![image](https://user-images.githubusercontent.com/19487451/196502552-e404e048-da21-44e3-9b26-ba7eb400fded.png)

You see, a single curve, named `x`, and the value goes from `0` to `1`.
For a slide to the left, let the value go from `0` to `-1`.
The same can be done vertically, just name your curve `y` instead of `x`.

**Bouncing slide from the demo-video**

![image](https://user-images.githubusercontent.com/19487451/196502933-84fcefe7-13ce-445e-949a-40f4990046b2.png)

By applying a Bezier or smooth effect, you can create amazing effects here.

## AnimCurves contained in raptor
`raptor` delivers some generic standard AnimCurves, and four of them are here to support you with the `SlideTransition`:

![image](https://user-images.githubusercontent.com/19487451/196504410-0f13ffb3-0efe-445a-886a-fa0e08caaecf.png)

The names make quite clear, what each of those does.

To move the current room to the right, use `acLinearXPlus`, to move it to the left, use `acLinearXMinus` and do the same for vertical movement with the `YPlus`/`YMinus` curves.

## Implementing your own transitions
I suggest, you take a look at the `RoomTransitions` script, which can be found in the `_generic_objects_` folder of `raptor`.

It contains the base class `__RoomTransition` which must be the parent, when you implement your own, as well as the shown transitions in the video above. It's just a few lines of (I hope, self-explanatory) code.

Don't hesitate to ask me for assistance, if you get stuck, implementing your own transitions!