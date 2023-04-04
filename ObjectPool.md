Object pooling is a very important technique to save precious memory and time.

Imagine a shooting game, where hundreds of bullets are created, swoooshing over the screen for a fraction of a second and then explode or disappear. This would mean hundreds and hundreds of "Create" and "Destroy" events, permanent memory allocation and could throw your garbage collector into a serious depressive crisis. Don't do that.

Even with smaller amounts of instances, something like little critters that run around in your level to make it look more "alive" and disappear after some time or any imaginable "recurring" type of objects: Why should you always create new instances? Wouldn't it be better, to just "take them out of the scene until you need them again"? Without having the full overhead of creation and destruction every time?

This is, where object pools come in. Imagine them as a kind of storage box, where you put your objects in, and you take some out if you need them, and put them back in, when you do not need them now. You put them back in, you do not throw them into your trashcan. That's the difference.

Now, the object pools in `raptor` are super easy to use and cause no overhead for you as developer. You just _use something else, instead of `instance_create_layer`_.<br>
GameMaker helps us here natively with its mechanic to "activate/deactivate" objects. This is, what the object pools use. Deactivated objects do not cost rendering time (in contrast to "parking" unneeded objects outside of the visible area). Deactivated objects receive no events, are not in the render loop, they keep existing and don't get deallocated. That's all. And that's good.

# Using the object pools
There are two main methods, which will simply replace every `instance_create_layer` and `instance_destroy` calls in your game. That's all you need to do. Just replace the methods used and your objects are pooled.

## pool_get_instance
This is the replacement for `instance_create_layer` and `instance_create_depth`.<br>

```js
pool_get_instance(pool_name, object, at_layer_if_new = undefined)
```

You supply a pool name (more on that below), specify the object to take from the pool, and in case, a new instance is needed (no more objects of this type in the pool), you specify _either a layer name or a number as depth_ as the third parameter. If you specify a number here, `instance_create_depth` will be used internally, otherwise the object is created through `instance_create_layer`.<br>
If you do not supply the third parameter at all, the `layer` of the current object (`self.layer`) will be used.

Here's an example:
```js
var next_bullet = pool_get_instance("Bullets", obj_bullet, "bullet_layer");
```

## pool_return_instance
Instead of destroying your instance, you send it back to the pool with this function. It knows, from which pool it has been taken and will be returned to the very same pool.

```js
pool_return_instance(instance = self)
```

Here's an example for the bullet above. Let's assume, we are in the "leaves room" or any other event, where the bullets shall stop rendering.
```js
pool_return_instance(self);
```

That's it for the most simple usage of object pooling.

# Object pool callbacks
But of course, there's more. Because at the moment, we have taken one very important step out of sight with these pools: The _Code_ in the create event! What, if we need to set up things every time a bullet appears? If the create event does never run again, how can we do that?

The answer is quite simple: The object pools of raptor utilize two callback functions: `onPoolActivate` and `onPoolDeactivate` which you implement in your create event of the object.