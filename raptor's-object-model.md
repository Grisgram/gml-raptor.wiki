## Object Hierarchy
![raptor-objects](https://user-images.githubusercontent.com/19487451/175257382-6d69b7e7-1c7d-4c08-9cca-aecd0f2acfd6.png)

## Most important objects
In the diagram you see some objects with a thick yellow border.<br/>
These are the most important objects when working with `raptor` and you should consider making one them the parent to each of your GameObjects you create.

### \_raptorBase
The base of all objects is the `_raptorBase`. It does much, but it ensures that you have a correct `log output` from the `Create` and `CleanUp` events, so you can see *every* created/destroyed object in the log. It uses the [MY_NAME](https://github.com/Grisgram/gml-raptor/wiki/Utility-and-Helper-%23macros#my_name) macro to ensure, that the instance id is part of the log.<br/>
Instead of "None", consider to make it at least a child of \_raptorBase, so your log output is complete.

