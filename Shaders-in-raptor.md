Beginning in version `2.7`, `raptor` will start to build up its own pool of useful simple shaders.<br/>
Most of them will work on a per-object basis and not post-processing, but we will see, what the future holds.

Starting in this version, the first shader, the `GrayScaleShader` has been introduced to `raptor`.

## Shaders contained in `raptor`
|Shader|Description
|---|---|
|`[[GrayscaleShader]]`|A simple shader, that renders any object as grayscale<br/>with the commonly used multipliers of `[0.299, 0.587, 0.114]`

