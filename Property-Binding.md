You may know the concept of data-binding, or property-binding, from other environments, like .net, where it is widely used, especially in UI applications with WPF or MAUI. Mobile Apps normally also use UIs, which are data bound.

`raptor3` offers `Property Binding` too.

> [!TIP]
> You can bind **any** property of your current object to **any** property of a source instance or struct. There's no restriction!

# The "binder" variable
Each child of `_raptorBase` holds a variable called `binder`.<br/>
With this, you can bind any value of the current object to any value from a source object (your current object is always the _receiver_ of a bound value, not the _sender_).

This `binder` is of type `PropertyBinder` and offers these functions:

### bind
```js
/// @function bind(_my_property, _source_instance, _source_property, _converter = undefined)
/// @description Bind any of your properties to any source and property of the source.
/// @param {string} _my_property	The name of your local property to bind
/// @param {instance/struct} _source_instance	The object or struct, that holds the value, you want to receive
/// @param {string}	     _source_property	The name of the property, you want to receive
/// @param {function}	     _converter		A function receiving 1 argument: the value from the source.
///						Must return a converted value, that the object can use.
/// @param {function}	     _on_value_changed	A callback function receiving 2 arguments: (new_val, old_val)
///						This callback is only invoked, if the bound value changed.
```

The `converter` function (if set), is invoked every time, the value shall be compared to the previous value.<br/>
The `on_value_changed` callback only runs, if a difference between the old and the new value is found.

### unbind
```js
/// @function unbind = function(_my_property)
```

### unbind_all
```js
/// @function unbind_all = function()
```

