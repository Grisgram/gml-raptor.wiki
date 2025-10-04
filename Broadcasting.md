The `Broadcasting` subsystem in raptor is similar to the signal system you might know from the Godot engine.

You can _send messages_ like a radio station sends a song.\
You create _receivers_ which act like a radio.\
If you turn it on, you can hear the song.\
If you turn it off, you will not hear anything.

And just like the frequency a radio station uses to send its songs, your receivers have _filters_ to receive only those messages you want to hear (normally you don't want to hear all songs of all radio stations at once, that would be a horrific noise).

Now let's take a look at how this concept is implemented and used.

## `BROADCASTER` (The Sender)
This is your radio station. 

Raptor provides only one sender. This is all you need. It can be reached through the `BROADCASTER` macro.

To send a message just invoke the `send` method:

```js
/// @func	send(_from, _title, _data = undefined)
/// @desc	Sends a broadcast and returns self for call chaining if you want to
///		send multiple broadcasts.
///		Set .handled to true in the broadcast object delivered to the function
///		to stop the send-loop from sending the same message to the remaining recipients.
static send = function(_from, _title, _data = undefined) {
```

A broadcast consists of these elements:
|member|description|
|---|---|
|`from`|Who is sending this? In most cases you will provide `self` here|
|`title`|The _name_ of the broadcast (the _song name_, to keep the analogy up)|
|`data`|_Any struct_ you want to attach (the _lyrics_ of the song or the _EventArgs_ if you prefer the C# pattern)|

Example:
```js
// Imagine this is the death-function of your "Monster" object
// You send the message and attach your hp to it.
// Your hp may be negative, so an "overkill" can be detected
// (just an imaginary situation!)
on_die = function() {
    BROADCASTER.send(self, "BC_MONSTER_DIED", { 
        hp: my_hp
    });
}
```

Next thing to look at is, who and how can this message be received.

## The Receiver
GameMaker offers a concept for many of its events that we call here "pre/main/post". 

Examples are _Begin Draw / Draw / End Draw_ or _Begin Step / Step / End Step_.

Raptor offers the same pattern for broadcast messages, so you always have the chance to be "the first" or "the last" to receive a broadcast. But similar to the GameMaker pattern, the "normal" mode (Draw or Step) is the most widely used. Still, you have the _option_ to receive it as _PRE_ or _POST_ message if you need it.

To be able to receive a message, you must create a `Receiver`.

|#macro|Description|
|---|---|
|`PRE_BROADCASTER`|The _PRE_ receiver. This is your _Begin Step_ in the GameMaker pattern.|
|`BROADCASTER`|The _normal_ receiver. This is your _Step_ in the GameMaker pattern.<br/>Yes, this is the same macro that also offers the `send` method!|
|`POST_BROADCASTER`|The _POST_ receiver. This is your _End Step_ in the GameMaker pattern.|

```js
/// @func	add_receiver(_owner, _name, _message_filter, _callback)
/// @desc	adds a listener for a specific kind of message.
///		NOTE: If a receiver with that name already exists, it gets overwritten!
///		The _message_filter is a wildcard string, that may
///		contain "*" as placeholder according to the string_match specifications
static add_receiver = function(_owner, _name, _message_filter, _callback) {
```
|argument|description|
|---|---|
|`owner`|Who owns this receiver? In most cases this is also `self`.<br/>A bit down this page you will see why this is important|
|`name`|The _name of the receiver_. This must be a system-wide unique string to identify this receiver.<br/>Practice Tipp: Construct the name using the `SUID` macro of raptor ("string-unique-id"), like `$"monster_death_{SUID}"`|
|`message_filter`|A wildcard string telling which messages shall arrive here.<br/>For the example above, something like `*_MONSTER_*` would fit good|
|`callback`|A function receiving one argument `bc` which is the broadcast.|

This example shows the receiving part of the death message of the monster we sent above:
```js
BROADCASTER.add_receiver(self, $"monster_death_{SUID}", "*_MONSTER_*",
    function(bc) {
        switch (bc.title) {
            case "BC_MONSTER_DIED":
                if (bc.data.hp < 0) ilog("Overkill!");
                array_remove(alive_monsters, bc.from);
                break;
        }
    }
);
```

The `bc` argument in the callback offers exactly the members of a broadcast plus some extra information:
|Member|Datatype|Contains|
|---|---|---|
|`uniqueid`|int|Every broadcast has a uniqueid. It's a numeric value, unique for each `send` call, counting up|
|`handled`|bool|Initialized with `false`. Set it to true, to mark this broadcast as being `done`.<br/>The `send` loop will abort then and stop sending this broadcast to the remaining recipients|
|`from`|instance|The `sender` of this broadcast|
|`title`|string|The string you set as `title` argument to the send method|
|`data`|struct|Any custom data struct you supplied to the `send` method|







---

| Class | Description |
|---|---|
|`Sender`| This is your main object.<br/>The Sender is kind of a radio-station, sending out broadcasts to all listening receivers.<br/>Just create a `new Sender()` and add receivers to it.<br/>**NOTE:** gml-raptor creates one Sender in the `GAMECONTROLLER` object. It can be accessed through the `BROADCASTER` macro. This macro will always point to a valid `Sender`.|
| `Receiver`| When using the `add_receiver` function of your `sender`, a receiver is built with the given name, message_filter and callback.<br/>The callback will receive one parameter, a `Broadcast` instance.<br/>It offers these three values:<br/>`from` - The sender of the broadcast<br/>`title` - The message title/name<br/>`data` - (optional) additional data struct<br/>Use `remove_receiver` with its name to stop receiving messages in its callback.|
| `Broadcast`| Use the `send` function on a sender to send out a broadcast message.<br/>It contains three members:<br/>`from` - the sender of the broadcast<br/>`title` - the name of the broadcast (this one must pass the message_filter of a receiver)<br/>`data` - optional struct that holds any additional data for this broadcast.|

How to use the subsystem:
If you want to send something, just call<br/>`BROADCASTER.send(your_sender|self, "your_message", [your_data_struct])`.

Here is a small example:
```js
var snd = new Sender();
snd.add_receiver(self, "achievement_counter", "*_died", my_achievement_counter_function);
```

... when a monster dies you could invoke
```js
snd.send(self, "dragon_died");
```

## BROADCASTER functions
The `Sender` instance can be reached through the `BROADCASTER` macro and offers these functions:
```js
/// @func	add_receiver(_owner, _name, _message_filter, _callback)
/// @desc	adds a listener for a specific kind of message.
///		NOTE: If a receiver with that name already exists, it gets overwritten!
///		The _message_filter is a wildcard string, that may
///		contain "*" as placeholder according to the string_match specifications
static add_receiver = function(_owner, _name, _message_filter, _callback) {
```

```js
/// @func	remove_receiver(_name)
/// @desc	Removes the receiver with the specified name and returns true, if found.
///		If it does not exist, it is silently ignored, but false is returned.
static remove_receiver = function(_name) {
```

```js
/// @func	remove_owner(_owner)
/// @desc	Removes ALL receivers with the specified owner and returns the number of removed receivers.
///		NOTE: If your object is a child of _raptorBase, you do not need to call this,
///		because the base object removes all owned receivers in the CleanUp event
static remove_owner = function(_owner) {
```

```js
/// @func	receiver_exists(_name)
/// @desc	Checks whether a receiver with the specified name exists
static receiver_exists = function(_name) {
```

```js
/// @func	receiver_count(_name_or_owner)
/// @desc	Counts the existing receivers.
///		Supply a (wildcard-)string as argument to count
///		receivers that match a specified name or supply
///		an owner instance to count the number of receivers
///		registered for this instance.
static receiver_count = function(_name_or_owner) {
```

```js
/// @func	send(_from, _title, _data = undefined)
/// @desc	Sends a broadcast and returns self for call chaining if you want to
///		send multiple broadcasts.
///		Set .handled to true in the broadcast object delivered to the function
///		to stop the send-loop from sending the same message to the remaining recipients.
static send = function(_from, _title, _data = undefined) {	
```

```js
/// @func	clear()
/// @desc	Removes all receivers.	
static clear = function() {
```

## Naming your messages and receivers
It is very important to know, that the `name`s of your receivers must be **system-wide unique**!<br/>
If you add a receiver with an already existing name, it will replace the former one.

> [!IMPORTANT]
> **Keep in mind:** Adding a receiver with the same name as an existing one, will replace the existing. So take care, how you name your receivers, as this can be a useful feature, or a trap, depending on how you use it.<br/>
> As an example, naming a receiver `"active_weapon"` might be a good idea, as any weapon that gets activated could just add itself as a receiver under the same name and replacing the so-far active weapon with itself in one go.<br/>
> On the other hand, naming a receiver in a monster `"active_weapon"` is a bad idea, when there are many monsters on the screen, they would permanently replace each other for the broadcast. To have a unique name for each instance, consider using the macro `MY_NAME` as part of the receiver name, like `MY_NAME + "active_weapon"`, as this resolves to the object name plus the instance id and it always delivers a unique string for one object instance.

`raptor` also uses the broadcasting system internally, all its messages are prefixed with `__raptor_<message_name>` to avoid collisions with your own custom messages.<br/>
However, it might be handy to listen to some of the `raptor`-internal messages, as some of them can be of interest for your running game.<br/>
You can find the full list of internal messages at [[Raptor-internal broadcasts]].


## The message_filter
In larger games, there are many messages sent through the senders and a receiver normally does not need to catch all of them. 
As an example, the achievement receiver in the code shown above shall only count, when a monster dies, so it receives only messages that end with `_died`.

The title of a message is a string defined by you. So you should set up a naming system for your messages to make them filterable.

## Supported filter types
The `message_filter` uses raptors [string_match](https://github.com/coldrockgames/gml-raptor/wiki/Little-Helpers#string_match) function.

|Wildcard|Syntax|Description|
|---|---|---|
|`*anything`|`*` at the beginning|Matches all strings that _end with_ "anything"|
|`anything*`|`*` at the end|Matches all strings that _start with_ "anything"|
|`*anything*`|`*` at the beginning _and_ the end|Matches all strings that _contain_ "anything"|
|`any*ing`|`*` in the inner string| Matches strings that _start with_ "any" and _end with_ "ing"|
|`*`|`*` alone|Get _all_ broadcasts (**ATTENTION! They are many!**)|
|`anything`|No `*` at all|Exact match|

## The constructors
### Sender
```js
var snd = new Sender();
```
The `Sender` has no constructor parameters. You can create as many as you like.
> [!IMPORTANT]
> Keep in mind, _one sender is created for you_ by raptor. You can reach it through the `BROADCASTER` macro.
> In most games, this one global broadcaster will be sufficient.

### Receiver
---
> [!TIP]
> If your callback function returns `true`, this receiver will be removed after processing the message. This is a comfortable shortcut to remove a receiver, after its work is done.
> As an example, if the achievement "Kill 100 Monsters" is reached, this receiver no longer must count dying monsters, so it can be removed.
> Instead of keeping the receiver in an instance variable and then referencing it from within the callback, simply return `true`, when the work is done.
> If the callback function doesn't return anything, the receiver stays in the queue (which is the default).

```js
BROADCASTER.add_receiver(self, "kill_monsters_achievement_counter", "*_died",
    function(broadcast) {
        // Here you can access all data in the broadcast like this:
        // broadcast.from  --> contains the sender of the message
        // broadcast.title --> the title of the message (like "dragon_died")
        // broadcast.data  --> an optional data struct containing additional info or <undefined>
    }
```
The `add_receiver` method returns `self` for call chaining, so you can add multiple receivers in one go, like you do with the StateMachine.

---

### Broadcast
The `Broadcast` is the object sent to your callback method, when you `Send` a broadcast.
It contains these members:

|Member|Datatype|Contains|
|---|---|---|
|`uniqueid`|integer|Every broadcast has a uniqueid. It's a numeric value, unique for each `send` call, counting up|
|`handled`|bool|Initialized with `false`. Set it to true, to mark this broadcast as being `done`.<br/>The `send` loop will abort then and stop sending this broadcast to the remaining recipients|
|`from`|object instance|The `sender` of this broadcast|
|`title`|string|The string you set as `title` argument to the send method|
|`data`|struct|Any custom data struct you supplied to the `send` method|

When you `send` this broadcast...:

```js
BROADCASTER.send(self, "monster_died", { monster_id: 42 }));
```

...this will be received by all registered receivers, whose filter matches:
```js
{
    sender = (whoever has been `self` in the send-call above)
    title = "monster_died" (as string)
    handled = false
    uniqueid = integer number
    data = {
        monster_id: 42
    }
}
```
