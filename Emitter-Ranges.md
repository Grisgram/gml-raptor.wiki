## Emitter ranges
Each emitter has a _range_. This is a geometric shape (a rectlange, a diamond, an ellipse or a line) with a specific width and height. When you stream or burst particles, the emitter distributes them randomly, based on an algorithm, inside its _range_. You define the shape, dimension and algorithm used for a range in the `Particle Editor`.<br/>
However, at runtime there will be the need to set the range at specific coordinates (imagine a flame-effect for a torch, where you emit fire particles to make the flame come to life,... you will want to move the range near the center of the torch, where the flame starts).

You control the range of an emitter with these functions:
