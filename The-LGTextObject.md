This is a small object which acts as the parent for all UI controls.

It offers a `text` property which gets automatically resolved through LG when the object is created.

<img width="540" height="26" alt="image" src="https://github.com/user-attachments/assets/5eeddcc0-1c23-4f0a-8979-cf188186e394" />

The reason, why we spend this object its own wiki page is the function it offers:

## LG_reapply
```js
/// @func	LG_reapply()
/// @desc	Re-evaluates the original LG string provided when this object
///			has been created.
///			As LG string can contain variables it might be useful to be able
///			to refresh/update the content.
LG_reapply = function() {
```

So, if your LG-string contains variables that might change, just call `LG_reapply()` to evaluate the LG string again, just as if this object has been newly created.