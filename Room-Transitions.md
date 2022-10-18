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
Out of the box, there are some transitions packaged with `raptor`.

Watch this video - here you can see all transitions in action.
![transitions](https://user-images.githubusercontent.com/19487451/196501107-d60bc541-b049-4778-a061-bea61d125659.gif)


### FadeTransition

### PixelateTransition

### BlendTransition

### SlideTransition
