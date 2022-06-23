# The LG(...) function
This is the core function, the heart of `LG`. It will resolve all your strings and has a huge load of powerful features.

To resolve a string, call `LG` with a `path` to the string to retrieve.
a) LG("key1", "subkey", "keybelow")
OR
b) LG("key1/subkey/keybelow")
You may even mix the formats: LG("key", "subkey/keybelow") will work just fine!
LG supports string references. Use [?key] to reference a string from within another string.
Reference resolve even works recursively!
References are resolved only once and the result gets cached, so you don't have to worry about
performance too much when you create lots of references.
Only the first resolve consumes the CPU time. Subsequent ones will resolve through a cache hit.

LG supports "random picks", if some character should say "one out of x" possible statements,
like greetings, curses or cheers when something happens in game.
To have LG pick one string random, you must either create a sub object in json or create
a group of strings that all start with the same prefix.
Then put an asterisk (*) as wildcard marker at the end of your query string when you call LG
(see examples below)

EXAMPLE FOR STRING REFERENCES:
"author" : "Mike"
"credit" : "Written by [?author]." -> Will resolve to "Written by Mike."

EXAMPLE FOR RANDOM PICKS:
"greetings": {
	"greet_1" : "Hi.",
	"greet_2" : "Hello.",
	"greet_3" : "Welcome.",
}
LG("greetings/*");
or
LG("greetings/greet*");

@param {string}	key		At least one key parameter must be supplied.
				You can add as many as you like for sub-key/sub-objects in the json.
	
@returns {string}		The resolved string or "??? [key] ???" if no string was found.

